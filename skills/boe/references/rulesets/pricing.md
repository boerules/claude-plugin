# pricing

What does this order cost under this pricing model?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "team-seat-pricing",
  "mode": "pricing",
  "scenarios": { "definitions": { "std": { "name": "Standard", "isDefault": true } } },
  "rules": [
    { "id": "seat-pricing", "name": "Seat pricing", "pricing": { "mode": "package", "components": [
      { "sku": "seats", "name": "Team Seats", "attributes": {}, "unit": "seats",
        "scenarioValues": { "std": { "seats": 25 } }, "quantity": "$seats",
        "pricing": { "mode": "flat", "pricePerUnit": 12 } }
    ] } }
  ]
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty. Send `ruleId` as `pricingRuleId` and `scenario` as `pricingScenarioName`.

```json facts
{}
```

```json options
{ "ruleId": "seat-pricing", "scenario": "std" }
```

## Read the result

- `result.summary`: `total`, `componentsTotal` and `adjustmentsTotal`.
- `result.components`: each line with its tier breakdown.
- `result.adjustments`: discounts and surcharges applied.
