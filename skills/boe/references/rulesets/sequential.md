# sequential

Which rule in an ordered list fires first?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "order-review",
  "name": "Built in actions only",
  "mode": "sequential",
  "rules": [
    {
      "id": "flag-large-order",
      "name": "Flag large order",
      "salience": 10,
      "inputs": [{ "name": "o", "type": "order", "where": ["greaterThan", "$o.total", 500] }],
      "then": [{ "set": { "$o.status": "review" } }, { "halt": true }]
    },
    {
      "id": "drop-empty-order",
      "name": "Drop empty order",
      "inputs": [{ "name": "o", "type": "order" }],
      "when": ["equals", "$o.total", 0],
      "then": { "retract": "$o" }
    }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "order": { "id": "O-10", "total": 900 } }
```

## Read the result

- `result.fired`: the id of the rule that fired.
