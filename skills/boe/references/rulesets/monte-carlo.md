# monte-carlo

What range of outcomes do uncertain inputs produce?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "coin-flip-simulation",
  "name": "Authored Iterations Quick",
  "mode": "monte-carlo",
  "iterations": "quick",
  "variables": [{ "name": "coin", "estimate": "choice", "options": [0, 1] }],
  "outputs": [{ "name": "heads", "formula": ["multiply", "$coin", 1] }],
  "config": { "seed": 1234, "percentiles": [50], "includeSensitivity": false }
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.outputs`: per output `mean`, `median` and `percentiles`.
- `result.iterations`: the sample count.
