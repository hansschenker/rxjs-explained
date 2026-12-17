# RxJS Explained

A collection of detailed, semantically precise explanations of RxJS 7.8.2 — Observables, Operators, Subjects and Schedulers.

**RxJS — A DSL for Reactive Computation**

The aim is to understand the behavior of each RxJS item, not merely how to call its API. We explain what flows, when it flows, what activates the computation, and how it terminates, cancels or shares execution.

## Approach

**Intuition → Specification → Verification**

- Start with a practical mental model and a short semantic overview.
- Describe the inputs, outputs, types, cardinality, ordering and timing.
- Make activation, lifetime, cancellation, sharing and errors explicit.
- Use simple examples and meaningful names to illustrate the behavior, including edge cases.
- Distinguish the public behavioral contract from implementation details.
- Refer to the version-pinned RxJS source and separate source inspection from executable verification.

An Observable can be understood as a sequence of time–value pairs, potentially infinite, together with its notification and lifetime protocol. First-order and higher-order computation are complementary concepts for understanding the flow of values.

## Scope and index

| Area | Explanation |
| --- | --- |
| Observables | [of — Observable creation](observables/of.md), [from — Observable input conversion](observables/from.md) |
| Operators | [map — Value transformation](operators/map.md), [filter — Value selection](operators/filter.md), [tap — Side-effect execution](operators/tap.md), [mapTo — Constant value transformation](operators/mapTo.md), [pluck — Property path transformation](operators/pluck.md), [pairwise — Adjacent pair accumulation](operators/pairwise.md), [distinct — Global uniqueness filtering](operators/distinct.md), [distinctUntilChanged — Last-emitted key change detection](operators/distinctUntilChanged.md), [distinctUntilKeyChanged — Property-based change detection](operators/distinctUntilKeyChanged.md) |
| Subjects | Planned |
| Schedulers | Planned |

Creation functions are grouped under Observables; pipeable operators are grouped under Operators. Each entry can evolve as our understanding improves.

## Version

The reference implementation is [RxJS 7.8.2](https://github.com/ReactiveX/rxjs/tree/7.8.2). Deprecated functionality in this version is explained explicitly rather than silently omitted.

## Related project

[RxJS From First Principles](https://github.com/hansschenker/rxjs-from-first-principles)

## Acknowledgments and collaboration

- **Hans Schenker** — project initiator, maintainer and conceptual direction.
- **ChatGPT (OpenAI)** — AI teaching and research partner, contributing semantic explanations, source-code analysis, examples, terminology and documentation review.
- **GitHub Copilot (CLI and Chat)** — initial source-code analysis for selected explanations, supplied by Hans Schenker.

This project is developed through an ongoing dialogue between Hans Schenker and ChatGPT, with initial analysis from GitHub Copilot where indicated. Explanations are checked against the RxJS 7.8.2 implementation and, where provided, executable examples.

[ChatGPT](https://chatgpt.com/)
