# ranking

How do these entities rank against each other?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "vendor-ranking",
  "name": "Vendor Ranking with Tie",
  "mode": "ranking",
  "strategy": "score",
  "entityType": "Vendor",
  "scoringRuleset": {
    "id": "vendor-score",
    "name": "Vendor Rating Score",
    "mode": "scoring",
    "rules": [
      {
        "id": "rating-points",
        "name": "Rating points",
        "inputs": [{ "name": "v", "type": "Vendor" }],
        "then": { "score": ["multiply", "$v.rating", 1] }
      }
    ]
  }
}
```

## Execute with `execute_ruleset`

```json facts
{ "Vendor": [{ "id": "v1", "rating": 7 }, { "id": "v2", "rating": 9 }, { "id": "v3", "rating": 7 }] }
```

## Read the result

- `result.rankings`: each entity with `rank`, `score` and `percentile`.
