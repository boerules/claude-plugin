# fuzzy

What output follows from inputs that are partly true?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "queue-staffing",
  "name": "Queue staffing",
  "mode": "fuzzy",
  "variables": [
    { "name": "load", "domain": [0, 100], "terms": [
      { "name": "idle", "shape": "block", "params": [0, 20] },
      { "name": "busy", "shape": "trapezoid", "position": "high", "width": "narrow" }
    ] },
    { "name": "workers", "domain": [0, 20], "terms": [
      { "name": "few", "shape": "block", "params": [0, 4] },
      { "name": "many", "shape": "block", "params": [14, 20] }
    ] }
  ],
  "rules": [
    { "id": "idle-few", "name": "Idle queue needs few workers", "inputs": [{ "name": "q", "type": "Queue" }], "when": ["is", "$q.load", "load.idle"], "then": "workers.few" },
    { "id": "busy-many", "name": "Busy queue needs many workers", "inputs": [{ "name": "q", "type": "Queue" }], "when": ["is", "$q.load", "load.busy"], "then": "workers.many" }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Queue": { "load": 72 } }
```

## Read the result

- `result.outputs`: the defuzzified value of each output.
- `result.memberships`: the degree of each input term.
- `result.fired`: the rules that contributed.
