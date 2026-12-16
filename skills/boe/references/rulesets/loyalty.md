# loyalty

How many points does this purchase earn?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "points-earning",
  "mode": "loyalty",
  "strategy": "earning",
  "earningRules": [
    {
      "id": "books",
      "name": "Books",
      "category": "books",
      "baseRate": 4,
      "conditions": [["greaterThan", "$purchase.amount", 10]]
    },
    { "id": "base", "name": "Base earn rate", "baseRate": 1 }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{
  "purchase": [{ "amount": 40, "category": "books", "memberId": "M010" }, { "amount": 15, "category": "music", "memberId": "M010" }]
}
```

## Read the result

- `result.pointsEarned`: base points.
- `result.newBalance`: the balance after the purchase.
- `result.ledger`: per member balances.
