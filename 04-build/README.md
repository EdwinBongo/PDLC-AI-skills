# Build

_Specify, build, test, and document — turning a design into shipped, supportable software._

**17 skills.**

## Stories & acceptance criteria

- **[story-writer](story-writer.md)** — A skill for writing production-ready epics and user stories from any input — existing docs, discovery outputs, or a plain description — and exporting them as a structured .md and a Jira-importable .csv with parent-child hierarchy preserved.
- **[a11y-ac-writer](a11y-ac-writer.md)** — A prompt for generating complete, testable accessibility acceptance criteria in Gherkin format — covering keyboard navigation, screen reader compatibility, focus management, colour contrast, touch targets, and error states.

## Specs & technical design

- **[nfr-definer](nfr-definer.md)** — A skill for producing a structured non-functional requirements document covering all NFR categories — performance, scalability, availability, reliability, security, accessibility, maintainability, and observability.
- **[system-context-mapper](system-context-mapper.md)** — A skill for producing a C4-style system context and container diagram for a solution at the start of technical architecture work.
- **[integration-spec-writer](integration-spec-writer.md)** — A prompt for turning external API documentation, vendor guides, and other integration source material into a complete, implementation-ready integration specification — then optionally generating or editing the integration code directly.
- **[dependency-mapper](dependency-mapper.md)** — A prompt for mapping every system, team, and service the initiative depends on before build begins — with a named owner, a confirmation status, and a risk rating for each.
- **[edge-case-mapper](edge-case-mapper.md)** — A prompt for systematically surfacing every edge case and error state before a story enters a sprint.

## Testing

- **[test-plan-writer](test-plan-writer.md)** — A skill for producing a functional QA test plan and the test cases under it — derived directly from stories and acceptance criteria, covering the happy path, edge cases, error states, and regression.
- **[usability-test-synthesiser](usability-test-synthesiser.md)** — A skill for synthesising usability testing findings on in-development designs into structured, screen-level findings with severity ratings, design refinement recommendations, and iteration tracking across test rounds.
- **[validation-synthesiser](validation-synthesiser.md)** — A skill for synthesising findings from completed customer validation sessions into structured, actionable outputs.
- **[uat-planner](uat-planner.md)** — A prompt for designing a UAT that tests what the product is supposed to do — against real acceptance criteria, with the right participants, producing a sign-off record that means something.

## Release & deploy

- **[deploy-readiness-checker](deploy-readiness-checker.md)** — A skill for confirming a release is technically safe to deploy — and for writing the rollback plan before you need it.

## Delivery docs

- **[api-doc-writer](api-doc-writer.md)** — A prompt for producing complete, consistent, consumer-ready API documentation from code, specs, or both.
- **[code-doc-writer](code-doc-writer.md)** — A prompt for writing high-quality internal code documentation — inline comments, function and class docstrings, module overviews, and README files — directly from code.
- **[system-doc-writer](system-doc-writer.md)** — A prompt for producing system and architecture documentation that engineers, architects, and technical leads can actually use — not a diagram dump or a wiki graveyard.
- **[runbook-writer](runbook-writer.md)** — A prompt for writing operational runbooks that engineers and support teams can actually follow under pressure — not a reference document, a procedure.
- **[bug-triage-documenter](bug-triage-documenter.md)** — A prompt for turning a list of bugs into a structured triage: categorised by type and severity, prioritised against launch readiness, assigned to owners, and summarised for stakeholders.
