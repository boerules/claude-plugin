# bayesian

Given this evidence, which hypothesis is most probable?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "risk-assessment",
  "name": "Merchant Risk Assessment",
  "mode": "bayesian",
  "inputs": [{ "name": "m", "type": "Merchant" }],
  "hypotheses": [
    { "name": "highRisk", "prior": ["if", ["equals", "$m.category", "high-risk"], 0.3, 0.05] },
    { "name": "lowRisk", "prior": ["if", ["equals", "$m.category", "high-risk"], 0.7, 0.95] }
  ],
  "rules": [
    {
      "id": "chargeback",
      "name": "Recent chargeback filed",
      "inputs": [{ "name": "c", "type": "Chargeback" }],
      "likelihood": { "highRisk": { "favors": 6 }, "lowRisk": { "against": 3 } }
    }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Chargeback": { "id": "cb1" }, "Merchant": { "category": "high-risk" } }
```

## Read the result

- `result.winner`: the most probable hypothesis.
- `result.posteriors`: the probability of each hypothesis.
- `result.evidence`: the rules that moved the probabilities.
