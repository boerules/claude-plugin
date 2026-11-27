# Pick the engine

Each of the 39 engines answers one kind of question. The `q-evaluate` execution mode answers one more. Match the request to a question below, then open `rulesets/<mode>.md` for a definition that registers.

## Score and rank

- `scoring`: What weighted score does this applicant earn?
- `ranking`: How do these entities rank against each other?
- `risk`: How risky is each entity, rolled up through a taxonomy?
- `anomaly`: Which values sit outside their expected range, and how far?
- `decay`: How fresh is each record as its data ages?
- `ensemble`: What one score do several member models agree on?
- `sentiment`: Is this text positive, negative or neutral?
- `recommendation`: Which items should this user see next?
- `utility`: Which alternative scores best across weighted criteria?
- `menu-engineering`: Which menu items are stars, plowhorses, puzzles or dogs?

## Qualify and gate

- `eligibility`: Does this applicant meet every criterion?
- `classify`: Which class does this item belong to?
- `policy`: Is this subject permitted to take this action on this resource?
- `constraint`: Which assignment of values satisfies every constraint?

## Reason and explain

- `forward`: Which rules fire from these facts, and what do they derive?
- `backward`: Can this goal be proven from the facts, and through which rules?
- `expert`: What does the rule base conclude, with an explanation?
- `defeasible`: What follows when rules conflict and some defeat others?
- `bayesian`: Given this evidence, which hypothesis is most probable?
- `fuzzy`: What output follows from inputs that are partly true?
- `sequential`: Which rule in an ordered list fires first?

## Price and allocate

- `pricing`: What does this order cost under this pricing model?
- `allocation`: How much of a fixed pool does each recipient get?
- `recipe-costing`: What does a plate cost to make, and what margin does it earn?

## Forecast and simulate

- `prediction`: Where is this score heading, and when does it cross a threshold?
- `time-series`: What trend and seasonality does this series hold, and what comes next?
- `monte-carlo`: What range of outcomes do uncertain inputs produce?
- `q-evaluate`: The quantum execution mode. How does a score vary when its inputs are uncertain?

## Match and negotiate

- `matching`: Who pairs with whom when both sides rank each other?
- `negotiation`: Is there a deal both parties accept, and which one is best?

## Track state and flow

- `state-machine`: What state does this entity reach after these events?
- `loyalty`: How many points does this purchase earn?
- `relay`: Who receives this message when it routes through a shared group?
- `queue`: In what order should waiting items be served right now?
- `flow`: Do throughput, work in process and lead time agree by Little's Law?
- `takt`: Can this line meet demand, and which stage caps it?
- `leadtime`: How long does work take end to end, and where does it wait?
- `pipeline`: What happens when one ruleset feeds the next, with a gate between?

## Audit and verify

- `audit`: How compliant is this subject against a list of requirements?
- `authorship`: Which known author most likely wrote this text?

## Execute path

`backward`, `relay` and `utility` read an engine option at execute: `goal`, `resolveInput` and `alternativeType`. The MCP server sends no engine options, so run those three with `@boerules/sdk`. Every other mode runs through `execute_ruleset`.
