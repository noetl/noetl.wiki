# NoETL Catalog

## Requirements

- Create a FastAPI endpoint `/api/v1/catalog` that accepts converted playbook JSON payloads.
- Create CLI-side support to convert YAML playbooks to JSON and submit them.
- Enable `playbook` registration in Postgres table with `resource_path`, `version`, `template`, and content as `jsonb`, ensuring only new versions are saved.
- Use an `event` table for capturing ingestion events in event sourcing way.
- Support both raw `SQL CREATE TABLE` statements and `SQLModel` model classes for the tables.
- Version control logic that compares content and returns the current or updated version.

## FastAPI Endpoint – /api/v1/catalog

We need to add a new **FastAPI** POST endpoint at `/api/v1/catalog` for playbook submissions. This endpoint accepts a JSON payload representing a workflow playbook (the CLI will convert the user’s YAML to JSON before sending). The incoming JSON is expected to include a unique **resource_path** (playbook identifier), an optional template name, and the workflow definition content (e.g. environment, variables, tasks, steps, actions.):
```yaml
{
  "path": "analytics/daily_report",
  "template": "default",
  "environment": { /* ... */ },
  "variables": { /* ... */ },
  "tasks": { /* ... */ },
  "steps": [ /* ... */ ]
}
```

**Input Handling & Validation:** Inside the endpoint, we parse the JSON into its components. We extract the top-level path (and optional template) and treat the remainder of the JSON as the playbook content. This `content` contains the actual workflow DSL (environment, variables, tasks, steps, actions). We validate the content against our DSL schema or Pydantic models that it contains required keys like steps, properly structured tasks/actions, etc. The NoETL design already anticipated including metadata like a version in playbooks.

**Duplicate Detection:** The endpoint implements **idempotent** behavior for playbook submissions. It checks the payload table to see if a playbook with the same path **and identical content** already exists. This is done by querying for an existing row matching the path and comparing the stored JSON content. If an identical entry is found, we **DON'T** create a new version. Instead, the API returns the existing version number along with a message indicating the playbook is unchanged. This way, repeated submissions of the same playbook are **idempotent** with no duplicates.

**Versioning Logic:** If the submitted playbook content is new, the endpoint will create a **new version** entry. We determine the next version by finding the current highest version for that `resource_path` in the payload table and incrementing it. Each distinct content change results in a new version number, preserving a history of changes. We then insert a new record into the `catalog` table with the given path, the computed `version` number, the optional template, and the JSON content.

**Event Logging:** Regardless of whether a new version was created or an existing one reused, each submission attempt is recorded in an **event** table to support event source model. We insert a new event row with details such as the playbook path, the timestamp of submission, the resulting version number, and a status message. For example, the status might be **"CREATED"** for a new version or **"UNCHANGED"** if the content was identical to an existing version. This event log allows us to track when playbooks are registered or updated, and it can be used for monitoring or debugging submission history.

**Response:** The API responds with a JSON indicating the outcome. For example, on success it might return:

```json
{ 
  "path": "analytics/daily_report", 
  "version": 3, 
  "message": "Playbook registered as version 3" 
}
```

If the content was unchanged (duplicate record received), it should return the existing version with a message like `"Playbook already exists (version 3)"`. In both cases, the `noetl` client (CLI) receives the version number of the playbook in the catalog.

Something like:

```python
from fastapi import APIRouter, HTTPException
from datetime import datetime
from sqlmodel import Session, select
from .models import Payload, EventSource  

router = APIRouter(prefix="/api/v1", tags=["Catalog"])

@router.post("/catalog")
async def submit_playbook(playbook: dict):
    path = playbook.get("path")
    template = playbook.get("template")
    if not path:
        raise HTTPException(status_code=400, detail="Missing playbook path")
    content = {k: v for k, v in playbook.items() if k not in ("path", "template")}
    with Session(engine) as session:
        stmt = select(Payload).where(Payload.path == path, Payload.content == content)
        existing = session.exec(stmt).first()
        if existing:
            version = existing.version
            event = EventSource(path=path, version=version, status="UNCHANGED", timestamp=datetime.utcnow())
            session.add(event)
            session.commit()
            return {"path": path, "version": version, "message": "Playbook already exists (version %d)" % version}
        stmt = select(Payload).where(Payload.path == path)
        all_versions = session.exec(stmt).all()
        new_version = (max([p.version for p in all_versions]) if all_versions else 0) + 1
        new_payload = Payload(path=path, version=new_version, template=template, content=content)
        session.add(new_payload)
        event = EventSource(path=path, version=new_version, status="CREATED", timestamp=datetime.utcnow())
        session.add(event)
        session.commit()
        return {"path": path, "version": new_version, "message": f"Playbook registered as version {new_version}"}
```

In a our implementation, the database operations would be asynchronous and use transactions. The important part is that the logic ensures each playbook `path` is versioned and not duplicated, and every submission is recorded.

Finally, we integrate this router into the FastAPI application. In the application startup (`create_app()` in `noetl.server.app`), include the router:

```python
from noetl.server.api import playbook_routes
app.include_router(playbook_routes.router)
```

This registers the `/api/v1/cataog` endpoint with the app.

## Database Schema for Catalog

To support this feature, we introduce two new tables in the PostgreSQL database: `catalog` and `event`. We will add their DDL to the database initialization (in the `noetl_schema_ddl.sql` script) and define corresponding ORM models using `sqlmodel.SQLModel`. 

### Catalog Table – Versioned Playbooks, Workflows, Targets

The payload table stores each playbook’s content and manages versioning. Its schema is:
- **resource_path** – TEXT, the unique identifier for the playbook. (This, together with version, forms the primary key to allow multiple versions per path.).  

    folder-friendly path-style usage type prefixes:
    - Playbook: /catalog/playbooks/test_public_api
    - Workflow: /catalog/workflows/email_digest
    - Target: /catalog/targets/high_priority  

    This makes it easy to:
    - Map to filesystem-like structures
    - Store in GCS buckets (or mount points)
    - Serve via REST API paths directly
    - Reuse same path to fetch DSL from /usr/data/catalog/playbooks/... or gs://...

Then type + path in combination to resolve exactly what the resource is.


- **version** – INTEGER, the version number of this entry. This is auto-incremented per path (each time a given path is updated, it gets the next version number). We do not reuse or globally increment versions, so each playbook has an independent version sequence.
- **template** – TEXT (nullable), an optional field to indicate a template, if this playbook is based on a template. This can be used for randering.
- **content** – JSONB (not sure yet), the full playbook DSL content (excluding the above metadata). This JSON is the validated workflow definition that can be executed by the NoETL engine.
- **payload** - JSONB the payload received to registration.

We designate (`recource_path`, `version`) as the **primary key** of each version record. The table will typically be queried by `recource_path` (to get latest version or history) and occasionally by `path+version` to retrieve a specific version.

#### SQL DDL – Create catalog Table:
```sql
CREATE TABLE catalog (
    resource_path     TEXT     NOT NULL,
    resource_type     TEXT     NOT NULL REFERENCES resource_type(name),
    resource_version  TEXT     NOT NULL,
    source            TEXT     NOT NULL DEFAULT 'inline',
    resource_location TEXT,
    payload           JSONB    NOT NULL,
    meta              JSONB,
    timestamp         TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (resource_path, resource_version)
);
```

In this design, whenever a new playbook is registered or updated, a new row is inserted. Old versions are retained for history, for auditing or potential rollback, or to allow the currently running worklows to complete their jobs. The combination of path and version uniquely identifies a playbook version. Storing the content as JSONB allows us to store the full flexible structure of the playbook and query into it if needed, to find playbooks that contain certain steps or use certain tasks.

We also define a corresponding **SQLModel** class to use in our application code:
```python
from typing import Optional
from sqlmodel import SQLModel, Field, Column, JSON

class Payload(SQLModel, table=True):
    __tablename__ = "payload"
    recource_path: str = Field(primary_key=True)                        
    resource_version: int = Field(primary_key=True)                   
    template: Optional[str] = Field(default=None, nullable=True)
    content: dict = Field(sa_column=Column(JSON))             
```

### Event Source Table – Submission Events

The `event` table logs each playbook submission event with relevant metadata. Every time a user submits a playbook (via CLI), we create an event record, regardless of whether the playbook content was new or a duplicate. This table helps in tracking requests and changes over time.

Columns for **event**:
- **event_id** – BIGSERIAL, a unique event identifier (primary key). This auto-increments globally for each event.
- **resource_path** – TEXT, the playbook path that was submitted.
- **resource_version** – INTEGER, the version number that resulted from the submission. This corresponds to the playbook’s version in the payload table at the time of the event (if a new version was created, it will be that new version; if unchanged, it’s the current version that remained).
- **timestamp** – TIMESTAMPTZ, the date and time of the submission event (defaulting to NOW() on insert).
- **meta** (additional metadata) JSONB 

We will include other fields. We might store the source of the event (source='CLI' vs other UI), the user ID who submitted (if authentication is in place), or a message. These are optional and can be added by extending the table or by adding content to the meta field.

SQL DDL – Create event_source Table (Partitioned by Month):
```sql
CREATE TABLE event (
    event_id         TEXT         NOT NULL,
    event_type       TEXT         NOT NULL REFERENCES event_type(name),
    resource_path    TEXT         NOT NULL,
    resource_version TEXT         NOT NULL,
    payload          JSONB,
    meta             JSONB,
    timestamp        TIMESTAMPTZ  NOT NULL DEFAULT now(),
    FOREIGN KEY (resource_path, resource_version)
        REFERENCES catalog(resource_path, resource_version)
) PARTITION BY RANGE (timestamp);


CREATE TABLE event_2025_04 PARTITION OF event
FOR VALUES FROM ('2025-04-01') TO ('2025-05-01');

CREATE TABLE event_2025_05 PARTITION OF event
FOR VALUES FROM ('2025-05-01') TO ('2025-06-01');
```

the event source table is declared with **PARTITION BY RANGE (timestamp)**. This means any event with a timestamp in April 2025 goes into `event_source_2025_04`, and so on. This design allows to archive old partitions (events older than several months).

The corresponding SQLModel class for events:
```python
from datetime import datetime
from sqlmodel import SQLModel, Field

class EventSource(SQLModel, table=True):
    __tablename__ = "event_source"
    event_id: Optional[int] = Field(default=None, primary_key=True) 
    path: str = Field(index=True)    
    version: int
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    status: str
```

`event_id` marked as primary key (it will auto-increment). The timestamp uses a default factory to set current time. The model doesn’t explicitly handle partitioning – that is handled by the SQL DDL and the database itself – but whenever we insert an EventSource, PostgreSQL will route it to the appropriate partition based on the timestamp.

With these models the FastAPI endpoint will create Payload and EventSource objects and use a session to add them to the database. This achieves a version-controlled storage of playbooks and an audit log of submissions, satisfying the requirement of multiple versions with proper tracking.

## CLI Integration (noetl.py)

On the CLI side, we expect that the `noetl` tool can submit playbooks to this new endpoint. The CLI (implemented with Typer in `noetl.py`) already has a command (`register-playbook`) that takes a YAML file path as input. We will update/confirm this command to perform the following steps:
1.	**Load YAML and Convert to JSON:** The CLI reads the given YAML file from the local filesystem. For example, using `yaml.safe_load`, it parses the YAML into a Python dictionary. This dictionary will include the playbook definition – it should contain the path key (and optionally template) along with the workflow content. If the YAML is missing a path, the CLI prompts an error.
2.	**Extract Path (for logging):** The CLI may extract the path from the loaded data just to inform the user if it’s present. (This is a sanity check – the server will also validate that path is provided.) For instance, if payload_dict["path"] is not found, the CLI can abort and tell the user to include a path in the YAML.
3.	**Submit to REST API:** The CLI constructs the URL for the API endpoint. Following our design, this would be `http://<host>:<port>/api/v1/catalog`. (We use the versioned endpoint path.) The CLI then sends an HTTP POST to this URL with the JSON payload. This can be done using a helper like requests or an internal RequestHandler. We have a RequestHandler (in `noetl.shared.connectors.requestify`) which is a wrapper of HTTP client. We use that to send the request:
```python
import yaml, requests 
data = yaml.safe_load(open(path_to_yaml, 'r'))
url = f"http://{host}:{port}/api/v1/catalog"
response = requests.post(url, json=data)
```

The CLI will include options to specify the host/port (defaulting to localhost and the default port). By default, if running locally with Docker, host might be 0.0.0.0 and port 8080 (compose file).

4.	**Handle Response:** After posting, the CLI checks the HTTP status. On success (200 OK), the response body will contain the `path` and `version` (and message). The CLI then outputs a confirmation to the user, such as: _"Playbook analytics/daily_report registered as version 3."_ If the response indicates no new version (status message `"already exists"`), the CLI informs the user that the playbook was already up-to-dateand show the version. On failure (non-2xx status), the CLI will print the error returned by the server.
5.	**Example Usage:** Once integrated, a user can run the CLI command to register a playbook:
```shell
$ noetl register --playbook path/to/playbook.yaml --host 127.0.0.1 --port 8080
```

The CLI will load `playbook.yaml`, send it to the server, and then print the result (version info or error). The conversion to JSON and submission is handledby the CLI code.


## Integration:

- The new API route (FastAPI logic) will be placed in a module like `noetl/server/api/catalog_routes.py` and included in the application as described.
- The data models Payload and EventSource (SQLModel classes) will be in a models package (`noetl/server/api/models` or a shared models) so that both the API and other parts of the app can access them.
- The database initialization SQL (e.g., `data/noetl_postgres_db/noetl_schema_ddl.sql`) has the `CREATE TABLE` statements for the new tables. Partition setup for `event` source table can be done in the script or via a migration.
- The CLI (`noetl.py`) has the command structure.

The NoETL catalog will store each playbook submission with version and allow retrieving the latest or specific versions. This design meets the requirements: supporting multiple playbook versions with unique path identifiers, preventing duplicate entries, and logging all events for observability. Each change to a playbook is tracked as a new version, and the system enforces that the playbook content conforms to the defined DSL schema. The event log, partitioned by time, will scale as usage grows, enabling maintenance of the log data over the long term.
