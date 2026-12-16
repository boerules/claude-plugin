# BOE MCP tools

The BOE MCP server at `https://mcp.boerules.com/mcp` serves seven tools. Each block names the tool, its purpose, the fields it requires and one call. The values in each call are examples. `shortCode`, `batchCode` and `executionId` come from earlier answers.

A refused call comes back as a tool error. Its first line reads `BOE answered`, then the status, the reason and BOE's sentence. Read the sentence, fix the call and send it again.

## register_ruleset

Registers a ruleset definition as a new version and makes it live in the first environment of the key's organization, usually Dev.

Required: `rulesetDefinition`, one JSON object holding `id` and `mode`. `references/rulesets/<mode>.md` has a definition per engine.

```json
{
  "rulesetDefinition": {
    "id": "credit-score",
    "name": "Credit score",
    "mode": "scoring",
    "config": { "strategies": ["weighted-percent"] },
    "rules": [
      { "id": "no-missed-payments", "name": "No missed payments", "inputs": [{ "name": "app", "type": "Applicant", "where": ["equals", "$app.missedPayments", 0] }],
        "then": { "score": 100, "weight": 0.6 } },
      { "id": "low-debt-ratio", "name": "Low debt ratio", "inputs": [{ "name": "app", "type": "Applicant", "where": ["lessThan", "$app.debtRatio", 0.3] }],
        "then": { "score": 100, "weight": 0.4 } }
    ]
  }
}
```

The answer carries `rulesetId`, `shortCode`, `engineMode`, `version`, `created` and `executeUrl`. `created` is `false` when the definition matches the stored version.

## execute_ruleset

Runs one ruleset on facts and returns the decision. Each call writes one decision log entry.

Required: `rulesetShortCode` and `facts`. Facts group by type. Set `includeLineage` to `true` to get the lineage record in the answer.

```json
{
  "rulesetShortCode": "k7m2qp",
  "facts": { "Applicant": { "id": "applicant-001", "missedPayments": 0, "debtRatio": 0.25 } },
  "includeLineage": true
}
```

The answer carries `executionId`, `result`, `engineMode`, `version`, `executionTimeMs` and `totalTimeMs`. Pricing rulesets also take `pricingRuleId` and `pricingScenarioName`.

## submit_batch

Queues one execution per item, up to 100 items, and returns at once.

Required: `rulesetShortCode` and `batchItems`, a list of objects that each hold `facts`.

```json
{
  "rulesetShortCode": "k7m2qp",
  "batchItems": [
    { "facts": { "Applicant": { "id": "applicant-001", "missedPayments": 0, "debtRatio": 0.25 } } },
    { "facts": { "Applicant": { "id": "applicant-002", "missedPayments": 3, "debtRatio": 0.55 } } }
  ]
}
```

The answer carries `batchCode`, `totalItems` and status `pending`.

## get_batch_status

Reads a batch's progress. Batch item results come back from this tool only.

Required: `batchCode`. Set `includeBatchItems` to `true` to read a page of items with each item's `result`.

```json
{ "batchCode": "b4tch9", "includeBatchItems": true, "batchItemsLimit": 25 }
```

Status `pending` and `processing` mean items are still running. Call again after a few seconds. `completed`, `partial` and `failed` are final.

## list_executions

Lists decision log entries from single `execute_ruleset` calls, newest first.

Required: nothing. Filter by `rulesetId`, `engineModes`, a `createdFrom` and `createdUntil` window of at most 90 days, or `searchText`.

```json
{ "engineModes": ["scoring"], "pageLimit": 10 }
```

Pass `nextPageCursor` from the answer as `pageCursor` to read the next page.

## get_execution

Reads one decision log entry by its `executionId`.

Required: `executionId`, the UUID `execute_ruleset` or `list_executions` answered.

```json
{ "executionId": "6f1c2b9e-8d4a-4c53-9b7e-2a5d1e0f3c84" }
```

The answer carries `executionSucceeded`, `executionResultFragment`, `lineageRequested` and `lineageAvailable`. The lineage record itself comes inline from `execute_ruleset`.

## list_rulesets

Lists the rulesets the key may read, with each ruleset's `shortCode`, `engineMode`, `activeVersion` and `rulesetState`.

Required: nothing. Filter by `searchText`, `engineType`, `rulesetState` or `requiredTags`.

```json
{ "searchText": "credit", "engineType": "scoring" }
```

Pass a `shortCode` from the answer to `execute_ruleset`.
