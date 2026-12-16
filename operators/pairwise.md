# pairwise — Adjacent Pair Accumulation

RxJS 7.8.2 | B-02 in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code).

## 1. Semantic overview

- Remembers the previous value of a source Observable.
- The first source next establishes the remembered value without emitting.
- Every subsequent next emits a tuple containing the previous and current values.
- Consecutive output pairs overlap, and repeated, null and undefined values participate normally.
- Allocates a fresh tuple for each output and preserves the source value references.
- Updates the remembered value before delivering the tuple, preserving correct synchronous reentry.
- Introduces no timer, delay, inner subscription or sharing policy.
- Establishes independent state when each subscription connects.
- Forwards completion and errors without emitting an additional pair.
- Links its source connection to downstream cancellation.

## 2. Fundamental mental model

**The current value becomes the previous value for the next computation.**

```text
Source:   --a--b--c--d--|
Output:   -----x--y--z--|

x = [a, b]
y = [b, c]
z = [c, d]
```

For a finite source of n values, the operator produces max(0, n − 1) pairs if all values are received and no error or early cancellation interrupts the sequence. The pair is emitted at the time of its second value. It is a sliding adjacent pair, not a non-overlapping batch.

## 3. Succinct type notation (Cω)

```text
A* → [A, A]*
```

```typescript
function pairwise<A>(): OperatorFunction<A, [A, A]>
```

The output is a fixed-length, mutable two-element tuple. Both elements have the source value type. A source of string or number therefore yields `Observable<[string | number, string | number]>`. Undefined is included in the element type only if the input type includes it. The operator has no configuration arguments and is not deprecated in 7.8.2.

## 4. Behavioral specification

| Dimension | Specification |
| --- | --- |
| Topology | One source and one output |
| Order | First-order value transformation |
| Trigger | Every source next |
| Value | Previous and current value |
| Cardinality | Zero outputs for the first next, one per subsequent next |
| Time | Output at the current source notification time |
| State | Subscription-local remembered previous value, initially absent |
| Sharing | No sharing policy added |
| Cancellation | Closing downstream closes its owned upstream connection |
| Termination | Source completion, source error or unsubscription; no final flush |

### The hidden state machine

There are two state variants, Empty and Ready(previousValue).

| Previous state | Input | Next state | Output action |
| --- | --- | --- | --- |
| Empty | next(a) | Ready(a) | None |
| Ready(p) | next(a) | Ready(a) | next([p, a]) |
| Either active state | complete | Terminated | complete |
| Either active state | error(e) | Terminated | error(e) |
| Either active state | unsubscribe | Terminated | Close upstream |

The transition logic realizes the pattern `(previousState, input) → (nextState, outputAction)`. The connection machinery handles termination. State is committed before an output action is delivered. If delivery of [a, b] synchronously triggers next(c), the next pair is [b, c].

An explicit state variant distinguishes absence of a previous value from a previous value of undefined. Equality of consecutive values has no bearing on emission. For example, next(a), next(a) produces [a, a].

## 5. Practical example

A stream of sensor readings can be transformed into differences between successive readings.

```typescript
import { of, pairwise, map } from 'rxjs'
import type { Observable } from 'rxjs'

const readings$: Observable<number> = of(10, 15, 13)

const pairs$: Observable<[number, number]> =
  readings$.pipe(pairwise())

const changes$: Observable<number> = pairs$.pipe(
  map(([previousReading, currentReading]) =>
    currentReading - previousReading
  )
)

changes$.subscribe(change => console.log('Reading change:', change))
// Reading change: 5
// Reading change: -2
```

Pairwise supplies the reactive memory. The projection supplies the domain calculation. No sharing is introduced by either operator. Every subscription establishes its own state and receives only the values delivered to it.

## 6. Version-pinned implementation

The original 7.8.2 operator uses a previous-value variable and a boolean indicating whether the first notification has arrived. It snapshots the previous value and stores the current value before forwarding any pair.

We corrected the initial source analysis: in RxJS 7.8.2, pairwise imports `operate` from `src/internal/util/lift.ts` and uses `createOperatorSubscriber` from `OperatorSubscriber.ts`. There is no direct `new Observable` wrapper or `src/internal/operate.ts` dependency in this implementation.

The clean implementation replaces the two implicit state variables with a discriminated union and gives the two states meaningful names. It uses the existing version-pinned connection adapter. This makes the state invariant explicit in the type system, at the cost of one small state object allocation per source next. No scheduler, additional subscription or sharing mechanism is introduced.

Completion and source errors are forwarded by the linked subscriber. Ordinary observer next-handler exceptions are handled by RxJS's safe observer mechanism and are not automatically transformed into source error notifications by pairwise. No custom finalization callback is necessary.

## 7. Verification

The original runtime suite checks overlapping pairs, hot-source subscription boundaries, single and empty sources, never, errors, reentry and synchronous cancellation. Its dtslint suite checks homogeneous and mixed-type tuples and rejection of configuration arguments.

The clean implementation has ten independent behavioral test cases, each checked against official RxJS 7.8.2 and explicit expected behavior. They include repeated and nullish values, tuple and element identity, state isolation, terminal notifications, reentry, cancellation, virtual time and composition. Type tests check exact tuple types, heterogeneous values, contextual inference through pipe and compile-time rejection of invalid usage.

- [Clean implementation](https://github.com/hansschenker/rxjs-clean-code/blob/main/src/operators/accumulation/pairwise.ts)
- [Behavioral tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/pairwise.test.mjs)
- [Type tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/pairwise.types.ts)

## 8. References

- [pairwise.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/pairwise.ts)
- [lift.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/pairwise-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/pairwise-spec.ts)

Initial source analysis supplied by Hans Schenker, created with GitHub Copilot. Reviewed and developed in collaboration with ChatGPT.

[Back to RxJS Explained](../README.md)
