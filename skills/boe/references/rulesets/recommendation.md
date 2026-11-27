# recommendation

Which items should this user see next?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "catalog-collaborative",
  "name": "Catalog collaborative",
  "mode": "recommendation",
  "strategy": "collaborative",
  "config": { "neighborCount": 10, "minInteractions": 3, "similarityMetric": "cosine" }
}
```

## Execute with `execute_ruleset`

`UserProfile` names the user to recommend for. `Interaction` and `Item` carry the history and the catalog.

```json facts
{
  "UserProfile": { "id": "u1", "attributes": {} },
  "Interaction": [
    { "userId": "u1", "itemId": "i1", "action": "purchase" }, { "userId": "u1", "itemId": "i2", "action": "like" },
    { "userId": "u1", "itemId": "i3", "action": "view" }, { "userId": "u2", "itemId": "i1", "action": "purchase" },
    { "userId": "u2", "itemId": "i2", "action": "purchase" }, { "userId": "u2", "itemId": "i4", "action": "like" }
  ],
  "Item": [{ "id": "i1", "attributes": {} }, { "id": "i2", "attributes": {} }, { "id": "i3", "attributes": {} }, { "id": "i4", "attributes": {} }]
}
```

## Read the result

- `result.recommendations`: ranked items with explanations.
- `result.confidence`: how much signal backed the list.
- `result.fallbackApplied`: `true` when BOE used the fallback strategy.
