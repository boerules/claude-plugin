# state-machine

What state does this entity reach after these events?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "order-lifecycle",
  "name": "Order lifecycle",
  "mode": "state-machine",
  "initial": "pending",
  "context": {},
  "states": {
    "pending": { "transitions": [{ "event": "CONFIRM", "target": "confirmed" }] },
    "confirmed": { "transitions": [{ "event": "SHIP", "target": "shipped" }] },
    "shipped": { "transitions": [] }
  },
  "config": { "strict": true }
}
```

## Execute with `execute_ruleset`

`currentState` is the snapshot to start from. `events` run in order.

```json facts
{ "currentState": { "state": "pending", "context": {} }, "events": [{ "event": "CONFIRM" }, { "event": "SHIP" }] }
```

## Read the result

- `result.snapshot`: the new `state`, `context` and `history`.
- `result.results`: one result per event.
