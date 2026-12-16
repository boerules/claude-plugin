# risk

How risky is each entity, rolled up through a taxonomy?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "brand-risk",
  "name": "Trend forecast",
  "mode": "risk",
  "levels": ["negligible", "low", "moderate", "elevated", "high", "severe", "critical"],
  "taxonomy": [{ "id": "root", "name": "Root", "risk": "moderate" }],
  "rules": [
    {
      "id": "assess",
      "name": "Assess brand risk",
      "inputs": [{ "name": "brand", "type": "Brand" }],
      "credibility": "authoritative",
      "then": { "risk": "$brand.assessedRisk", "confidence": 0.9 }
    }
  ],
  "config": { "aggregation": "credibility-weighted", "trendStrategy": "linear", "trendWindow": 12 }
}
```

## Execute with `execute_ruleset`

```json facts
{ "Brand": { "assessedRisk": "moderate", "id": "b1", "name": "Acme" } }
```

## Read the result

- `result.entities`: per entity risk and assessments.
- `result.taxonomySummary`: the risk at each taxonomy node.
