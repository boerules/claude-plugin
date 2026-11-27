# queue

In what order should waiting items be served right now?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "support-queue",
  "name": "Static Priority Queue",
  "mode": "queue",
  "items": [
    { "id": "a", "label": "Alpha", "priority": "High", "arrivedAt": "2026-07-09T11:00:00.000Z" },
    { "id": "b", "label": "Bravo", "priority": 75, "arrivedAt": "2026-07-09T11:30:00.000Z" },
    { "id": "crit", "label": "Critical One", "priority": "Critical", "arrivedAt": "2026-07-09T11:45:00.000Z" }
  ],
  "config": { "evaluationTime": "2026-07-09T12:00:00.000Z" }
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.dispatchOrder`: items in serving order with each priority adjustment.
- `result.held`: items held back.
- `result.summary`: wait times and counts.
