# allocation

How much of a fixed pool does each recipient get?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "credit-pool-split",
  "name": "Even Three-Way Split",
  "mode": "allocation",
  "pool": { "total": 100, "unit": "credits" },
  "recipients": [{ "id": "alpha", "weight": 1 }, { "id": "beta", "weight": 1 }, { "id": "gamma", "weight": 1 }],
  "rules": []
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.recipients`: each recipient's `allocation` and `pct`.
- `result.pool`: `allocated` and `remaining`.
