# The same flow in @boerules/sdk

`@boerules/sdk` is the TypeScript client. Each call below mirrors one MCP tool. Install it with `npm install @boerules/sdk`. `createBOE()` reads the project key from `BOE_API_KEY` and targets `https://api.boerules.com/v1`.

## Register and execute

```ts
import { createBOE } from '@boerules/sdk';

const boe = createBOE();
const registered = await boe.register(creditScoreRuleset); // register_ruleset
const decision = await boe.execute(registered.shortCode, {
  Applicant: { id: 'applicant-001', missedPayments: 0, debtRatio: 0.25 },
}, { lineage: true }); // execute_ruleset with includeLineage

console.log(decision.result, decision.lineage, decision.executionId);
```

`creditScoreRuleset` is the `rulesetDefinition` object from `references/rulesets/scoring.md`. `execute` takes `{ version: '1.0.0' }` to pin a version.

## Engine options

`backward`, `relay` and `utility` read engine options at execute, such as `goal`. The SDK sends `options` as written. `ExecuteOptions` lists the common fields only, so type the object yourself.

```ts
const engineOptions: Record<string, unknown> = { goal: 'eligible-for-basic-discount' };
const proof = await boe.execute(shortCode, facts, engineOptions);
```

## Batch

```ts
const batch = await boe.submitBatch(shortCode, [{ facts: first }, { facts: second }]); // submit_batch
const status = await boe.pollBatch(batch.batchCode); // get_batch_status until final
const page = await boe.getBatchItems(batch.batchCode, { limit: 25 }); // includeBatchItems
```

## Decision log

```ts
const recent = await boe.listExecutions({ engineMode: 'scoring', limit: 10 }); // list_executions
const entry = await boe.getExecution(recent.executions[0].executionId); // get_execution
```

`list_rulesets` has no SDK method. Use the MCP tool or the console.

## Errors

Every error extends `BOEError` and carries `code` and `status`. `BOEFactValidationError` lists `validationErrors` for facts that fail the input schema. `BOERulesetNotLiveInEnvironmentError` means nothing is live in the key's environment. `BOERegistrationError` carries the register refusal sentence.
