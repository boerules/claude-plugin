# classify

Which class does this item belong to?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "ticket-triage",
  "mode": "classify",
  "inputs": [{ "name": "t", "type": "Ticket" }],
  "classes": [{ "id": "bug", "threshold": 0.9 }, { "id": "feature", "threshold": "strict" }, { "id": "question" }],
  "signals": [
    { "id": "stack-trace", "name": "Stack trace present", "classIds": "bug", "strength": "100%", "when": ["equals", "$t.hasTrace", true] },
    { "id": "request-words", "name": "Asks for a feature", "classIds": "feature", "strength": "35%", "when": ["equals", "$t.asksFor", true] }
  ],
  "config": { "strategy": "single-label", "defaultClass": "question" }
}
```

## Execute with `execute_ruleset`

```json facts
{ "Ticket": { "asksFor": true, "hasTrace": false } }
```

## Read the result

- `result.primaryClass`: the winning class with its `confidence`.
- `result.assigned`: every class assigned.
- `result.summary`: `topClass` and the class counts.
