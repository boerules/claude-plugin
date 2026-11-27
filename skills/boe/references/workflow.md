# The BOE workflow

Five steps, in order: pick the engine, author the ruleset, register it, execute it, read the result and the lineage. Every call carries a BOE project API key. The key belongs to one environment, usually Dev.

## 1. Pick the engine

Match the request to a question in `engine-selection.md`. The engine mode goes in the definition as `mode` and stays fixed for the life of the ruleset.

## 2. Author the ruleset

Start from `rulesets/<mode>.md`. Keep its shape and change the names, fields and numbers.

- `id` is the ruleset's stable name, such as `credit-score`. A changed definition under the same `id` registers as a new version.
- Facts group by type. `{ "Applicant": { "income": 82000 } }` is one `Applicant` fact. A list holds several facts of one type.
- A rule input `{ "name": "app", "type": "Applicant" }` binds each `Applicant` fact as `app`. Conditions and expressions read it as `$app.income`.
- Register refuses a `$` name that no input of that rule binds.
- A bare string in a value slot names a handler, and register refuses it. Write a number or an expression such as `["multiply", 1, "$app.income"]`.

## 3. Register

Call `register_ruleset` with the definition as `rulesetDefinition`.

- `201` with `created` `true` stores a new version and makes it live in the key's first environment.
- `200` with `created` `false` means the definition matches the stored version. Sending it again is safe.
- `400` names what did not compile, with a JSON pointer such as `/rules/0/then`. Fix that part and register again.
- `403` means the key cannot register. A key bound to Production executes only.
- `409` means the `id` belongs to a ruleset of another mode, or a person archived it. Pick a new `id`.

Keep `shortCode` from the answer. `execute_ruleset` takes it as `rulesetShortCode`.

## 4. Execute

Call `execute_ruleset` with `rulesetShortCode` and `facts`. Set `includeLineage` to `true` to see why BOE decided.

- `400` lists `validationErrors`. Each carries `instancePath` and `message`. Fix the facts and call again.
- `404` with code `ruleset_not_live_in_environment` means the ruleset has no version live in the key's environment.
- `404` with no `code` and the sentence `Ruleset not found` means the short code is unknown to this key. Call `list_rulesets` to find the right `shortCode`.
- `410` means a person archived the ruleset. `429` means the account subscription refuses execution.

For many fact sets, call `submit_batch` with up to 100 `batchItems`. Then call `get_batch_status` with the `batchCode` until the status is `completed`, `partial` or `failed`. Set `includeBatchItems` to `true` to read each item's `result`. Batch item results come back from `get_batch_status` only.

## 5. Read the result and the lineage

`result` holds the decision. Its keys depend on the engine. `rulesets/<mode>.md` names the keys to read.

With `includeLineage` set to `true`, the answer carries `lineage`:

- `trace`: one row per rule or step. Each row carries `ruleId` and `fired`. Scoring rows add `impact` with the rule's `score` and `percentage`.
- `summary`: counts of rules evaluated and fired. Scoring adds a `narrative` sentence.
- `outliers`: rows that stand out, each with a `type` and a `reason`.
- `factSnapshot`, `inputHash`, `ruleSetHash` and `resultHash`: the facts and the hashes that pin this decision to its inputs and its version.
- `executionId` and `chainHash`: the identity of this decision in the decision log.

The `state-machine` lineage holds `events`, the transitions in order.

Quote the fired rules in every explanation of a decision. Keep the `executionId`. `get_execution` reads the decision log entry later, with `executionResultFragment` and `lineageAvailable`. `list_executions` finds entries by ruleset, engine mode, time window or text.
