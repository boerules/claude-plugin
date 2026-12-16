# audit

How compliant is this subject against a list of requirements?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "account-controls",
  "name": "Account controls",
  "mode": "audit",
  "requirements": [
    { "id": "region-allowed", "name": "Region is allowed", "inputs": [{ "name": "acct", "type": "Account" }],
      "when": ["in", "$acct.region", ["us-east", "eu-west"]] },
    { "id": "sso", "name": "SSO is on", "severity": "critical", "category": "identity", "inputs": [{ "name": "acct", "type": "Account" }],
      "when": ["equals", "$acct.sso", true], "notApplicableWhen": ["equals", "$acct.tier", "free"],
      "remediation": "Enable SSO" }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Account": { "region": "eu-west", "sso": false, "tier": "team" } }
```

## Read the result

- `result.summary`: `complianceScore` and the pass and fail counts.
- `result.findings`: one finding per requirement.
- `result.criticalFindings`: the critical requirements that failed.
