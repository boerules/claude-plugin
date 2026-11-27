# decay

How fresh is each record as its data ages?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "lead-freshness",
  "name": "Lead contact freshness",
  "mode": "decay",
  "strategy": "single-dimension",
  "entityType": "Lead",
  "dimension": { "id": "recency", "name": "Contact recency", "timestampField": "lastContact",
    "curve": "exponential", "timeUnit": "days", "halfLife": 30, "weight": 1 }
}
```

## Execute with `execute_ruleset`

BOE measures age from the time of the call.

```json facts
{ "Lead": [{ "id": "l1", "lastContact": "2026-11-01" }, { "id": "l2", "lastContact": "2026-08-15" }] }
```

## Read the result

- `result.entities`: per entity `compositeFreshness` and tier.
- `result.tierDistribution`: the count of entities per tier.
