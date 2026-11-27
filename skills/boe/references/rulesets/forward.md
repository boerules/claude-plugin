# forward

Which rules fire from these facts, and what do they derive?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "item-metadata",
  "name": "Item metadata",
  "mode": "forward",
  "rules": [
    { "id": "add-metadata", "name": "Add nested metadata", "inputs": [{ "name": "item", "type": "Item" }],
      "when": ["equals", "$item.needsMetadata", true],
      "then": [
        { "set": { "$item.metadata.source": "auto-generated" } },
        { "set": { "$item.needsMetadata": false } }
      ] }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Item": { "id": "I1", "name": "Test Item", "needsMetadata": true } }
```

## Read the result

- `result.fired`: the rule ids in firing order.
- `result.halted`: `true` when a rule halted the run.
