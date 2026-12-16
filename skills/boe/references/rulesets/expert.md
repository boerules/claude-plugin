# expert

What does the rule base conclude, with an explanation?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "cosigned-underwriting",
  "name": "Co-signed underwriting",
  "mode": "expert",
  "config": { "goals": ["underwriting"] },
  "rules": [
    { "id": "strong-cosigner", "name": "Strong co-signer", "description": "A co-signer with 800 or more", "inputs": [{ "name": "co", "type": "CoSigner", "where": ["greaterThanOrEquals", "$co.creditScore", 800] }],
      "then": { "assert": { "strongCoSigner": true }, "confidence": "high" },
      "explain": { "onFire": "${co.name} is a strong co-signer" } },
    { "id": "underwrite", "name": "Underwrite strong co-signer", "description": "Approve on a strong co-signer", "priority": 10, "inputs": [{ "name": "app", "type": "Applicant" }],
      "when": ["equals", "$strongCoSigner", true],
      "then": { "assert": { "underwriting": "APPROVED" }, "confidence": 0.95 },
      "explain": { "onFire": "Approved with a strong co-signer" } }
  ]
}
```

## Execute with `execute_ruleset`

```json facts
{ "Applicant": { "name": "Sarah Johnson", "creditScore": 720 }, "CoSigner": [{ "name": "Omar Reed", "creditScore": 810 }] }
```

## Read the result

- `result.conclusions`: every concluded value, such as `underwriting`.
- `result.explanation`: the reasoning as text.
- `result.inferenceChain`: the steps in order.
