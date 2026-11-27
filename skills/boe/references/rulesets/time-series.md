# time-series

What trend and seasonality does this series hold, and what comes next?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "sensor-decomposition",
  "name": "Sensor decomposition",
  "mode": "time-series",
  "seriesType": "Reading",
  "fields": { "entityId": "sensorId", "value": "value", "timestamp": "ts" },
  "horizon": 2592000000,
  "forecastPoints": 3,
  "strategy": "decomposition",
  "config": { "mode": "additive", "period": 4 }
}
```

## Execute with `execute_ruleset`

Each `Reading` is one point. `ts` is epoch milliseconds.

```json facts
{ "Reading": [
  { "sensorId": "s1", "ts": 1704067200000, "value": 10 }, { "sensorId": "s1", "ts": 1704153600000, "value": 13.5 },
  { "sensorId": "s1", "ts": 1704240000000, "value": 11 }, { "sensorId": "s1", "ts": 1704326400000, "value": 8.5 },
  { "sensorId": "s1", "ts": 1704412800000, "value": 12 }, { "sensorId": "s1", "ts": 1704499200000, "value": 15.5 },
  { "sensorId": "s1", "ts": 1704585600000, "value": 13 }, { "sensorId": "s1", "ts": 1704672000000, "value": 10.5 }
] }
```

## Read the result

- `result.results`: per entity components and forecast.
- `result.strategy`: the method used.
