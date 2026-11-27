# menu-engineering

Which menu items are stars, plowhorses, puzzles or dogs?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "menu-mix",
  "name": "Classify (rounded-vs-unrounded boundary)",
  "mode": "menu-engineering",
  "strategy": "classify",
  "items": [
    { "id": "a", "name": "Item A", "category": "x", "sellingPrice": 10, "plateCost": 4, "salesCount": 100 },
    { "id": "b", "name": "Item B", "category": "x", "sellingPrice": 11, "plateCost": 4, "salesCount": 100 },
    { "id": "c", "name": "Item C", "category": "x", "sellingPrice": 9.5, "plateCost": 4, "salesCount": 100 }
  ]
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.items`: each item's `classification` and `recommendation`.
- `result.summary`: averages and `classificationCounts`.
