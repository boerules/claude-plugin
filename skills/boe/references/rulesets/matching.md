# matching

Who pairs with whom when both sides rank each other?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "mentor-matching",
  "name": "Fair Matching with Mentor Capacity",
  "mode": "matching",
  "strategy": "fair-matching",
  "entities": [
    { "id": "m1", "side": "sideA", "preferences": ["x1", "x2"] },
    { "id": "m2", "side": "sideA", "preferences": ["x2", "x1"] },
    { "id": "x1", "side": "sideB", "preferences": ["m2", "m1"], "capacity": 2 },
    { "id": "x2", "side": "sideB", "preferences": ["m1", "m2"], "capacity": 1 }
  ]
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.matches`: each pair with its ranks.
- `result.unmatched`: entities left unpaired.
- `result.isStable`: `true` when no pair would both rather switch.
