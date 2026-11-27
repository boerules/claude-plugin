# anomaly

Which values sit outside their expected range, and how far?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "sensor-temperature-anomaly",
  "mode": "anomaly",
  "strategy": "z-score",
  "entityType": "reading",
  "fields": { "entityId": "sensorId", "value": "temp" },
  "severityThresholds": { "mild": 0.1, "extreme": 0.95 }
}
```

## Execute with `execute_ruleset`

```json facts
{ "reading": [
  { "sensorId": "s1", "temp": 98 }, { "sensorId": "s2", "temp": 101 }, { "sensorId": "s3", "temp": 99 }, { "sensorId": "s4", "temp": 100 },
  { "sensorId": "s5", "temp": 102 }, { "sensorId": "s6", "temp": 97 }, { "sensorId": "s7", "temp": 103 }, { "sensorId": "s8", "temp": 100 },
  { "sensorId": "s9", "temp": 250 }, { "sensorId": "s10", "temp": 40 }
] }
```

## Read the result

- `result.entities`: per entity `anomalyScore`, `severity` and `expectedRange`.
- `result.summary`: `anomalyCount` and `anomalyRate`.
