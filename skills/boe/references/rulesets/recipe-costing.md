# recipe-costing

What does a plate cost to make, and what margin does it earn?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "rice-bowl-cost",
  "mode": "recipe-costing",
  "strategy": "plate-cost",
  "ingredients": [{ "id": "rice", "name": "Rice", "purchaseUnit": "oz", "purchaseQuantity": 320, "purchaseCost": 18, "unit": "oz" }],
  "recipes": [
    {
      "id": "rice-bowl",
      "name": "Rice Bowl",
      "sellingPrice": 6,
      "components": [{ "ingredientId": "rice", "quantity": 12, "unit": "oz" }]
    }
  ]
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.recipes`: per recipe plate cost, `foodCostPct` and `contributionMargin`.
