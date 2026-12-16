# ensemble

What one score do several member models agree on?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "vendor-ensemble",
  "name": "Vendor ensemble",
  "mode": "ensemble",
  "config": { "strategy": "weighted-average" },
  "members": [
    { "id": "revenue", "name": "Revenue model", "weight": 0.6, "ruleset": { "id": "revenue-model", "mode": "scoring", "rules": [
      { "id": "revenue-score", "name": "Revenue score", "inputs": [{ "name": "v", "type": "Vendor" }], "then": { "score": ["multiply", 1, "$v.revenue"] } }
    ] } },
    { "id": "risk", "name": "Risk model", "weight": 0.4, "ruleset": { "id": "risk-model", "mode": "scoring", "rules": [
      { "id": "risk-score", "name": "Risk score", "inputs": [{ "name": "v", "type": "Vendor" }], "then": { "score": ["multiply", 1, "$v.risk"] } }
    ] } }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Vendor": { "id": "vendor-1", "revenue": 80, "risk": 40 } }
```

## Read the result

- `result.totalScore`: the fused score.
- `result.contributions`: each member score.
- `result.agreementLevel`: how closely the members agree.
