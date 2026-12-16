# scoring

What weighted score does this applicant earn?

## Register with `register_ruleset`

Each rule binds the `Applicant` fact as `app` and reads it through `$app`.

```json rulesetDefinition
{
  "id": "credit-score",
  "name": "Credit score",
  "mode": "scoring",
  "config": { "strategies": ["weighted-percent"] },
  "rules": [
    { "id": "no-missed-payments", "name": "No missed payments", "inputs": [{ "name": "app", "type": "Applicant", "where": ["equals", "$app.missedPayments", 0] }],
      "then": { "score": 100, "weight": 0.35 } },
    { "id": "low-debt-ratio", "name": "Low debt ratio", "inputs": [{ "name": "app", "type": "Applicant", "where": ["lessThan", "$app.debtRatio", 0.3] }],
      "then": { "score": 100, "weight": 0.3 } },
    { "id": "account-age", "name": "Account age", "inputs": [{ "name": "app", "type": "Applicant" }],
      "then": { "score": ["min", ["multiply", "$app.accountAge", 10], 100], "weight": 0.2 } },
    { "id": "employment", "name": "Years employed", "inputs": [{ "name": "app", "type": "Applicant" }],
      "then": { "score": ["min", ["multiply", "$app.yearsEmployed", 20], 100], "weight": 0.15 } }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Applicant": { "id": "applicant-001", "missedPayments": 0, "debtRatio": 0.25, "accountAge": 8, "yearsEmployed": 3 } }
```

## Read the result

- `result.totalScore`: the score from 0 to 100.
- `result.contributions`: points per rule.
- `result.fired`: the rules that added points.
