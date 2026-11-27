# sentiment

Is this text positive, negative or neutral?

## Register with `register_ruleset`

```json rulesetDefinition
{
  "id": "review-sentiment",
  "name": "Review sentiment",
  "mode": "sentiment",
  "strategy": "token-level",
  "lexiconConfig": {
    "lexicon": { "good": 2, "great": 3, "fantastic": 4, "love": 3, "bad": -2, "terrible": -3, "slow": -1, "poor": -2 },
    "boosters": { "very": 1.5, "really": 1.5, "absolutely": 1.8 },
    "negation": ["not", "never", "no"],
    "idioms": { "not bad": 1.5, "top notch": 3 }
  }
}
```

## Execute with `execute_ruleset`

```json facts
{ "Review": { "text": "The product is absolutely fantastic!" } }
```

## Read the result

- `result.label`: `positive`, `negative` or `neutral`.
- `result.compound`: the overall score from -1 to 1.
- `result.tokens`: the score of each word.
