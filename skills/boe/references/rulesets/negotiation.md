# negotiation

Is there a deal both parties accept, and which one is best?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "unit-price-negotiation",
  "name": "Unit price negotiation",
  "mode": "negotiation",
  "strategy": "package-optimization",
  "dimensions": [{ "id": "price", "name": "Unit Price", "unit": "usd", "direction": "higher-is-better" }],
  "parties": [
    { "id": "seller", "name": "Seller", "positions": [{ "dimensionId": "price", "ideal": 200, "acceptable": 200, "walkaway": 100 }] },
    { "id": "buyer", "name": "Buyer", "positions": [{ "dimensionId": "price", "ideal": 200, "acceptable": 200, "walkaway": 300 }] }
  ],
  "valueWeights": { "seller": [{ "dimensionId": "price", "weight": 1 }], "buyer": [{ "dimensionId": "price", "weight": 1 }] },
  "config": { "sampleSize": 12, "objectiveWeights": { "closeProb": 0.6, "margin": 0.4 } }
}
```

## Execute with `execute_ruleset`

The definition carries the parties and their positions, so `facts` is empty.

```json facts
{}
```

## Read the result

- `result.outcome`: `agreed` or another outcome.
- `result.zopa`: the zone of possible agreement.
- `result.recommendedPackage`: the best package.
