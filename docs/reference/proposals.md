# Proposals: PRD, RFC, Design Doc, Spec, ADR

Write a proposal when a decision is easier to change on paper than in code. It gives reviewers something concrete to disagree with, and it leaves the reasons where the next reader, human or agent, will find them.

## Which Document to Write

Start from the question you need answered. Use the lightest document that answers it.

| Question                                        | Document                                 | Written for                     |
| ----------------------------------------------- | ---------------------------------------- | ------------------------------- |
| Should we build this, and what will people get? | [PRD](../templates/prd.md)               | Anyone who knows the users      |
| How should it work?                             | [RFC](../templates/rfc.md)               | Engineers who will live with it |
| How do we make a risky change safely?           | [Design doc](../templates/design-doc.md) | Named deciders                  |
| Is this small idea worth doing?                 | [One-pager](../templates/one-pager.md)   | One or two reviewers            |
| What exactly must be true when it is finished?  | [Spec](../templates/spec.md)             | Implementers and tests          |
| What did we choose, and what did we give up?    | [ADR](../templates/adr.md)               | Future maintainers              |

These rules settle most cases:

- **Easy to undo?** Skip the document. Explain the change in the pull request.
- **Users will notice?** Write a PRD, then an RFC if the design has real choices.
- **Hard to undo, or touches security, stored data or another team's contract?** Write a design doc and get explicit approval.
- **Several people or agents will build it?** Add a spec, so they all work from the same definition of done.
- **An architectural question is settled?** Record it as an ADR in [`docs/adr/`](../adr/).

## Writing Each One

**PRD.** Draft the announcement before anything else. It shows whether the idea makes sense to the people it is for. Say how much time the problem deserves, then shape the scope to fit. Sketch the RFC before you ask for approval, because a design problem can change what you should promise.

**RFC.** Explain the change twice: once as a guide for someone using it, once as a reference for someone building it. If the guide is hard to write, the design is probably hard to use. Argue against your own proposal in the drawbacks section. Leave out anything that wouldn't change a reviewer's decision or your estimate.

**Design doc.** Use it when a mistake would be expensive. Spend the space on trade-offs, rollout, rollback, security and how you will know it is healthy. Don't document code a reader could understand by opening it.

**One-pager.** State the problem, the idea and the best alternative. If it spills onto a second page, switch to an RFC.

**Spec.** Number every requirement and pair it with an acceptance test. Keep the reasons in the RFC.

**ADR.** Record one decision, its context and its consequences. Don't edit it after it is accepted. Write a new one that replaces it.

## Writing Requirements

Use the uppercase keywords from [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174): MUST for what is essential, SHOULD when there can be a good reason to differ, MAY for what is optional.

Read each requirement on its own and ask:

- **Could someone prove it false?** Name the observation. Replace words like "fast" or "easy" with a number or an example.
- **Does it make one promise?** If half could pass while the other half fails, split it.
- **Would two readers build the same thing?** Define any term they might read differently.
- **Does it leave the builder a choice?** State the outcome. Name a mechanism only when a contract, protocol or law requires it.
- **What breaks without it?** If nothing does, delete it.
- **Does it fit with the others?** Look for conflicts and repeats.
- **Can you point to it?** Give it a permanent ID (`REQ-001`) that code reviews and tests can cite.

Before: "The retry helper should be fast and robust."
After: "REQ-004: The retry helper MUST compute the next delay in under 1 µs at p99 on the reference benchmark."

## Lifecycle

| Status          | Meaning                                                                       |
| --------------- | ----------------------------------------------------------------------------- |
| **Draft**       | The author is still writing. Comments welcome, no decision expected.          |
| **In review**   | Complete and open for comments, with named approvers and a decision deadline. |
| **Accepted**    | Approvers signed off. Implementation can start.                               |
| **Rejected**    | Approvers declined. The document stays as a record of why.                    |
| **Implemented** | The work shipped. Links to the PRs and ADRs are filled in.                    |
| **Superseded**  | A newer document replaces it. Link the replacement.                           |

Statuses describe the document's workflow, not a ruling on its quality.

## Review

- **Asynchronous by default.** Reviewers comment in writing on the document. Meetings resolve only what writing could not.
- **Named approvers and a decision deadline.** "In review" without both is a draft.
- **Self-review first.** The author checks the requirements against the questions above and the document against [`../principles.md`](../principles.md) before requesting review.
- **Comments carry evidence.** Data, a prototype, a benchmark, or a failing test beats opinion.
- **Decide, then commit.** Once accepted, the team commits. Reopen a decision only with new evidence, through a new document that supersedes the old one.
- **Record the outcome.** Update the status, and write an ADR for any architectural decision.

## From Proposal to Code

An accepted proposal compiles into stacked pull requests, and every link in that chain is traceable.

1. **Stack per work package.** The RFC's delivery plan is the skeleton. Each work package becomes one stack of PRs, in the RFC's dependency order. Do not invent a different cut.
2. **One PR per one-day task.** A PR is a task only if it passes five gates, all within one working day:
   - **Intended:** one sentence says why it exists and which requirement it serves.
   - **Prepared:** every input exists today (dependency merged, access granted, decision made). If not, preparing is the task.
   - **Begun:** the first action is obvious within minutes.
   - **Completed:** one artifact changes state, named by one concrete verb in the title (`Add`, `Remove`, `Migrate`). Titles that need "investigate", "improve", or "clean up" are not tasks.
   - **Validated:** a check (test, review, measurement) runs in the same context.
3. **Trace both ways.** Each PR lists the requirement IDs it implements. Keep a requirement-to-PR table in the plan. Every requirement gets at least one PR. A PR with no requirement is scope creep: cut it or justify it.
4. **Never resolve open decisions silently.** A PR that depends on an open question is blocked on that decision, with the proposal's default written down.
5. **Spike the unknowns.** Unknown scope gets a time-boxed spike whose deliverable is an answer and a task list, never production code.

### Estimates

Task durations follow a heavy-tailed (lognormal) distribution, and a gut estimate is a median, not a mean. With the commonly observed spread, the mean is about 1.65 times the median, and the 90th percentile is about 3.6 times. Plan with the mean, commit externally to a high percentile, and say which one you are quoting. When a task outlives its day, re-decompose it the next morning instead of pushing on.

## From Spec to Tests, Docs, Versions, and SLOs

The spec is the hub that keeps the other artifacts honest.

- **Tests.** Every acceptance criterion becomes at least one test whose name cites the requirement ID (`REQ-003: aborts the pending sleep when the signal fires`). A requirement with no test is not done.
- **Docs.** Acceptance criteria become Gherkin scenarios in the package's `features/*.feature`, tagged with their requirement IDs. They run as tests, and the generated specification page links each ID to its scenarios. See [`documentation.md`](documentation.md#specifications-from-gherkin-features).
- **Versions.** The spec's interface section states the SemVer impact on every public interface it touches. See [`versioning.md`](versioning.md) and [`schema-evolution.md`](schema-evolution.md).
- **SLOs.** The spec's SLO section names every objective the change adds or affects, with targets that benchmarks verify. See [`slo.md`](slo.md).

## References

- [RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)
- [INCOSE Guide to Writing Requirements](https://www.incose.org/products-and-publications/se-handbook) (rules for well-formed requirements)
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Companies Using RFCs or Design Docs](https://blog.pragmaticengineer.com/rfcs-and-design-docs/) (The Pragmatic Engineer)
- [Rust RFC process](https://github.com/rust-lang/rfcs) (the RFC outline) and [Oxide RFD 1: Requests for Discussion](https://rfd.shared.oxide.computer/rfd/0001)
- [Working Backwards PR/FAQ](https://workingbackwards.com/resources/working-backwards-pr-faq/) (writing the announcement first)
- [Shape Up](https://basecamp.com/shapeup) (shaping and appetite before building)
- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (Michael Nygard) and [adr.github.io](https://adr.github.io/)
- [GitHub Spec Kit](https://github.com/github/spec-kit) (spec-driven development with agents)
- [Gherkin reference](https://cucumber.io/docs/gherkin/reference/) (Given/When/Then)
- [Task Estimation: Conquering Hofstadter's Law](https://thesearesystems.substack.com/p/task-estimation-conquering-hofstadters) (lognormal task durations)
