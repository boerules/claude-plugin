# relay

Who receives this message when it routes through a shared group?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "grp",
  "mode": "relay",
  "relay": "grp",
  "sides": { "a": ["u"], "b": { "members": ["flat"], "groups": { "vip": { "members": ["v1", "v2"] } } } },
  "routes": [{ "from": "a", "to": "b.vip" }]
}
```

## Execute with `execute_ruleset`

The definition carries every input, so `facts` is empty.

This engine reads `resolveInput` from the execute `options`. The MCP server sends no engine options, so run it with `@boerules/sdk` and pass these `options`.

```json facts
{}
```

```json options
{ "resolveInput": { "from": "u", "via": "grp" } }
```

## Read the result

- `result.targets`: the recipient ids.
- `result.group`: the group the route matched.
- `result.strategy`: the delivery strategy.
