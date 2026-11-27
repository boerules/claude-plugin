# eligibility

Does this applicant meet every criterion?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "loan-prequalification",
  "name": "Loan prequalification",
  "mode": "eligibility",
  "config": { "strategy": "all-must-pass" },
  "criteria": [
    { "id": "credit", "name": "Credit check", "inputs": [{ "name": "app", "type": "Applicant" }],
      "when": ["greaterThanOrEquals", "$app.creditScore", 700] },
    { "id": "income", "name": "Income floor", "inputs": [{ "name": "app", "type": "Applicant" }],
      "when": ["greaterThanOrEquals", "$app.income", 50000] },
    { "id": "residency", "name": "Lives in California", "inputs": [{ "name": "app", "type": "Applicant" }],
      "when": ["equals", "$app.state", "CA"] }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Applicant": { "id": "a1", "creditScore": 760, "income": 95000, "state": "CA" } }
```

## Read the result

- `result.eligible`: `true` or `false`.
- `result.criteria`: the status of each criterion.
- `result.disqualifiers`: the criteria that failed.
