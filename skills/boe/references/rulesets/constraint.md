# constraint

Which assignment of values satisfies every constraint?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "shift-colors",
  "name": "optimize",
  "mode": "constraint",
  "variables": [
    { "name": "S1", "domain": [{ "c": "r" }, { "c": "g" }, { "c": "b" }] },
    { "name": "S2", "domain": [{ "c": "r" }, { "c": "g" }, { "c": "b" }] }
  ],
  "constraints": [{ "id": "s1s2", "name": "Neighbors differ in color", "variables": ["S1", "S2"], "rule": ["notEqual", "$S1.c", "$S2.c"] }],
  "preferences": [
    { "id": "p1", "name": "S1 prefers red", "variables": ["S1"], "rule": ["equals", "$S1.c", "r"], "weight": 10 },
    { "id": "p2", "name": "S2 prefers green", "variables": ["S2"], "rule": ["equals", "$S2.c", "g"], "weight": 5 }
  ],
  "config": { "strategy": "backtrack", "variableOrdering": "mrv", "optimize": "maximize" }
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.solved`: `true` when an assignment exists.
- `result.assignment`: the value of each variable.
- `result.score`: the objective the search maximized.
