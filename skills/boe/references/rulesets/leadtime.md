# leadtime

How long does work take end to end, and where does it wait?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "claims-lead-time",
  "name": "Linear Chain",
  "mode": "leadtime",
  "arrival": { "rate": 1 },
  "stages": [
    { "id": "intake", "label": "Intake", "cycleTime": 0.5, "capacity": 1 },
    { "id": "review", "label": "Review", "cycleTime": 0.6, "capacity": 1, "dependsOn": ["intake"] },
    { "id": "ship", "label": "Ship", "cycleTime": 0.4, "capacity": 1, "dependsOn": ["review"] }
  ]
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.leadTime`: service plus wait, end to end.
- `result.bottleneck`: the stage with the longest wait.
- `result.criticalPath`: the stage ids on the longest path.
