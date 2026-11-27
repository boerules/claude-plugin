# authorship

Which known author most likely wrote this text?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "broker-authorship",
  "name": "Broker authorship",
  "mode": "authorship",
  "authors": [
    { "id": "profile-a", "name": "Profile A",
      "features": { "lexical:avgWordLength": 4.8, "punctuation:comma": 0.05, "readability:fleschKincaid": 11.2 } },
    { "id": "profile-b", "name": "Profile B",
      "features": { "lexical:avgWordLength": 4.1, "punctuation:comma": 0.02, "readability:fleschKincaid": 6.5 } }
  ],
  "config": { "strategy": "manhattan", "featureConfig": { "types": ["lexical", "punctuation", "readability"] }, "minSampleLength": 100 }
}
```

## Execute with `execute_ruleset`

```json facts
{ "Document": { "id": "unknown-1", "text": "I believe the proposed changes to the portfolio deserve careful consideration before we proceed. In my opinion, the client prefers conservative investments, and I think we should respect that preference in our recommendations." } }
```

## Read the result

- `result.topAuthor`: the closest profile.
- `result.confidenceLevel`: how far the evidence goes.
- `result.candidates`: every profile with its similarity.
