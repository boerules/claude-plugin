---
name: boe
description: Register and run BOE rulesets for scoring, eligibility, risk, pricing, ranking, classification, routing, forecasting and other rule decisions. BOE is a business rule engine with 39 engines, plus the `q-evaluate` execution mode. This skill covers engine choice, a ruleset that registers for every mode, the seven tools of the BOE MCP server at https://mcp.boerules.com/mcp, the matching @boerules/sdk calls, and how to read the result and the lineage of each decision.
---

# BOE

BOE is a business rule engine. A ruleset holds the rules for one decision. BOE stores each ruleset as a version, runs it on facts and records every decision with its lineage.

## Workflow

1. Pick the engine. Match the request to a question in `references/engine-selection.md`. The answer is the engine `mode`.
2. Author the ruleset. Copy the `rulesetDefinition` from `references/rulesets/<mode>.md`. Change the names, fields and numbers. Keep `id` and `mode`.
3. Register it. Call `register_ruleset` with the definition as `rulesetDefinition`. Keep the `shortCode` from the answer.
4. Execute it. Call `execute_ruleset` with `rulesetShortCode` and `facts`. Set `includeLineage` to `true`.
5. Read the result. `result` holds the decision. `lineage.trace` lists each rule with `fired`. Quote the fired rules and keep the `executionId`.

`references/workflow.md` covers each step, every refusal and the batch path.

## Ruleset rules

- `id` is the ruleset's stable name. `mode` is one of the 39 engine modes or `q-evaluate`.
- Facts group by type: `{ "Applicant": { "income": 82000 } }`.
- A rule input `{ "name": "app", "type": "Applicant" }` binds the fact as `app`. Conditions read it as `$app.income`.
- Register refuses a `$` name that no input binds, and a bare string where a number or an expression belongs.
- Registering the same definition again answers `created` `false` and keeps the stored version.

## Tools

- `register_ruleset`: stores a definition as a new version, live in Dev.
- `execute_ruleset`: runs a ruleset on facts and returns the decision.
- `submit_batch`: queues up to 100 executions of one ruleset.
- `get_batch_status`: reads batch progress and each item's result.
- `list_executions`: lists decision log entries from single executions.
- `get_execution`: reads one decision log entry by `executionId`.
- `list_rulesets`: lists the rulesets the key reaches, with each `shortCode`.

`references/mcp-tools.md` has the required fields and one call per tool.

## Code path

Agents that write code use `@boerules/sdk`. `boe.register`, `boe.execute`, `boe.submitBatch`, `boe.getBatchStatus`, `boe.listExecutions` and `boe.getExecution` mirror the tools. `references/sdk.md` has each call.

`backward`, `relay` and `utility` read an engine option at execute. The MCP server sends none, so run those three with `@boerules/sdk`.

## References

- `references/workflow.md`: register, execute, batch and lineage, in order.
- `references/mcp-tools.md`: one block per tool with a call.
- `references/sdk.md`: the same flow in `@boerules/sdk`.
- `references/engine-selection.md`: one line per engine, the question it answers.
- `references/rulesets/<mode>.md`: a definition that registers, facts and the result keys, per engine.
