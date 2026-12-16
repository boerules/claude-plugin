# defeasible

What follows when rules conflict and some defeat others?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "bird-flight",
  "name": "Bird flight",
  "mode": "defeasible",
  "config": { "aggregation": "average", "threshold": 0.5, "conflictResolution": "specificity" },
  "rules": [
    { "id": "penguins-do-not-fly", "name": "Penguins do not fly", "inputs": [{ "name": "a", "type": "Animal" }],
      "when": ["equals", "$a.penguin", true], "conclude": { "not": "flies" }, "strength": "strict" },
    { "id": "birds-fly", "name": "Birds fly", "inputs": [{ "name": "a", "type": "Animal" }],
      "when": ["equals", "$a.bird", true], "conclude": "flies", "credibility": 0.9 }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Animal": { "name": "Pingu", "bird": true, "penguin": true } }
```

## Read the result

- `result.definitely`: conclusions strict rules prove.
- `result.defeasibly`: conclusions that survive defeat.
- `result.conflicts`: each conflict and its winner.
