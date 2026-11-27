# flow

Do throughput, work in process and lead time agree by Little's Law?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "ticket-flow",
  "name": "Derive Throughput",
  "mode": "flow",
  "observations": { "wip": 200, "leadTime": 5, "leadTimeUnit": "day" }
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.derived`: the quantity BOE computed.
- `result.throughput`: the derived throughput.
- `result.findings`: flags such as hidden work in process.
