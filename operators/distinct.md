# distinct — Global Uniqueness Filtering

RxJS 7.8.2 | B-03 in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code).

## 1. Semantic overview

- Emits the first source value for each previously unseen key within the current subscription.
- Uses the source value as its key by default, or evaluates a configured key selector once for every source next.
- Emits the original source value, preserving its type and reference.
- Retains all seen keys since connection or the most recent reset, including nonconsecutive keys.
- Uses native JavaScript Set membership (SameValueZero), with no custom comparator.
- An optional control source (the public API's `flushes` input) clears the set on each next, regardless of the signal's value.
- State is committed before output delivery; synchronous reentry therefore observes the committed key.
- Introduces no scheduling, buffering, delay or sharing policy.
- Creates a separate set and owned connections for every subscription.
- Source completion terminates the result. Source or control errors, including key selector exceptions, terminate it with the error. Control completion alone does not terminate it.
- Closing the downstream subscription tears down both owned connections.

## 2. Fundamental mental model

**Remember every key seen during the current uniqueness interval. A reset signal starts a new interval.**

```text
Data:      --a--a--b--a--a--c--|
Reset:     ----------r------|
Result:    --a-----b--a-----c--|
```

The reset occurs between the first b and the next a. It does not produce an output value. A repeated key is ignored until the next reset (if any). Without a reset, uniqueness extends across the full subscription.

For example, source values 1, 1, 2, 2, 1, 3 yield 1, 2, 3, whereas distinctUntilChanged would yield 1, 2, 1, 3.

## 3. Succinct type notation (Cω)

```text
Data:           A* → A*
Configuration:  (A → K)?
Control:        R*?
```

The optional reset input may be any supported ObservableInput, so the R* notation describes its notification stream after conversion rather than the full input conversion API.

```typescript
function distinct<A, K>(
  keySelector?: (value: A) => K,
  flushes?: ObservableInput<any>
): MonoTypeOperatorFunction<A>
```

The key type influences selection, not the type of the emitted value. With no selector the value serves as its own key. There is no index argument to the selector.

The clean version names these parameters `selectKey` and `resetSignal` and uses `ObservableInput<unknown>` because it never inspects a reset value. Standard Observable, interop Observable, array-like, Promise-like, iterable, async iterable and readable-stream-like inputs are supported, as in 7.8.2.

## 4. Behavioral specification

| Dimension | Specification |
| --- | --- |
| Topology | One data source, zero or one control input, one output |
| Order | First-order selection; no inner flattening |
| Trigger | Data next drives selection; control next drives reset |
| Value | Original source value; selected key is internal |
| Cardinality | Zero or one output per data next, none per reset |
| Time | Inherits the time and ordering of incoming signals |
| State | Subscription-local set of all seen keys in the current interval |
| Sharing | No sharing policy added |
| Cancellation | Closing downstream closes both owned connections |
| Termination | Data completion, data or control error, selector exception, or unsubscription |

### State transition and action policy

Let S denote the set of seen keys, initially empty. For data next(a), let k be the selected key (or a itself if no selector is configured).

| Input | Condition | Next state | Output action |
| --- | --- | --- | --- |
| Data next(a) | k not in S | S ∪ {k} | next(a) |
| Data next(a) | k in S | S | None |
| Control next(r) | Any r | Empty set | None |
| Data complete | — | Terminated | complete |
| Data error(e) / control error(e) | — | Terminated | error(e) |
| Selector throws(e) | — | Terminated | error(e) |
| Control complete | — | S; control connection closes | None |
| Unsubscribe | — | Terminated | Close owned connections |

The set is mutated before next(a) is delivered. The notation S ∪ {k} describes that state transition; it does not prescribe allocating a new set for every accepted value.

A reentrant data next with the same key is discarded unless a reset intervened. There is no serialization or new scheduling of data and control signals.

### Key equality

| Keys | Same key? |
| --- | --- |
| NaN and NaN | Yes |
| +0 and -0 | Yes |
| null and null | Yes |
| undefined and undefined | Yes |
| Same object reference | Yes |
| Separate objects with identical properties | No |

The reference source uses a native Set directly despite an older documentation comment describing an array fallback. Its equality relation is SameValueZero, not strict equality. The key set can grow without bound for long-lived streams with new keys. A reset clears all retained keys; it is not selective eviction or a maximum-size guarantee.

### Lifetime and connection order

The source connection is established first, then the optional reset connection. Each is owned by the downstream subscription. A cold finite source that completes synchronously can emit and finish before the reset is connected. In 7.8.2 the subsequent reset subscription is still attempted with an already-closed subscriber, so a custom Observable's subscription and teardown side effects may still execute. This surprising order is retained for compatibility and tested directly.

When both connections remain active, control next clears memory and control complete closes only that control connection. The next data notification is processed with whatever set exists at its arrival. A control error closes the entire result and its owned source connection. That does not imply termination of an independently shared producer.

## 5. Practical examples

Uniqueness by sensor identity retains the full reading.

```typescript
import { distinct, of, Subject } from 'rxjs'
import type { Observable } from 'rxjs'

type Reading = { sensorId: string; value: number }
const readings$: Observable<Reading> = of(
  { sensorId: 'A', value: 10 },
  { sensorId: 'B', value: 20 },
  { sensorId: 'A', value: 12 }
)

const uniqueReadings$: Observable<Reading> =
  readings$.pipe(distinct(reading => reading.sensorId))
```

Only the first A and B readings are emitted upon subscription.

For a live source, a separate reset signal can start another uniqueness interval.

```typescript
const readings = new Subject<Reading>()
const reset = new Subject<void>()

const uniquePerInterval$: Observable<Reading> =
  readings.pipe(distinct(reading => reading.sensorId, reset))

const connection = uniquePerInterval$.subscribe(reading =>
  console.log('First reading for sensor:', reading)
)

readings.next({ sensorId: 'A', value: 10 }) // emitted
readings.next({ sensorId: 'A', value: 12 }) // discarded
reset.next()                             // clears seen keys
readings.next({ sensorId: 'A', value: 14 }) // emitted
connection.unsubscribe()
```

The selector determines domain identity. The operator supplies set membership, reset behavior and subscription ownership. The workflows do not add sharing or schedule the reset; its timing is determined by the control source.

## 6. Version-pinned implementation

The original 7.8.2 implementation uses `operate` from `util/lift.ts`, `createOperatorSubscriber`, a native Set, `innerFrom` for the flush input and an explicit no-op completion handler on the flush connection.

The clean implementation keeps the existing linked-subscriber adapter, uses the public `from` conversion (which delegates to innerFrom without a scheduler), explicitly types `Set<A | K>`, and names the two responsibilities `selectKey` and `resetSignal`. Its reset completion handler intentionally does nothing. No new subscription mechanism is introduced.

The supplied analysis correctly located and explained the 7.8.2 source. The review clarifies the synchronous source-first connection behavior, ownership of the two sibling connections, and the distinction between allocation and semantic state transitions. Reset inputs do not share an operator-imposed schedule, but may use the same scheduler if configured externally.

## 7. Verification

The reference runtime tests cover uniqueness, source errors and completion, selector errors, reset signals, cancellation and higher-order composition. Its type tests cover source-preserving inference, key selection, accepted ObservableInput variants and rejected invalid inputs.

The clean implementation adds 14 independent runtime tests against the official 7.8.2 implementation and explicit expectations. They include SameValueZero, signed zero and object identity, selector invocation, reentry, reset completion and errors, connection ordering, independent state, Promise and array reset conversion, synchronous cancellation, virtual time and coordinated higher-order cancellation. Strict type checking exercises exact output types, configured keys, type flow through map and accepted or rejected reset inputs.

- [Clean implementation](https://github.com/hansschenker/rxjs-clean-code/blob/main/src/operators/selection/distinct.ts)
- [Behavioral tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/distinct.test.mjs)
- [Type tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/distinct.types.ts)

## 8. References

- [distinct.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/distinct.ts)
- [lift.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [innerFrom.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/innerFrom.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/distinct-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/distinct-spec.ts)

Initial source analysis supplied by Hans Schenker, created with GitHub Copilot. Reviewed and developed in collaboration with ChatGPT.

[Back to RxJS Explained](../README.md)
