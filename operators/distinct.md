# distinct — Global Uniqueness Filtering

RxJS 7.8.2

## 1. Semantic overview

`distinct` returns an operator that emits, for a source Observable, every source value whose selected key has not appeared before during the current subscription.

- A source value is the unit emitted by `distinct`; a key is the unit used for uniqueness.
- With no `keySelector`, the source value itself is the key.
- With a `keySelector`, the operator calls `keySelector(value)` and compares the returned key against all previously recorded keys.
- Only the first source value for each key is emitted.
- Later values with the same key are discarded.
- The emitted value is the original source value, not the selected key.
- The set is global across the source sequence for that subscription, not limited to adjacent values.
- The set is initially empty and is created independently for every subscription.
- A `flushes` ObservableInput can clear the set. Every `next` from that input clears all previously seen keys, after which previously seen values become eligible again.
- The main source and flush source do not share a test-time schedule. They participate in whichever notifications they receive.
- There is no comparator parameter and no custom equality function; uniqueness uses the JavaScript `Set` algorithm.
- The operator adds no scheduler, buffering, concurrency policy, or sharing boundary.
- Source completion and source errors are forwarded to the result.
- A flush error also ends the result with that error.
- External unsubscription cancels the owned source and flush connections.

## 2. Fundamental mental model

For a sequence of values or selected keys, `distinct` is a stateful source-to-source filter with a seen-set:

```text
State: seenKeys = empty Set

On source next(value):
  key = keySelector ? keySelector(value) : value
  if seenKeys.has(key):
    discard value
  else:
    seenKeys.add(key)
    emit original value

On flush next(_):
  seenKeys.clear()
```

For example:

```text
Source:  1  1  2  2  2  1  2  3  4  3  2  1
Output:  1  2  3  4
```

With a key selector:

```text
Source values: {name: "Foo", age: 4}
               {name: "Bar", age: 7}
               {name: "Foo", age: 5}
Keys:          "Foo" "Bar" "Foo"
Output:        first object, second object
```

The third object is rejected because `"Foo"` is already in the set, even though the objects are different and the ages differ.

## 3. Public API and types

The public implementation is:

```typescript
export function distinct<T, K>(
  keySelector?: (value: T) => K,
  flushes?: ObservableInput<any>
): MonoTypeOperatorFunction<T>;
```

Its stream-level type is:

```typescript
function distinct<T, K>(
  keySelector?: (value: T) => K,
  flushes?: ObservableInput<any>
): OperatorFunction<T, T>
```

`MonoTypeOperatorFunction<T>` means that the operator preserves the source value type in the result:

```typescript
Observable<T> -> Observable<T>
```

It does not alter or infer a narrower element type. The key type `K` is used only for set membership; it is not exposed in the output type.

Typical inference:

```typescript
of(1, 2, 3).pipe(distinct())
// Observable<number>

interface Person {
  name: string;
  age: number;
}

of({ name: 'Tim', age: 30 } as Person).pipe(
  distinct(person => person.name)
)
// Observable<Person>
```

### Key selector

The selector signature is `(value: T) => K`, with no index argument. It is evaluated once for every source `next`, including a value whose key will be duplicated.

The selector is not called for source completion, source error, `flushes` emissions, or on configuration alone.

### Flush parameter

`flushes` is typed as `ObservableInput<any>`:

```typescript
type ObservableInput<T> =
  | Observable<T>
  | InteropObservable<T>
  | AsyncIterable<T>
  | PromiseLike<T>
  | ArrayLike<T>
  | Iterable<T>
  | ReadableStreamLike<T>;
```

This means a flush input may be an RxJS/interop Observable, Promise-like, array-like, iterable, async iterable, or readable-stream-like input. `innerFrom(flushes)` converts it to an internal Observable before subscription.

The value of each flush emission is ignored. Any element, including `undefined`, `null`, or an object, performs the same `Set.clear()` action.

If no second argument is supplied, the set has no automatic external clearing and grows for the lifetime of the subscription.

## 4. JavaScript key semantics

The implementation uses `new Set<K>()`. Therefore its equality is JavaScript `Set` membership, the SameValueZero relation:

| Key pair | Membership result |
| --- | --- |
| `1` and `1` | Duplicate |
| `'a'` and `'a'` | Duplicate |
| `NaN` and `NaN` | Duplicate |
| `+0` and `-0` | Duplicate |
| `null` and `null` | Duplicate |
| `undefined` and `undefined` | Duplicate |
| The same object reference | Duplicate |
| Two structurally equal objects | Distinct unless they have the same reference |

SameValueZero differs from strict equality in that `NaN` is equivalent to `NaN`, and `+0` and `-0` are equivalent. Two object values are not compared structurally. This is true for direct values and for selector results.

The JSDoc in the 7.8.2 implementation mentions a fallback array/`indexOf` Set on runtimes that do not support `Set`, but the actual 7.8.2 source implementation does not contain a fallback branch in `distinct.ts`: it creates a native `Set` directly. In supported modern JavaScript runtimes, the native semantics above apply.

## 5. Cardinality and ordering

For a source that produces `n` values in a subscription, `distinct` produces:

- one output for the first occurrence of each key;
- zero outputs for later occurrences of a key;
- no extra output for completion or flushing;
- at most `n` outputs.

The ordering of distinct values follows source notification order. There is no delay, reordering, or batching. A source next is processed synchronously and, if accepted, is forwarded synchronously at that notification time.

If `distinct` is downstream of a scheduler-producing source or operator, it preserves the source notification timing and adds no scheduler itself.

The pairwise relation is useful:

```text
Source next:
  key unseen -> add then emit
  key seen   -> discard

Source complete -> complete result
Source error    -> error result
Source unsubscribe -> no terminal notification
```

## 6. Lifecycle and state ownership

`distinct` is activated by subscription, not by construction of the operator function or the result Observable. The implementation is:

```typescript
return operate((source, subscriber) => {
  const distinctKeys = new Set();

  source.subscribe(
    createOperatorSubscriber(subscriber, (value) => {
      const key = keySelector ? keySelector(value) : value;
      if (!distinctKeys.has(key)) {
        distinctKeys.add(key);
        subscriber.next(value);
      }
    })
  );

  flushes &&
    innerFrom(flushes).subscribe(
      createOperatorSubscriber(subscriber, () => distinctKeys.clear(), noop)
    );
});
```

There are two important ownership details:

1. `distinctKeys` is allocated inside `operate`'s subscription initializer, so every subscription has separate state.
2. Both the source and, if supplied, the flush input are subscribed underneath the downstream subscription. Closing that subscription closes both owned connections and their resource teardowns.

The result Observable does not cache or share state. If the result has two subscriptions, each:

- creates a separate `Set`;
- evaluates `keySelector` for the notifications reaching that subscription;
- creates a separate flush subscription, if configured;
- subscribes to the source according to the source's normal behavior.

A cold source executes separately for each subscription. A hot or subject source may deliver the same notifications to all subscriptions, but state remains independent in each subscription-local operator chain.

## 7. Source termination and exceptions

### Completion

The source subscriber has no custom `onComplete` handler. It therefore uses `Subscriber`'s normal completion behavior:

1. mark itself stopped;
2. forward `complete` to the result;
3. unsubscribe its child subscription chain.

When the downstream subscription closes on completion, the optional flush subscription is also unsubscribed.

### Source error

A source `error` is forwarded unchanged to the result. Normal `Subscriber` error handling marks the source subscriber stopped and unsubscribes the subscription chain, which includes the flush subscription.

### Key-selector error

The source callback is wrapped by `createOperatorSubscriber`. If `keySelector(value)` throws:

1. `OperatorSubscriber` catches the exception;
2. it calls `destination.error(err)`;
3. the result errors with the thrown value;
4. the subscription chain closes and cancels owned source resources.

The key is not added before a throw. State for previously seen keys remains only for the brief active lifetime but becomes unreachable after the subscription closes.

### Flush error

The flush subscriber has no custom `onError` handler, so a flush error uses the normal subscriber forwarding path and becomes an error on the main downstream subscription. The result is stopped, and the source subscription is closed. The flush input itself is also finalized by normal subscriber behavior.

### Flush completion

The flush subscriber receives an explicit `noop` complete handler, so flush completion does not produce a result completion and does not flush the set. It simply finalizes the flush subscription. The main source continues to control the lifetime of the result.

If the flush stream never emits, the set is never cleared. If it completes without emitting, there is no effect on the set.

### External unsubscription

Calling `unsubscribe()` on the result subscription does not emit `complete`. It closes the result and its child source and flush subscribers. The set is discarded. No further key selectors or downstream `next` calls occur.

During synchronous producers, downstream cancellation stops further iteration. For example, an iterable or array-like flush/source conversion checks subscription closure before continuing loops. Explicitly taking one or a few values from a synchronous source can stop `distinct`'s source iteration.

## 8. Reentry and state commit

The key is added to the set before `subscriber.next(value)`. This state commit matters if the downstream `next` handler synchronously feeds or emits another value back into the source.

For a reentrant source notification:

```text
On source next(value):
  key = selected key
  if unseen:
    add key
    emit value
```

A value is considered seen before its output handler runs. If reentrant code causes the same key to arrive again while the first delivery is still executing, the reentrant value is discarded. Without adding before delivery, the same key could be emitted twice during reentry.

The set is also mutated synchronously by a flush `next`. If a flush notification and a source notification are reentrant with one another, notification ordering is whatever the source/flush producer invokes; `distinct` has no serialization mechanism.

## 9. Memory and flushing

`distinct` stores every unseen key, not just emitted values and not only adjacent keys. The set can therefore grow with the number of distinct keys:

- strings and primitives have their Set entries;
- objects use the object references that the Set retains;
- key strings or primitive key objects are retained by the Set;
- a key selector can hide or release source values, but the returned key objects are still retained by the set.

This can create memory growth for long-running or hot sources. `flushes` is intended to bound that retention. Any emission from the flush input clears all prior keys; the set is not partially pruned.

Flushing is subscription-local and does not emit a value itself. Example:

```typescript
import { distinct, interval, of } from 'rxjs';

const source$ = of(1, 2, 1, 2);
const flush$ = of('clear');

source$.pipe(distinct(undefined, flush$)).subscribe(console.log);
```

The result behavior depends on notification timing. If `source$` and `flush$` both complete synchronously, `source$` is subscribed before `flush$`, so the source emits its complete sequence first and the flush is only subscribed afterward. The flush may then clear state that is about to be discarded by source completion. It is more meaningful with overlapping asynchronous sources.

A periodic flush can be represented by:

```typescript
const value$ = interval(50);
const reset$ = interval(1000);

value$.pipe(distinct(undefined, reset$)).subscribe(console.log);
```

At each 1000 ms signal, all keys are cleared. Values not seen since the most recent signal are distinct again.

The exact scheduling and ordering are determined by the source and flush schedulers. `distinct` itself does not align them.

## 10. Examples

### Direct values

```typescript
import { distinct, of } from 'rxjs';

of(1, 1, 2, 2, 2, 1, 2, 3, 4, 3, 2, 1)
  .pipe(distinct())
  .subscribe(value => console.log(value));

// 1
// 2
// 3
// 4
```

### Selected key

```typescript
of(
  { age: 4, name: 'Foo' },
  { age: 7, name: 'Bar' },
  { age: 5, name: 'Foo' }
)
  .pipe(distinct(person => person.name))
  .subscribe(console.log);

// { age: 4, name: 'Foo' }
// { age: 7, name: 'Bar' }
```

### Repeated key after a flush

```typescript
import { Subject, distinct } from 'rxjs';

const source = new Subject<string>();
const flush = new Subject<void>();

source.pipe(distinct(undefined, flush)).subscribe(value =>
  console.log(value)
);

source.next('a'); // a
source.next('a'); // discarded
flush.next();     // clear
source.next('a'); // a
```

## 11. Implementation dependencies

The RxJS 7.8.2 implementation depends on the following internal facilities:

| Dependency | Role |
| --- | --- |
| `operate` in `src/internal/util/lift.ts` | Creates the `OperatorFunction` and initializes the per-subscription lifted source |
| `source.lift` / `Observable.lift` | Wires the operator into RxJS's lifted Observable/subscription chain |
| `createOperatorSubscriber` / `OperatorSubscriber` | Wraps source next/error/complete callbacks and catches callback exceptions |
| `Subscriber` / `Subscription` | Propagates notifications, owns child subscriptions, and performs teardown |
| `innerFrom` | Converts the flush `ObservableInput` to an internal Observable |
| `noop` | Supplies the flush subscriber's no-op completion handler |
| `MonoTypeOperatorFunction`, `ObservableInput` | Define public stream and flush-input types |

`operate` receives the lifted source and downstream subscriber, invokes `init` only for a subscription, and returns it as an operator in the chain. If initialization itself throws, `operate` sends the error downstream.

`createOperatorSubscriber` adds the callback-specific behavior:

- source `next` callbacks are wrapped so thrown exceptions become downstream errors;
- custom error callbacks are wrapped;
- custom complete callbacks are wrapped;
- teardown is linked to the subscriber chain.

For `distinct`'s source subscriber, no custom error or complete callback is supplied, so normal `Subscriber` forwarding is used.

For the flush subscriber, `distinct` supplies:

```typescript
createOperatorSubscriber(
  subscriber,
  () => distinctKeys.clear(),
  noop
);
```

`noop` is the third argument and therefore the flush subscriber's `onComplete` handler. The flush subscriber is automatically registered as a child of the downstream subscriber. This creates the cancellation link from result unsubscribing or terminal shutdown to flush unsubscription.

## 12. Relation to neighboring operators

| Operator | Keys retained | Emission rule |
| --- | --- | --- |
| `distinct` | All keys seen since creation or most recent flush | Emit once per key |
| `distinctUntilChanged` | Only the previous emitted key | Emit when current key differs from the previous key |
| `distinctUntilKeyChanged` | Implemented through `distinctUntilChanged` | Emit when the selected object property differs by strict or custom comparator |

`distinctUntilChanged` does not remember earlier non-current keys. Therefore an adjacent-repeat sequence such as `1, 1, 2, 2, 1` emits `1, 2, 1`.

`distinct` emits `1, 2` for that sequence.

Neither operator preserves a key as the output value. `distinct` returns the original source value; `distinctUntilChanged` returns the original source value.

## 13. Existing RxJS 7.8.2 tests

The official runtime suite verifies the behavior in four broad groups.

### Set and source behavior

It verifies:

- repeated values are emitted only on their first occurrence;
- an identical sequence in a non-completing source is handled without completion;
- `never`-style or non-completing sources do not complete;
- an empty source completes;
- a source that emits no values but completes completes;
- a source emitting one value emits it;
- a scalar synchronous `of` value emits and completes;
- source errors after earlier emissions forward both the emissions and the error;
- all-different sources preserve every value;
- all-same sources emit once;
- explicit early unsubscription stops emission and unsubscribes upstream;
- unsubscription remains correct through nested `mergeMap -> distinct -> mergeMap` chains;
- a synchronous source stops emitting once downstream `take` closes it.

### Key selection

It verifies:

- values with the same selected key discard later values;
- a key-selector throw is forwarded as the downstream error and closes the source subscription.

### Flushing

It verifies:

- a hot flush stream clears the set at its next notification;
- after clearing, a previously seen key becomes eligible again;
- a flush stream error forwards an error to the result and unsubscribes the source;
- unsubscribing the result unsubscribes the flush stream;
- the explicit `undefined` key-selector form behaves as default key selection with a flush.

The implementation also needs to support the synchronous cancellation test: when the downstream takes three values, it closes the source subscriber; `distinct`'s source subscriber checks closure through the surrounding subscription machinery and stops the producer loop.

## 14. Existing RxJS 7.8.2 type tests

The dtslint suite checks:

- `of(1, 2, 3).pipe(distinct())` produces `Observable<number>`;
- a key selector on `Person` still returns `Observable<Person>`;
- an Observable flush input is accepted;
- interop Observable flush inputs are accepted;
- array-like flush inputs are accepted;
- Promise-like flush inputs are accepted;
- async iterable flush inputs are accepted;
- synchronous iterable flush inputs are accepted;
- readable-stream-like flush inputs are accepted;
- unsupported objects as the flush argument produce a compile-time error;
- passing a string as the key selector produces a compile-time error;
- passing an invalid property access such as `item.foo` in a typed object produces a compile-time error.

These tests confirm that the flush parameter is generic ObservableInput conversion rather than only `Observable<any>`, and that the key selector must be callable and valid for the source element type.

## 15. Source references

- Implementation: `src/internal/operators/distinct.ts`
- Lift machinery: `src/internal/util/lift.ts`
- Operator subscription: `src/internal/operators/OperatorSubscriber.ts`
- Observable input conversion: `src/internal/observable/innerFrom.ts`
- Subscriber and cancellation: `src/internal/Subscriber.ts`, `src/internal/Subscription.ts`
- Observable export: `src/index.ts`
- Operators export: `src/operators/index.ts`
- Runtime tests: `spec/operators/distinct-spec.ts`
- Type tests: `spec-dtslint/operators/distinct-spec.ts`
