# backward

Can this goal be proven from the facts, and through which rules?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "discount-eligibility",
  "name": "Customer discount eligibility",
  "mode": "backward",
  "rules": [
    { "id": "premium-discount", "name": "Premium discount", "inputs": [{ "name": "customer", "type": "Customer" }],
      "when": ["and", ["equals", "$customer.tier", "platinum"], ["greaterThan", "$customer.totalSpent", 10000]],
      "prove": "eligible-for-premium-discount" },
    { "id": "basic-discount", "name": "Basic discount", "inputs": [{ "name": "customer", "type": "Customer" }],
      "when": ["equals", "$customer.registered", true],
      "prove": "eligible-for-basic-discount" }
  ]
}
```

## Execute with `@boerules/sdk`

This engine reads `goal` from the execute `options`. The MCP server sends no engine options, so run it with `@boerules/sdk` and pass these `options`.

```json facts
{ "Customer": { "id": "C002", "registered": true, "tier": "gold", "totalSpent": 3000 } }
```

```json options
{ "goal": "eligible-for-basic-discount" }
```

## Read the result

- `result.proven`: `true` when the goal holds.
- `result.proof`: the proof tree.
- `result.fired`: the rules the proof used.
