# pipeline

What happens when one ruleset feeds the next, with a gate between?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "gated-pipeline",
  "name": "Branch Gate",
  "mode": "pipeline",
  "nodes": [
    { "id": "A", "name": "Score", "outputs": { "score": ["multiply", "$src.x", 10] } },
    { "id": "B", "name": "Gated", "outputs": { "passed": true } }
  ],
  "edges": [{ "from": "A", "to": "B", "as": "AOut", "when": ["greaterThan", "$result.score", 50] }],
  "config": {}
}
```

## Execute with `execute_ruleset`

```json facts
{ "src": { "x": 10 } }
```

## Read the result

- `result.outputs`: the output of each node.
- `result.executionOrder`: the node ids in run order.
- `result.nodesFailed`: the count of failed nodes.
