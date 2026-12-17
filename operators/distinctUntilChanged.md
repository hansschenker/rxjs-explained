# distinctUntilChanged — Last-Emitted Key Change Detection

RxJS 7.8.2 | B-03 in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code).

## 1. Semantic overview

- Admits the first source value if key selection succeeds.
- Evaluates the configured key selector on every source next, including suppressed values and the first value.
- Uses the original value as its key by default (identity).
- Compares each later key with the key of the last emitted value, using a configurable comparator or strict equality.
- Suppresses the current value when the comparator returns true (at runtime, any truthy result).
- Emits the original value when the comparator returns false, and remembers its selected key before delivery.
- Suppressed values do not change the remembered key.
- Remembers at most one selected key per connection, not the history of keys.
- Introduces no timer, delay, control source, inner subscription or sharing policy.
- Forwards completion and errors and closes the owned source connection on cancellation. Exceptions from key selection and comparison become downstream errors.

## 2. Fundamental mental model

**Compare with the last accepted key, not the previous arrival.**

```text
Data:    --1--1--2--2--1--1--3--|
Result:  --1-----2-----1-----3--|
```

Unlike global distinct, a previously seen key becomes eligible again whenever the comparator admits a change to another key.

For a custom comparator that suppresses changes smaller than three units:

| Arrival | Remembered key before arrival | Output | Remembered key afterward |
| --- | --- | --- | --- |
| 0 | Absent | 0 | 0 |
| 1 | 0 | None | 0 |
| 2 | 0 | None | 0 |
| 3 | 0 | 3 | 3 |
| 4 | 3 | None | 3 |
| 5 | 3 | None | 3 |

This example makes the difference between the immediately previous source value and the last emitted key visible.

## 3. Succinct type notation (Cω)

```text
Data:          A* → A*
Key selector:  A → K    (default: identity)
Comparator:    (K, K) → boolean    (default: strict equality)
```

The input and output element type is preserved. The key type is internal comparison information.

The two 7.8.2 public overloads, expressed with meaningful parameter names:

```typescript
function distinctUntilChanged<A>(
  compareKeys?: (previous: A, current: A) => boolean
): MonoTypeOperatorFunction<A>

function distinctUntilChanged<A, K>(
  compareKeys: (previous: K, current: K) => boolean,
  selectKey: (value: A) => K
): MonoTypeOperatorFunction<A>
```

The clean implementation retains these overloads, with named type aliases `KeyComparator<K>` and `KeySelector<A, K>`.

### Type inference and compatibility

The selector's return type determines the key contract. In TypeScript 5.9.3, however, an unannotated comparator passed inline before the selector may receive contextual parameter types of unknown rather than the later inferred key type. A strict equality test alone works on unknown, so it does not demonstrate that the comparator parameters are strings. The same limitation occurs in the reference RxJS overload.

For reliable key typing, use explicit generic arguments, a typed comparison function or parameter annotations.

```typescript
type Person = { name: string; age: number }

const sameName: (previous: string, current: string) => boolean =
  (previous, current) => previous === current

const byName = distinctUntilChanged<Person, string>(
  sameName,
  person => person.name
)
```

At runtime, a null or undefined comparator selects strict equality, including when a key selector is provided. The public two-argument overload nonetheless requires a comparator in strict TypeScript; passing undefined or null in that position is not a well-typed 7.8.2 call. Both the runtime behavior and the original overload limitation are preserved.

## 4. Behavioral specification

| Dimension | Specification |
| --- | --- |
| Topology | One source, one output |
| Order | First-order selection |
| Trigger | Every source next |
| Value | Original source value; selected key is internal |
| Cardinality | First successful value is emitted, zero or one output per subsequent next |
| Time | Inherits source notification timing |
| State | Absent or last emitted key, subscription-local |
| Sharing | No sharing policy added |
| Cancellation | Closing downstream closes the linked source subscription |
| Termination | Source completion, source error, callback exception or unsubscription |

### State transition and action policy

Let k = selectKey(a). Let p be the key of the last emitted value. The initial state is Empty.

| Previous state | Incoming signal and condition | Next state | Output action |
| --- | --- | --- | --- |
| Empty | next(a), selector succeeds | Ready(k) | next(a) |
| Ready(p) | next(a), comparator(p, k) true | Ready(p) | None |
| Ready(p) | next(a), comparator(p, k) false | Ready(k) | next(a) |
| Either | Selector or comparator throws(e) | Terminated | error(e) |
| Either | complete | Terminated | complete |
| Either | error(e) | Terminated | error(e) |
| Either | unsubscribe | Terminated | Close owned upstream connection |

The comparator is not called for an initial value unless a reentrant key selector has already caused a nested emission to establish the state. Key selection takes place before examining the remembered state. Ordinary non-reentrant sequences of n successfully processed values emit between one and n outputs for n > 0. Empty completion emits none.

The clean implementation makes Empty and Ready explicit using a discriminated union. An actual key of undefined is distinct from the absence of a remembered key.

State is committed before an accepted value is forwarded, so a synchronous emission from the downstream observer sees the newly remembered key. Reentrant selectors and comparators retain the original call ordering; the operator does not serialize callback-triggered emissions.

### Comparison policies

The default relation is strict equality, not SameValueZero as used by distinct.

| Keys | Default comparison result | Later value |
| --- | --- | --- |
| NaN and NaN | False | Emitted |
| +0 and -0 | True | Suppressed |
| Same object reference | True | Suppressed |
| Separate objects with equal fields | False | Emitted |
| undefined and undefined | True | Suppressed |

A custom comparator is a suppression policy. It need not define a mathematical equivalence relation: returning current <= previous implements record-high selection, for example. Neither the language nor RxJS enforces reflexivity, symmetry or transitivity.

## 5. Practical examples

Emit a reading only when the active sensor changes, retaining the complete reading.

```typescript
import { of, distinctUntilChanged } from 'rxjs'
import type { Observable } from 'rxjs'

type Reading = { sensorId: string; value: number }

const readings$: Observable<Reading> = of(
  { sensorId: 'A', value: 10 },
  { sensorId: 'B', value: 20 },
  { sensorId: 'A', value: 12 },
  { sensorId: 'A', value: 15 }
)

const sensorChanges$: Observable<Reading> = readings$.pipe(
  distinctUntilChanged<Reading, string>(
    (previousId, currentId) => previousId === currentId,
    reading => reading.sensorId
  )
)

sensorChanges$.subscribe(reading =>
  console.log('Sensor changed:', reading)
)
// A/10, B/20, A/12
```

The third value is emitted because A differs from the last emitted B. Only the fourth is suppressed. With global distinct on sensorId, the third and fourth would both be suppressed.

A domain-specific comparator can select new record highs.

```typescript
const temperatures$: Observable<number> = of(30, 31, 20, 34, 33, 29, 35, 20)
const recordHighs$: Observable<number> = temperatures$.pipe(
  distinctUntilChanged((previousHigh, current) => current <= previousHigh)
)
// Upon subscription: 30, 31, 34, 35
```

The suppression policy specifies the domain rule. The RxJS operator supplies memory, notification forwarding and cancellation. It adds no sharing, so every subscription begins with an absent remembered key.

## 6. Version-pinned implementation

The original 7.8.2 operator uses two subscription-local variables (a first flag and previous key), the identity default selector, a strict-equality helper, and the lifted connection machinery. It updates state before forwarding a value.

Our clean implementation reuses the project's own generic identity from `src/composition/identity.ts` and linked-subscriber adapter. It names the state variant and `lastEmittedKey` explicitly. The generic default comparison uses strict equality without any. A narrowly scoped identity assertion implements the two public overloads: without a key selector, the input value is its own key. The assertion is not a runtime conversion.

The explicit state representation allocates a small new state object on each accepted value, trading a small allocation for stronger type-level state invariants. Suppressed candidates allocate no new state object.

The supplied analysis correctly identified the version-specific implementation. The review corrects the Foo/Bar/Foo example, removes an accidental Set reference, clarifies contextual comparator inference in TypeScript 5.9.3, and records the strict two-argument signature versus the nullish comparator runtime behavior.

## 7. Verification

The upstream runtime tests cover adjacent equality suppression, custom comparators, selectors, source termination, callback exceptions, cancellation and reentrant emissions. Upstream dtslint verifies preserved source types and valid or invalid comparator and selector combinations.

The clean implementation has 16 independent runtime tests against official RxJS 7.8.2 and explicit expectations. These cover recurring keys, strict equality versus Set equality, record-high and threshold policies, callback execution order, selected key retention under object mutation, nullish defaults, reentry from observers and user functions, separate subscription state, exceptions, virtual time and cancellation.

Strict type tests cover exact source-preserving types, explicitly typed key policies, contextual inference in both implementations, composition with map, and rejected invalid arguments. Agreement is established for tested behavior and does not prove full equivalence.

- [Clean implementation](https://github.com/hansschenker/rxjs-clean-code/blob/main/src/operators/selection/distinctUntilChanged.ts)
- [Behavioral tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/distinctUntilChanged.test.mjs)
- [Type tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/distinctUntilChanged.types.ts)

## 8. References

- [distinctUntilChanged.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/distinctUntilChanged.ts)
- [identity.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/identity.ts)
- [lift.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/distinctUntilChanged-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/distinctUntilChanged-spec.ts)

Initial source analysis supplied by Hans Schenker, created with GitHub Copilot. Reviewed and developed in collaboration with ChatGPT.

[Back to RxJS Explained](../README.md)
