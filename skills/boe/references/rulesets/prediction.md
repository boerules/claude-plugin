# prediction

Where is this score heading, and when does it cross a threshold?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "account-score-forecast",
  "mode": "prediction",
  "strategy": "linear-regression",
  "snapshotType": "ScoreSnapshot",
  "fields": { "entityId": "entityId", "score": "score", "timestamp": "timestamp" },
  "horizon": "1-month"
}
```

## Execute with `execute_ruleset`

```json facts
{
  "ScoreSnapshot": [
    { "entityId": "acme", "score": 500, "timestamp": 1769904000000 },
    { "entityId": "acme", "score": 520, "timestamp": 1772496000000 },
    { "entityId": "acme", "score": 560, "timestamp": 1775088000000 },
    { "entityId": "acme", "score": 600, "timestamp": 1777680000000 },
    { "entityId": "acme", "score": 650, "timestamp": 1780272000000 }
  ]
}
```

## Read the result

- `result.predictions`: per entity `forecast`, `confidence` and trend.
- `result.strategy`: the forecasting method.
