# q-evaluate

How does a score vary when its inputs are uncertain?

`q-evaluate` is the quantum execution mode. It runs a scoring ruleset once per sample over the uncertain inputs you declare.

## Register with `register_ruleset`

`innerRuleset` is a scoring ruleset. BOE runs it once per sample.

```json rulesetDefinition
{
  "id": "uncertain-income-score",
  "name": "Uncertain income score",
  "mode": "q-evaluate",
  "innerRuleset": { "id": "income-score", "name": "Income score", "mode": "scoring", "config": { "strategies": ["raw"] }, "rules": [
    { "id": "pass-income", "name": "Pass on income", "inputs": [{ "name": "p", "type": "Probe" }], "when": ["exists", "$p.x"], "then": { "score": ["multiply", "$p.x", 1] } }
  ] },
  "uncertainInputs": [{ "type": "Probe", "field": "x", "distribution": { "type": "normal", "mean": 100, "stdDev": 15 } }],
  "extractedOutputs": [{ "name": "x", "innerResultPath": "totalScore" }],
  "config": { "iterations": 200, "sampling": "seeded", "seed": 7 }
}
```

## Execute with `execute_ruleset`

BOE samples `x`, so the `Probe` fact carries no fields.

```json facts
{ "Probe": {} }
```

## Read the result

- `result.distributions`: the histogram and percentiles of each output.
- `result.sensitivity`: which input moves the output most.
- `result.confidence`: how settled the sampling is.
