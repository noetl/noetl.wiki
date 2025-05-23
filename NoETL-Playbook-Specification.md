# Syntax and Semantics of Workflow Execution Template

## 1. Scope
This document defines the syntax and semantics of the NoETL Playbook language, a schema-based declarative format for defining executable data driven workflows. It specifies how playbooks are structured and how execution logic, data flow, and control flow are modeled using a domain-specific configuration format.

## 2. Normative References
- ISO/IEC 14977:1996(E) - Information technology — Syntactic metalanguage — Extended BNF

## 3. Terms and Definitions
For the purposes of this document, the following terms apply:
- __Playbook__: A top-level workflow container defining metadata, context, environment, a workbook of tasks, and a workflow of steps.
- __Metadata__: Information that identifies the playbook including apiVersion, kind, name, and path.
- __Environment__: Configuration inputs that parameterize playbook execution.
- __Context__: Runtime state information available across workflow execution, including job identifiers and step statuses.
- __Workbook__: A collection of executable tasks that define the operational units of work.
- __Task__: A logical unit of work composed of multiple executable actions.
- __Action__: A primitive execution unit block, specifying a method, endpoint, and parameters.
- __Loop Clause__: A control structure to iterate over items using a defined iterator.
- __Template Loop__: A Jinja2-style loop construct for generating multiple task, action, or step instances.
- __Workflow__: A sequence of orchestrated steps that defines execution flow.
- __Step__: A workflow phase that orchestrates tasks, actions, another playbooks in sequential or parallel execution mode.
- __Next Clause__: A condition-based transition that determines which steps to execute next.
- __Expression__: A template-based reference that can access context, environment variables, or operation results.

## 4. Syntax Rules
### 4.1 EBNF Grammar
```ebnf
(* NoETL Playbook EBNF Grammar *)

(* The grammar is defined using Extended Backus-Naur Form (EBNF) syntax. *)

(* A playbook consists of metadata, environment, context, workbook, and workflow. *)

(* The playbook rule is the top-level structure, consists of 5 main parts in sequence. *)

playbook =
    metadata ,
    environment ,
    context ,
    workbook ,
    workflow
;

(* metadata rule defines the playbook's identity and location. *)

metadata =
    'apiVersion' ':' string ,
    'kind' ':' 'Playbook' ,
    'name' ':' string ,
    'path' ':' string
;

(* environment rule defines the configuration inputs for the playbook. *)

environment =
    'environment' ':' '{' { key_value_entry } '}'
;

(* context rule describes the runtime state and step statuses. *)

context =
    'context' ':' '{' ,
        { key_value_entry } ,
        'jobId' ':' expression ,
        'steps' ':' '[' { step_status } ']' ,
        'state' ':' identifier ,
        'results' ':' '{' '}' ,
    '}'
;

step_status =
    'step' ':' identifier ,
    'status' ':' identifier
;


(* workbook rule defines named tasks composed of units. *)

workbook =
    'workbook' ':' '[' { task_definition } ']'
;

task_definition =
    [ loop_clause ] ,
    'task' ':' identifier ,
    [ 'mode' ':' ( 'sequential' | 'parallel' ) ] ,
    [ loop_clause ] ,
    'run' ':' '[' { action_definition } ']'
;

(* action_definition rule defines the executable units. An action is the smallest executable unit. *)

action_definition =
    'action' ':' identifier ,
    [ 'mode' ':' ( 'sequential' | 'parallel' ) ] ,
    'method' ':' identifier ,
    'name' ':' quoted_template ,
    'desc' ':' string ,
    'endpoint' ':' expression ,
    'params' ':' '{' { key_value_entry } '}' ,
    [ loop_clause ] ,
    [ 'run' ':' '[' { action_definition } ']' ]
;

key_value_entry =
    identifier ':' value
;

(* loop_clause rule defines the iteration structure for for units or tasks, and steps. *)

loop_clause =
    'loop' ':' string_expression
;

(* workflow rule orchestrates the execution of tasks, actions and transitions in a defined order. *)

workflow =
    'workflow' ':' '[' { workflow_step } ']'
;

workflow_step =
    'step' ':' identifier ,
    [ 'mode' ':' ( 'sequential' | 'parallel' ) ] ,
    [ 'when' ':' expression ] ,
    [ loop_clause ] ,
    'run' ':' '[' { step_run_item } ']' ,
    [ 'next' ':' '[' { next_clause } ']' ]
;


step_run_item =
    ( 'task' ':' identifier | 'action' ':' identifier | 'playbook' ':' identifier ) ,
    [ 'until' ':' expression ]
;

(* next_clause rule defines the conditions for transitioning to the next steps. *)

next_clause =
    'when' ':' expression ,
    'then' ':' '[' { identifier } ']'
;


(* The value and expression rules. *)

value =
    literal | quoted_template | list | dictionary
;

expression =
    string_expression
;

quoted_template =
    '"' , { template_char } , '"'
;


string_expression =
    { character }
;

list =
    '[' [ value { ',' value } ] ']'
;

dictionary =
    '{' [ key_value_entry { ',' key_value_entry } ] '}'
;

(* Rule of primitives. *)


literal =
    string | number | boolean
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

identifier =
    letter , { letter | digit | '_' }
;

letter =
    'A' | 'B' | 'C' | 'D' | 'E' | 'F' | 'G' | 'H' | 'I' | 'J' | 'K' | 'L' | 'M' |
    'N' | 'O' | 'P' | 'Q' | 'R' | 'S' | 'T' | 'U' | 'V' | 'W' | 'X' | 'Y' | 'Z' |
    'a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g' | 'h' | 'i' | 'j' | 'k' | 'l' | 'm' |
    'n' | 'o' | 'p' | 'q' | 'r' | 's' | 't' | 'u' | 'v' | 'w' | 'x' | 'y' | 'z'
;

digit = '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9';

template_char =
    character | '{' | '}' | '.' | '_' | '[' | ']' | '(' | ')' | '+' | '-' | '/' | '*' | ' '
;

operator = '==' | '!=' | '<' | '>' | '<=' | '>=' | 'and' | 'or' | '.';

character = unicode_safe_char;

(* unicode_safe_char is any valid Unicode character excluding double-quote (\") and control characters U+0000 to U+001F and U+007F. *)
unicode_safe_char =
    ? any Unicode character except double-quote (\") and control characters U+0000 to U+001F and U+007F ?
```

### 4.2 Mermaid diagram
```mermaid
graph TD
  Playbook --> Metadata
  Playbook --> Environment
  Playbook --> Context
  Playbook --> Workbook
  Playbook --> Workflow

  Metadata --> apiVersion
  Metadata --> kind
  Metadata --> playbook_name
  Metadata --> path

  Environment --> env_entry
  Context --> context_entry
  Context --> jobId
  Context --> steps
  Context --> state
  Context --> results

  Workbook --> task_definition
  task_definition --> unit_definition
  task_definition --> loop_clause
  unit_definition --> action
  unit_definition --> method
  unit_definition --> unit_name
  unit_definition --> desc
  unit_definition --> endpoint
  unit_definition --> params
  unit_definition --> loop_clause

  Workflow --> workflow_step
  workflow_step --> step
  workflow_step --> mode
  workflow_step --> when
  workflow_step --> run
  workflow_step --> loop_clause
  workflow_step --> next

  next --> when_expression
  next --> then_steps
  next --> template_if_block
  template_if_block --> then_steps

```

## 5. Semantics
### 5.1 Playbook Composition
A __playbook__ consists of structured sections: `metadata`, `environment`, `context`, `workbook`, and `workflow`.   
Each section carries a specific responsibility:
- `Metadata` identifies the playbook in the system.
- `Environment` provides configuration inputs.
- `Context` describes the runtime state and step statuses.
- `Workbook` defines executable tasks.
- `Workflow` orchestrates tasks into logical phases or steps.

### 5.2 Loop Clause
The loop clause is a first-class language construct with the syntax:
```yaml
loop: for <variable> in <iterable_expression>
```
- It may appear in:
  - Task definitions (`workbook` tasks)
  - Action definitions (inside `task` or `action`)
  - Workflow steps (`workflow`)

- Each iteration produces a unique runtime instance of the task, action, or step with the loop variable bound for all expressions inside.

- Iterables can be:
  - Lists or arrays
  - Context or result references (e.g., `result.customer.list`)
  - Literal lists (e.g., `['storeA', 'storeB']`)

### 5.3 Execution and Control Flow
- Execution order is defined by the nesting of `run` blocks and the sequence of steps in `workflow`.
- Each `run` block may contain tasks or actions, which can themselves contain nested runs.
- The `mode` clause (optional) controls concurrency:
  - `"sequential"`: run each item one after another.
  - `"parallel"`: run all items concurrently.
- The `until` clause acts as a **wait or retry condition** on tasks or steps:
  ```yaml
  until: <expression>
  ```
The execution will pause or retry until the condition evaluates to true.

- The when clause is a **conditional execution predicate** for steps or runs:
  ```yaml
  when: <expression>
  ```
Steps or runs are executed only if the condition evaluates to true.


### 5.4 Step Transitions

- The next clause specifies the next steps conditionally:
  ```yaml
  next:
    - when: <expression>
      then: [step_a, step_b]
    - when: <expression>
      then: [step_c]
   
  ```
- Conditions are evaluated in order; the first matching `when` triggers its `then` step(s).

### 5.5 Expressions and Context

- Expressions in `loop`, `when`, `until`, `endpoint`, `params`, and other fields use a lightweight expression language (not strictly Jinja2).
- Available variables include:
  - `environment`: configuration inputs
  - `context`: runtime state, including job data, step statuses, and results
  - Loop variables (from `loop` clauses)
- Expressions support:
  - Attribute access (e.g., `results.fetch_orders`)
  - Boolean logic
  - Comparisons
  - Simple list/dict literals
- Expressions do not require Jinja2-style double braces `"{{ }}"` and are evaluated directly.

### 5.6 Results and Context Mutation
- Task and action results are stored in `context.results` keyed by task and step names.
- Loop iterations produce indexed results accessible via the loop variable context.
- Results can be referenced in expressions for downstream logic.

### 6. Conformance Criteria
A playbook is conformant with this specification if all of the following conditions are satisfied:

- __Syntax correctness__  
  The playbook adheres to the grammar defined in Section 4, including proper structure for `loop`, `when`, `until`, `next`, `run`, and `mode`.

- __Required fields__  
  All mandatory fields are present:
  - `environment` is defined with key-value pairs.
  - Each `workbook` task has a unique `task` name and valid `run` definitions.
  - Each `workflow` step has a unique `step` name and valid `run`, `when`, and `next` clauses.

 - __Loop clauses__  
   - All `loop` fields must use the exact syntax: `for <variable> in <expression>`.
   - The `<expression>` must evaluate to an iterable at runtime (e.g., list, array, result reference).
   - Loop variables must be uniquely scoped within the task or step where they appear.

- __Uniqueness constraints__
  - `task` names in the `workbook` must be unique.
  - `step` names in the `workflow` must be unique.
  - `action` names (if specified) must be unique within their `task`.

- __Valid references__   
  - All tasks referenced in `workflow` `step` `run` blocks must exist in the `workbook`.
  - Expressions in `loop`, `when`, `until`, `next`, `endpoint`, and `params` must reference resolvable variables from `environment`, `context`, or loop variables.

- __Execution mode__  
  - Only `"sequential"` and `"parallel"` are valid values for the `mode` field.

- __Conditional transitions__  
  - `next` clauses may include one or more `when` conditions, each followed by a `then` target step list.
  - All target step names listed in `then` clauses must exist in the `workflow`.

- __Results and context tracking__  
  - Each task/action execution must store results under `context.results`.
  - When loops are used, results must be stored with keys that reflect the loop variable's value.

- __No circular dependencies__  
  - The directed execution graph formed by `next` transitions must be acyclic.



### 7. Usage Notes
- __Use `loop` for scalability__  
Prefer `loop: for var in iterable` over repeating similar blocks manually. It improves readability and dynamic adaptability.

- __Leverage `mode` for concurrency control__
  - Use `parallel` when independent actions can run simultaneously.
  - Use `sequential` to enforce strict ordering.

- __Use `until` for polling or retry logic__  
  Add `until` clauses to retry tasks or steps until a success condition is met.

- __Control execution with `when`__  
  Apply `when` to tasks, actions, or steps to execute them only when specific runtime conditions are satisfied.

- __Direct flow with `next`__  
  Use `next` with conditional transitions to create dynamic, branching workflows.

- __Write plain expressions__  
  Expressions like `results.fetch_orders is not none` are evaluated directly. Do not wrap them in Jinja2 syntax ({{ }}).

- __Enable reuse with playbook references__  
  Run nested or external playbooks using:
  ```yaml
  - playbook: path/to/another_playbook.yaml 
  ```

- __Index results by loop variable__  
  Results from looped tasks/actions are stored per iteration:
  ```yaml
  context.results[step][task][action][item]
  ```

- __Avoid expression side-effects__  
  Expressions should be pure and return values only. Logic with effects should go in tasks or actions.

- __Use unique names__  
  Ensure all `task`, `step`, and `action` names are unique to aid in traceability and debugging.

### 8. YAML example of a NoETL Playbook
```yaml
apiVersion: noetl.io/v1
kind: Playbook
name: process_orders
path: workflows/orders/main.yaml

environment:
  region: us-west
  api_url: https://api.example.com/orders
  validation_url: https://api.example.com/validate
  audit_url: https://api.example.com/audit

context:
  jobId: "{{ job.uuid }}"
  state: pending
  steps:
    - step: fetch_orders
      status: completed
  results: {}

workbook:
  - task: fetch_orders
    mode: parallel
    loop: for customer in result.customer.list
    run:
      - action: call_api
        mode: parallel
        method: GET
        name: "fetchData_{{ customer }}"
        desc: "Fetch orders for {{ customer }}"
        endpoint: "{{ environment.api_url }}/{{ customer }}"
        params:
          token: "{{ context.token }}"
        run:
          - action: call_api
            loop: for order in result
            method: GET
            name: "fetchOrder_{{ order }}"
            desc: "Fetch order details for {{ customer }}"
            endpoint: "{{ environment.api_url }}/{{ customer }}/orders/{{ order }}"
            params:
              token: "{{ context.token }}"

  - task: validate_orders
    run:
      - action: validate
        method: POST
        name: validateData
        desc: Validate the fetched orders
        endpoint: "{{ environment.validation_url }}"
        params:
          schema: orderSchema
          payload: "{{ results.fetch_orders }}"

workflow:
  - step: fetch_data
    loop: for store in ['storeA', 'storeB']
    run:
      - task: fetch_orders
        until: results.fetch_orders is not none
    next:
      - when: results.fetch_orders is not none
        then: [validate_data, validate_data2]
      - when: results.fetch_orders is none
        then: [validate_data2]

  - step: validate_data
    when: results.fetch_orders is not none
    run:
      - task: validate_orders
      - action: audit_log
        method: POST
        name: logValidation
        desc: Log validation results
        endpoint: "{{ environment.audit_url }}"
        params: {}

  - step: validate_data2
    when: results.fetch_orders is not none
    run:
      - task: validate_orders
      - action: audit_log
        method: POST
        name: logValidation
        desc: Log validation results
        endpoint: "{{ environment.audit_url }}"
        params: {}
```