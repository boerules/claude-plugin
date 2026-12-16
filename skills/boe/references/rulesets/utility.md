# utility

Which alternative scores best across weighted criteria?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "offer-comparison",
  "name": "Offer comparison",
  "mode": "utility",
  "config": { "normalization": "min-max", "aggregation": "weighted-sum" },
  "criteria": [{ "id": "compensation", "name": "Compensation", "weight": 0.6, "direction": "maximize" },
    { "id": "commute", "name": "Commute", "weight": 0.4, "direction": "minimize" }],
  "rules": [
    { "id": "calc-comp", "name": "Compensation", "criterion": "compensation", "inputs": [{ "name": "offer", "type": "Offer" }],
      "compute": ["multiply", 1, "$offer.salary"] },
    { "id": "calc-commute", "name": "Commute", "criterion": "commute", "inputs": [{ "name": "offer", "type": "Offer" }],
      "compute": ["multiply", 1, "$offer.commute"] }
  ]
}
```

## Execute with `@boerules/sdk`

This engine reads `alternativeType` from the execute `options`. The MCP server sends no engine options, so run it with `@boerules/sdk` and pass these `options`.

```json facts
{ "Offer": [{ "name": "TechCorp", "salary": 150000, "commute": 30 }, { "name": "BigCo", "salary": 145000, "commute": 45 }] }
```

```json options
{ "alternativeType": "Offer" }
```

## Read the result

- `result.winner`: the best alternative.
- `result.ranking`: every alternative in order.
