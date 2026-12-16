# policy

Is this subject permitted to take this action on this resource?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "deny-overrides-policy",
  "name": "Deny Overrides Access Policy",
  "mode": "policy",
  "config": { "strategy": "deny-overrides", "defaultEffect": "deny" },
  "policies": [
    { "id": "p-permit-read", "name": "Permit read", "priority": 50, "effect": "permit", "target": ["equals", "$action.value", "read"] },
    { "id": "p-deny-lowclear", "name": "Deny low clearance", "priority": 40, "effect": "deny", "target": ["lessThan", "$subject.clearance", 3] }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{
  "AccessRequest": {
    "action": "read",
    "environment": { "hour": 14, "network": "corporate" },
    "resource": { "classification": "internal", "owner": "finance", "type": "report" },
    "subject": { "clearance": 2, "department": "finance", "role": "analyst" }
  }
}
```

## Read the result

- `result.decision`: `permit` or `deny`.
- `result.determinedBy`: the deciding policy id.
- `result.reason`: one sentence on why.
