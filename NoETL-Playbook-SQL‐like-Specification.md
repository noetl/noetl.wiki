# NoETL Playbook Language Specification (SQL-Like Syntax Format)
This section describes the NoETL Playbook declarative structure using SQL-like clause syntax, with keywords capitalized, optional elements in square brackets, and repeatable blocks using ellipses `(...)`. This format follows ISO/IEC 9075-style SQL syntax declarations.

## 1. PLAYBOOK DEFINITION
```sql 
CREATE PLAYBOOK playbook_name
WITH
    API VERSION = 'v1',
    KIND = 'Playbook',
    PATH = 'path/to/playbook';

DEFINE ENVIRONMENT (
    key_1 = value_1,
    key_2 = value_2,
    ...
);

DEFINE CONTEXT (
    key_1 = value_1,
    key_2 = value_2,
    ...
    JOB_ID = {{ expression }},
    STEPS = [ (STEP = name, STATUS = state), ... ],
    STATE = state_name,
    RESULTS = {}
);
```

## 2. WORKBOOK SECTION
```sql
DEFINE WORKBOOK AS (
    TASK task_name
    [ LOOP (ITERATOR = var, ITEMS = [ value_1, value_2, ... ]) ]
    RUN (
        ACTION action_name
        METHOD method_name
        NAME alternative_name
        DESC 'description text'
        ENDPOINT = {{ expression }}
        PARAMS = {
            param_1 = value,
            param_2 = value,
            ...
        }
        [ LOOP (ITERATOR = var, ITEMS = [ value_1, value_2, ... ]) ]
        ,
        ...
    )
    ,
    ...
);
```

## 3. WORKFLOW SECTION
```sql
DEFINE WORKFLOW AS (
    STEP step_name
    MODE = SEQUENTIAL | PARALLEL
    WHEN = {{ expression }}
    RUN (
        TASK task_name [ UNTIL {{ expression }} ],
        ACTION action_name [ UNTIL {{ expression }} ],
        PLAYBOOK playbook_name [ UNTIL {{ expression }} ],
        ...
    )
    [ LOOP (ITERATOR = var, ITEMS = [ value_1, value_2, ... ]) ]
    NEXT (
        WHEN = {{ condition }},
        THEN = [ step_1, step_2, ... ]
    )
    ,
    ...
);
```
## 4. LOOP CLAUSE
```sql
LOOP (
    ITERATOR = iterator_name,
    ITEMS = [ item_1, item_2, ... ]
)
```
Loop blocks are optional and valid in:
- `TASK` definitions
- `ACTION` units
- `WORKFLOW` steps

## 5. PARAMETER VALUE TYPES
```sql
-- Value ::= STRING | NUMBER | BOOLEAN | EXPRESSION

STRING     ::= "text"
NUMBER     ::= 42 | -3.14
BOOLEAN    ::= TRUE | FALSE
EXPRESSION ::= "{{ variable_name.operator }}"  -- e.g. "{{ context.jobId }}"
```

## 6. IDENTIFIER RULES
```sql
IDENTIFIER ::= [a-zA-Z_][a-zA-Z0-9_]*
```

## Example Snippet in SQL-Like Style
```sql
CREATE PLAYBOOK process_orders
WITH API VERSION = 'v1', KIND = 'Playbook', PATH = 'orders/main.yaml';

DEFINE ENVIRONMENT (
    REGION = 'us-west',
    DEBUG = true
);

DEFINE CONTEXT (
    JOB_ID = {{ job.uuid }},
    STATE = 'pending',
    RESULTS = {}
);

DEFINE WORKBOOK AS (
    TASK fetch_orders
    RUN (
        ACTION call_api
        METHOD GET
        NAME fetchData
        DESC 'Fetch orders from API'
        ENDPOINT = {{ environment.api_url }}
        PARAMS = {
            token = {{ context.token }}
        }
    )
);

DEFINE WORKFLOW AS (
    STEP get_data
    MODE = SEQUENTIAL
    WHEN = {{ context.state == 'pending' }}
    RUN (
        TASK fetch_orders
    )
    NEXT (
        WHEN = {{ true }},
        THEN = [ validate_data ]
    )
);
```


