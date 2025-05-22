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
(* Each section is defined with its own structure and rules. *)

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
environment = 'environment' ':' '{' { env_entry } '}';

env_entry = identifier ':' value;

(* context rule describes the runtime state and step statuses. *)
context =
    'context' ':' '{' ,
        { context_entry } ,
        'jobId' ':' expression ,
        'steps' ':' '[' { step_status } ']' ,
        'state' ':' identifier ,
        'results' ':' '{' '}' ,
    '}'
;

context_entry = identifier ':' value;

step_status =
    'step' ':' identifier ,
    'status' ':' identifier
;

(* workbook rule defines named tasks composed of units. *)
workbook = 'workbook' ':' '[' { task_definition } ']';

task_definition =
    [ template_loop_begin ] ,
    'task' ':' identifier ,
    [ loop_clause ] ,
    'run' ':' '[' { unit_definition } ']' ,
    [ template_loop_end ]
;

(* unit_definition rule defines the executable units. A unit is the smallest executable action. *)
unit_definition =
    'action' ':' identifier ,
    'method' ':' identifier ,
    'name' ':' identifier ,
    'desc' ':' string ,
    'endpoint' ':' expression ,
    'params' ':' '{' { param_entry } '}' ,
    [ loop_clause ]
;

param_entry = identifier ':' value;

(* loop_clause rule defines the iteration structure for for units or tasks, and steps. *)
loop_clause =
    'loop' ':' '{' ,
        'iterator' ':' identifier ,
        'items' ':' list ,
    '}'
;

(* workflow rule orchestrates the execution of tasks, actions and transitions in a defined order. *)
workflow = 'workflow' ':' '[' { workflow_step } ']';

workflow_step =
    [ template_if_block_begin ] ,
    'step' ':' identifier ,
    [ 'mode' ':' ( 'sequential' | 'parallel' ) ] ,
    [ 'when' ':' expression ] ,
    'run' ':' '[' { step_run_item } ']' ,
    [ loop_clause ] ,
    'next' ':' '[' { next_clause } ']' ,
    [ template_if_block_end ]
;

step_run_item =
    ( 'task' ':' identifier | 'action' ':' identifier | 'playbook' ':' identifier ) ,
    [ 'until' ':' expression ]
;

(* next_clause rule defines the conditions for transitioning to the next steps. *)
next_clause =
    ( 'when' ':' expression , 'then' ':' '[' { identifier } ']' )
    | ( template_if_block_begin , '[' { identifier } ']' , template_if_block_end )
;

(* Embeds template logic using Jinja2. *)
template_loop_begin = '{% for ' identifier ' in' list ' %}' ;
template_loop_end   = '{% endfor %}' ;

template_if_block_begin = '{% if ' expression ' %}' ;
template_if_block_end   = '{% endif %}' ;

(* The value and expression rules. *)
value = literal | quoted_template | list | dictionary;

expression = quoted_template;

quoted_template = '"' '{{' { identifier | operator | literal | '.' } '}}' '"';

list = '[' [ value { ',' value } ] ']';

dictionary = '{' [ identifier ':' value { ',' identifier ':' value } ] '}';

(* Rule: Primitives. *)

literal = string | number | boolean;

string = '"' , { character } , '"';

number = [ '-' ] , digit , { digit };

boolean = 'true' | 'false';

identifier = letter , { letter | digit | '_' };

letter =
    'A' | 'B' | 'C' | 'D' | 'E' | 'F' | 'G' | 'H' | 'I' | 'J' | 'K' | 'L' | 'M' |
    'N' | 'O' | 'P' | 'Q' | 'R' | 'S' | 'T' | 'U' | 'V' | 'W' | 'X' | 'Y' | 'Z' |
    'a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g' | 'h' | 'i' | 'j' | 'k' | 'l' | 'm' |
    'n' | 'o' | 'p' | 'q' | 'r' | 's' | 't' | 'u' | 'v' | 'w' | 'x' | 'y' | 'z'
;

digit = '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9';

operator = '==' | '!=' | '<' | '>' | '<=' | '>=' | 'and' | 'or' | '.';

character = unicode_safe_char;

(* unicode_safe_char is any valid Unicode character excluding double-quote (\") and control characters U+0000 to U+001F and U+007F. *)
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

### 5.2 Loop Execution
A __template loop__ uses Jinja2-style syntax:
```jinja2
{% for variable in iterable %}
  ...block...
{% endfor %}
```
where iterable is a list literal, identifier, or expression.

- Template loops may appear in:
  - Task definitions (`task_definition`)
  - Unit definitions (`unit_definition`)
  - Step definitions (`workflow_step`)

Each loop iteration results in a unique runtime instance of the block with variable substituted in all expressions within.

In `workflow_step`, when `loop_clause` is used inside the step, the entire step, including its `run` logic and `next`, is replicated per `item`.

- __When__ used in `step_run_item`, the entire run block is repeated for each item in the template loop.

### 5.3 Execution Modes
- A workflow step can be executed in `"sequential"` or `"parallel"` mode.
  - Each step may include a condition using either:
    - A simple expression:
      ```yaml
      when: "{{ context.ready }}"
      ```
    - A templated conditional block:
      ```jinja2
      {% if context.state == 'pending' %}
      step: fetch_data
      ...
      {% endif %}
      ```
    - This makes the `when` field optional when a _Jinja2_ `{% if %}` block is used around the entire step.
    - The `next` clause defines conditional or unconditional transitions to later steps. These can be declared as:
      ```yaml
      next:
        - when: "{{ condition }}"
          then: [step_a, step_b]
      ```
      or as a templated control structure:
      ```jinja2
        {% if condition %}
        next:
          - then: [step_a]
        {% else %}
        next:
            - then: [step_b]
        {% endif %}
      ```

    - The `when` clause can be also a block:
      ```
      when: |
        {% if context.state == 'pending' %}
          true
        {% else %}
          false
        {% endif %}
      then: [step_a, step_b]
      ```

### 5.4 Contextual Expressions

- Any field value (e.g., endpoint, message, param) can contain a Jinja2-style expression wrapped in double braces: `"{{ ... }}"`.
- Variables available in expressions:
  - `environment` variables
  - `context` values
  - loop iterator variables (e.g., `contract`, `region`)
- Template logic supports the full Jinja2 language: filters, expressions, conditionals, and loops.
- Expressions must ultimately resolve to scalar values (string, number, boolean) at runtime.


### 6. Conformance Criteria
A playbook is conformant with this specification if:
- Its syntax adheres to the grammar in Section 4.
- All required fields are provided (e.g., metadata fields, task/action names).
- Template loops, if used, are well-formed with valid iterable expressions.
- Identifiers are unique within their scopes (e.g., task names within workbook).
- Workflow steps reference valid and declared tasks or actions.

### 7. Usage Notes
- Prefer `{% for ... in ... %}` over manual repetition for scalable, dynamic step generation.
- Use `{% if ... %}` blocks in place of when: fields to reduce verbosity and increase clarity.
- Transitions declared in next using Jinja2 `if/else` enable expressive control flow.
- Contextual expressions should be minimal and pure — no side-effects.
- External playbooks (`playbook: path/to/other_playbook.yaml`) support reuse and nesting.
- Results from looped actions are stored per iterator (e.g., `context.results[step][task][unit][item]`).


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
    # loop: {% for customer in ["cust1", "cust2", "cust3"] %}
    run:
      {% for customer in {{ .result.customer.list  }} %}
      - action: call_api
        mode: parallel
        method: GET
        name: fetchData_{{ customer }}
        desc: Fetch orders for {{ customer }}
        endpoint: "{{ environment.api_url }}/{{ customer }}"
        params:
          token: "{{ context.token }}"
        run:
          {% for customer in {{ .result.  }} %}
          - action: call_api
            method: GET
            name: fetchData_{{ customer }}
            desc: Fetch orders for {{ customer }}
            endpoint: "{{ environment.api_url }}/{{ customer }}"
            params:
              token: "{{ context.token }}"
          {% endfor %}
      {% endfor %}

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
    # mode: sequential
    # when: "{{ context.state == 'pending' }}"
    run:
      {% for store in ["storeA", "storeB"] %}
      - task: fetch_orders
        until: "{{ results.fetch_orders is not none }}"
      {% endfor %}

    next:
        {% if results.fetch_orders is not none %}
        [validate_data]
        {% endif %}

  {% if results.fetch_orders is not none %}
  - step: validate_data
    # mode: parallel
    run:
      - task: validate_orders
      - action: audit_log
        method: POST
        name: logValidation
        desc: Log validation results
        endpoint: "{{ environment.audit_url }}"
        params:
          step: validate_data
  {% endif %}

```