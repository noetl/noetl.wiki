# Syntax and Semantics for Declarative Workflow Execution

## 1. Scope
This document defines the syntax and semantics of the NoETL Playbook language, a schema-based declarative format for defining executable data workflows. It specifies how playbooks are structured and how execution logic, data flow, and control flow are modeled using a domain-specific configuration format.

## 2. Normative References
- ISO/IEC 14977:1996(E) - Information technology — Syntactic metalanguage — Extended BNF
- RFC 5234 — Augmented BNF for Syntax Specifications
- ISO/IEC 9075:2023 — Information technology — Database languages — SQL

## 3. Terms and Definitions
For the purposes of this document, the following terms apply:
- __Playbook__ is a top-level workflow container defining metadata, context, environment, a workbook of tasks, and a workflow of steps.
- __Task__ is a logical unit of work composed of multiple executable units.
- __Action__ is a primitive execution unit within a task, specifying a method, endpoint, and parameters.
- __Loop Clause__ is a control structure to iterate over items using a defined iterator.
- __Step__ is a workflow phase that orchestrates tasks in a sequential or parallel mode.
- __Context__ is a runtime metadata available across workflow execution.

## 4. Syntax Rules
### 4.1 EBNF Grammar
```ebnf
playbook =
    metadata ,
    environment ,
    context ,
    workbook ,
    workflow
;

metadata =
    'apiVersion' ':' string ,
    'kind' ':' 'Playbook' ,
    'name' ':' string ,
    'path' ':' string
;

environment =
    'environment' ':' '{' { env_entry } '}'
;

env_entry =
    identifier ':' value
;

context =
    'context' ':' '{' ,
        { context_entry } ,
        'jobId' ':' expression ,
        'steps' ':' '[' { step_status } ']' ,
        'state' ':' identifier ,
        'results' ':' '{' '}' ,
    '}'
;

context_entry =
    identifier ':' value
;

step_status =
    'step' ':' identifier ,
    'status' ':' identifier
;

workbook =
    'workbook' ':' '[' { task_definition } ']'
;

task_definition =
    'task' ':' identifier ,
    [ loop_clause ] ,
    'run' ':' '[' { unit_definition } ']'
;

unit_definition =
    'action' ':' identifier ,
    'method' ':' identifier ,
    'name' ':' identifier ,
    'desc' ':' string ,
    'endpoint' ':' expression ,
    'params' ':' '{' { param_entry } '}' ,
    [ loop_clause ]
;

param_entry =
    identifier ':' value
;

loop_clause =
    'loop' ':' '{' ,
        'iterator' ':' identifier ,
        'items' ':' '[' { value } ']' ,
    '}'
;

workflow =
    'workflow' ':' '[' { workflow_step } ']'
;

workflow_step =
    'step' ':' identifier ,
    'mode' ':' ( 'sequential' | 'parallel' ) ,
    'when' ':' expression ,
    'run' ':' '[' { step_run_item } ']' ,
    [ loop_clause ] ,
    'next' ':' '[' { next_clause } ']'
;

step_run_item =
    ( 'task' ':' identifier | 'action' ':' identifier | 'playbook' ':' identifier ) ,
    [ 'until' ':' expression ]
;

next_clause =
    'when' ':' expression ,
    'then' ':' '[' { identifier } ']'
;

value =
    string | number | boolean | expression
;

expression =
    quoted_template
;

quoted_template =
    '"' '{{' { identifier | operator | literal } '}}' '"'
;

identifier =
    letter , { letter | digit | '_' }
;

string =
    '"' , { character } , '"'
;

number =
    [ '-' ] , digit , { digit }
;

boolean =
    'true' | 'false'
;

letter =
    'A' | 'B' | 'C' | 'D' | 'E' | 'F' | 'G' | 'H' | 'I' | 'J' | 'K' | 'L' | 'M'
    | 'N' | 'O' | 'P' | 'Q' | 'R' | 'S' | 'T' | 'U' | 'V' | 'W' | 'X' | 'Y' | 'Z'
    | 'a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g' | 'h' | 'i' | 'j' | 'k' | 'l' | 'm'
    | 'n' | 'o' | 'p' | 'q' | 'r' | 's' | 't' | 'u' | 'v' | 'w' | 'x' | 'y' | 'z'
;

digit =
    '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
;

character =
    ? any Unicode character except " and control characters ?
;

operator =
    '==' | '!=' | '<' | '>' | '<=' | '>=' | 'and' | 'or' | '.'
;

literal =
    string | number | boolean
;
```
Mermaid
```
graph TD
  Playbook --> Metadata
  Playbook --> Environment
  Playbook --> Context
  Playbook --> Workbook
  Playbook --> Workflow

  Metadata --> apiVersion
  Metadata --> kind
  Metadata --> name
  Metadata --> path

  Environment --> env_entry
  Context --> context_entry
  Context --> jobId
  Context --> steps
  Context --> state
  Context --> results

  Workbook --> task_definition
  task_definition --> unit_definition
  unit_definition --> action
  unit_definition --> method
  unit_definition --> name
  unit_definition --> desc
  unit_definition --> endpoint
  unit_definition --> params

  Workflow --> workflow_step
  workflow_step --> step
  workflow_step --> mode
  workflow_step --> when
  workflow_step --> run
  workflow_step --> next
```

## 5. Semantics
### 5.1 Playbook Composition
A __playbook__ consists of structured sections: `metadata`, `environment`, `context`, `workbook`, and `workflow`. Each section carries a specific responsibility:
- __Metadata__ identifies the playbook in the system.
- __Environment__ provides configuration inputs.
- __Context__ describes the runtime state and step statuses.
- __Workbook__ defines executable tasks.
- __Workflow__ orchestrates tasks into logical phases or steps.

### 5.2 Loop Execution
- __loop_clause__ is optional and can appear within:
  - Task definitions (`task_definition`)
  - Unit definitions (`unit_definition`)
  - Step definitions (`workflow_step`)

- A __loop clause__ enables iteration over a list of values (`items`) using a declared `iterator`.
- __When__ used in `step_run_item`, the entire run block is repeated for each item in the loop.

### 5.3 Execution Modes
- Workflow steps execute in either `"sequential"` or `"parallel"` mode.
- The `when` condition gates the step's execution.
- The `next` clause defines downstream step transitions based on conditions.

### 5.4 Contextual Expressions
- Expressions within templates like `"{{ context.jobId }}"` support referencing current context, environment, or loop variables.
- All expressions must evaluate to valid scalar values (string, number, or boolean).

### 6. Conformance Criteria
A playbook is conformant with this specification if:
- Its syntax adheres to the grammar in Section 4.
- All required fields are provided (e.g., metadata fields, task/action names).
- Loop clauses, if used, are well-formed with non-empty `items` arrays.
- Identifiers are unique within their scopes (e.g., task names within workbook).
- Workflow steps reference valid and declared tasks or actions.

### 7. Usage Notes
- Loop clauses should be preferred over manual repetition for data-driven iterations.
- Step-level loops enable dynamic routing when paired with conditional `next` clauses.
- Nested playbooks may be used for composability and reuse.

### 8. [NoETL Playbook SQL-like Specification](https://github.com/noetl/noetl/wiki/NoETL-Playbook-SQL%E2%80%90like-Specification)

### 9. YAML example of a NoETL Playbook
```yaml
apiVersion: v1
kind: Playbook
name: process_orders
path: workflows/orders/main.yaml

environment:
  region: us-west
  debug: true
  api_url: https://api.example.com/orders

context:
  jobId: "{{ job.uuid }}"
  state: pending
  steps:
    - step: fetch_orders
      status: completed
  results: {}

workbook:
  - task: fetch_orders
    loop:
      iterator: customer
      items: ["cust1", "cust2", "cust3"]
    run:
      - action: call_api
        method: GET
        name: fetchData
        desc: Fetch customer orders
        endpoint: "{{ environment.api_url }}/{{ customer }}"
        params:
          token: "{{ context.token }}"
        loop:
          iterator: page
          items: [1, 2, 3]

  - task: validate_orders
    run:
      - action: validate
        method: POST
        name: validateResponse
        desc: Validate order structure
        endpoint: "{{ environment.validation_url }}"
        params:
          schema: orderSchema
          payload: "{{ results.fetch_orders }}"

workflow:
  - step: fetch_data
    mode: sequential
    when: "{{ context.state == 'pending' }}"
    loop:
      iterator: store
      items: ["storeA", "storeB"]
    run:
      - task: fetch_orders
        until: "{{ results.fetch_orders != null }}"
    next:
      - when: "{{ true }}"
        then: [validate_data]

  - step: validate_data
    mode: parallel
    when: "{{ results.fetch_orders != null }}"
    run:
      - task: validate_orders
      - action: audit_log
        method: POST
        name: logStep
        desc: Log the validation step
        endpoint: "{{ environment.audit_url }}"
        params:
          step: validate_data

  - step: nested_processing
    mode: sequential
    when: "{{ results.validate_orders == 'success' }}"
    run:
      - playbook: subflows/post_processing.yaml
        until: "{{ context.state == 'done' }}"
```