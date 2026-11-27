# takt

Can this line meet demand, and which stage caps it?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "assembly-line-takt",
  "name": "Balanced Assembly Line",
  "mode": "takt",
  "stages": [
    { "id": "cut", "label": "Cutting", "cycleTime": 3, "capacity": 1 },
    { "id": "assemble", "label": "Assembly", "cycleTime": 2, "capacity": 1 },
    { "id": "pack", "label": "Packing", "cycleTime": 1, "capacity": 1 }
  ],
  "demand": { "quantity": 100, "window": 480, "unit": "minutes" }
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.takt`: the pace demand sets.
- `result.canMeetDemand`: `true` or `false`.
- `result.bottleneck`: the stage that limits throughput.
