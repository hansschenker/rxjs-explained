# distinctUntilChanged — Adjacent Equality Suppression

RxJS 7.8.2

## 1. Semantic overview

`distinctUntilChanged` emits the source value only when it differs from the previously emitted value under a configured equality policy.

- It always permits the first source value.
- For every later source value, it derives a key.
- With no key selector, the key is the source value itself.
- With a key selector, the key is `keySelector(value)`.
- A `comparator(previousKey, currentKey)` that returns `true` means "equal"; the current value is suppressed.
- A comparator that returns `false` means "different"; the current original value is emitted.
- When a value is emitted, its selected key becomes the previous key.
- A suppressed value does not update the previous key.
- Therefore the operator compares against the last emitted key, not against every key seen or against the immediately previous source value unless all source values are emitted.
- It is commonly called an adjacent/last-emitted distinctness operator, although the exact comparison is to the last emitted key rather than always to the immediately previous source notification.
- It does not add `take`, batching, scheduling, flushing, inner subscriptions, concurrency, or sharing.
- Source completion and source error are forwarded.
- Unsubscription closes the owned source connection and does not emit completion.

## 2. Fundamental mental model

The implementation maintains two subscription-local variables:

```text
previousKey
first = true
```

For each source value:

```text
currentKey = keySelector(value)

if first:
  first = false
  previousKey = currentKey
  emit original value
else if comparator(previousKey, currentKey) === false:
  previousKey = currentKey
  emit original value
else:
  suppress original value
```

This is the key behavioral distinction:

```text
Source:                1  1  1  2  2  2  1  1  3  3
Result:                1        2        1     3
```

The second `1` is suppressed because it matches the last emitted `1`. The sequence `2, 2, 2` emits only the first `2` because it differs from the last emitted `1`.

By contrast, global `distinct` would emit `1, 2, 3` and would never emit `1` again. `distinctUntilChanged` emits `1, 2, 1, 3` because `1` differs from the immediately preceding emitted key `2`.

The value itself is emitted; the key is internal comparison state.

```typescript
const value = { id: 10, name: 'A' };
// keySelector may return only value.name,
// but downstream receives the complete object.
```

## 3. Public API and overloads

The public overloads in RxJS 7.8.2 are:

```typescript
export function distinctUntilChanged<T>(
  comparator?: (previous: T, current: T) => boolean
): MonoTypeOperatorFunction<T>;

export function distinctUntilChanged<T, K>(
  comparator: (previous: K, current: K) => boolean,
  keySelector: (value: T) => K
): MonoTypeOperatorFunction<T>;
```

The implementation signature is:

```typescript
export function distinctUntilChanged<T, K>(
  comparator?: (previous: K, current: K) => boolean,
  keySelector: (value: T) => K = identity as (value: T) => K
): MonoTypeOperatorFunction<T>;
```

All overloads return `MonoTypeOperatorFunction<T>`:

```typescript
Observable<T> -> Observable<T>
```

Consequently, the type of emitted values remains `T`. `distinctUntilChanged` cannot infer a narrower output type. A key selector may return `K`, but `K` is not an output element type.

### No arguments

```typescript
distinctUntilChanged()
```

uses strict equality:

```typescript
previousKey === currentKey
```

as the comparator, and `identity` as the key selector.

The strict equality implementation differs from JavaScript `Set` semantics:

| Pair | Default comparator |
| --- | --- |
| `NaN`, `NaN` | `false`, so emit every `NaN` |
| `+0`, `-0` | `true`, so suppress |
| `1`, `1` | `true`, suppress |
| Two equal-looking objects | `false`, emit unless same reference |

The default result for an object is reference-based: different object instances are considered unequal even if their properties match.

### Custom comparator

```typescript
distinctUntilChanged(
  (previous: T, current: T) => boolean
)
```

The comparator is interpreted as an equality predicate:

- `true` means equal/suppress;
- `false` means distinct/emit.

This is the inverse of a difference predicate. A caller that wants no suppression must return `false` for every comparison.

```typescript
distinctUntilChanged(() => true)
// First source value only.

distinctUntilChanged(() => false)
// Every source value, except that the first still emits normally.
```

The second statement is true because every later comparator call returns `false`, although the first value always emits regardless of comparator result.

The comparator is not called for the first source value.

### Custom comparator and key selector

```typescript
distinctUntilChanged(
  (previousKey: K, currentKey: K) => boolean,
  (value: T) => K
)
```

requires both arguments and compares keys, not original values:

```typescript
interface Person {
  name: string;
  age: number;
}

of<Person>(
  { name: 'Foo', age: 4 },
  { name: 'Bar', age: 7 },
  { name: 'Foo', age: 5 }
).pipe(
  distinctUntilChanged(
    (previousName, currentName) => previousName === currentName,
    person => person.name
  )
)
// emits Foo/age 4 and Bar/age 7;
// Foo/age 5 is suppressed.
```

The key selector is called for every source value, including the first value.

The key selector is not called:

- if the source emits nothing;
- for source completion;
- for source error;
- by construction of the operator alone.

### Null comparator

The implementation normalizes the comparator with:

```typescript
comparator = comparator ?? defaultCompare;
```

so both `undefined` and `null` use strict equality at runtime. TypeScript's public overload still describes `undefined` as omission, while `null` is not a normal public argument. The official test suite passes `null as any` with a key selector to verify the runtime behavior. The implementation also preserves strict equality for a key selector by passing `null` and a key selector.

## 4. Type semantics

The dtslint suite verifies that:

- `of(sample).pipe(distinctUntilChanged())` is `Observable<Person>`;
- a comparator of `(Person, Person) => boolean` is accepted;
- a `(string, string) => boolean` comparator paired with `person => person.name` is accepted;
- a string argument is rejected;
- comparator parameters that access nonexistent properties are rejected;
- comparator parameter types do not contradict the selected key type.

The overload for a key selector permits inference of `K` from both the key selector and the comparator context:

```typescript
distinctUntilChanged(
  (previousName, currentName) => previousName === currentName,
  person => person.name
)
```

The key selector returns `string`, so both comparator parameters infer `string`.

If the key selector returns `string` but the comparator parameters are explicitly declared `number`, TypeScript rejects the combination because `number` and `string` are incompatible.

The ordinary no-key overload has a simple invariant:

```typescript
type Comparator<T> = (previous: T, current: T) => boolean;
```

The key overload has:

```typescript
type KeyComparator<K> = (previous: K, current: K) => boolean;
type KeySelector<T, K> = (value: T) => K;
```

The result remains `T`. TypeScript does not verify the runtime meaning of `true`: a function can lie or produce a comparison that is not reflexive. RxJS follows the boolean result rather than enforcing mathematical equality.

## 5. Cardinality and ordering

For a successful source sequence:

- the first source value produces one output;
- each later source value produces zero or one output;
- an output is delivered at the source notification time;
- no source notification is reordered or buffered;
- source order is preserved among emitted values;
- completion produces no additional value;
- error produces no additional value.

For finite input `n >= 1`:

```text
1 <= outputCount <= n
```

if the subscription receives all values and no terminal/error/cancellation event intervenes.

An empty source produces no output. It forwards source completion. A source that produces no value but never completes produces no output and remains pending.

## 6. State transition

The exact semantics are:

| State | Input | Predicate result | Next state | Action |
| --- | --- | --- | --- | --- |
| first | source next `value` | ignored | ready with selected key | `next(value)` |
| ready(key) | source next `value` | keySelector throws | terminated by error | `error(thrown)` |
| ready(previous) | source next `value` | comparator throws | terminated by error | `error(thrown)` |
| ready(previous) | source next `value` | current key equals previous under comparator | ready(previous) | no next |
| ready(previous) | source next `value` | current key differs under comparator | ready(current) | `next(value)` |
| any active state | source complete | — | terminated | `complete()` |
| any active state | source error | — | terminated | `error(error)` |
| any active state | external unsubscribe | — | terminated | close source connection |

Only an emitted value updates `previousKey`. Suppressed values do not change it.

## 7. Lifecycle

The implementation is subscription-activated:

```typescript
return operate((source, subscriber) => {
  let previousKey: K;
  let first = true;

  source.subscribe(
    createOperatorSubscriber(subscriber, (value) => {
      const currentKey = keySelector(value);

      if (first || !comparator!(previousKey, currentKey)) {
        first = false;
        previousKey = currentKey;
        subscriber.next(value);
      }
    })
  );
});
```

### Activation

Calling `distinctUntilChanged(...)` only creates an operator function and stores the comparator/key-selector closures. The `Set`, `previousKey`, and `first` state do not exist before subscription.

Each subscription:

- starts `first = true`;
- defines a separate `previousKey`;
- subscribes to the source;
- captures independent callback state.

A cold source executes once per subscription. A shared/hot source has multiple independent operator states even when multiple subscribers receive from one shared execution.

### Source subscription

The source is subscribed with an `OperatorSubscriber` whose downstream is the outer subscriber:

```typescript
source.subscribe(createOperatorSubscriber(subscriber, onNext));
```

The `OperatorSubscriber` is itself a child of the downstream subscription through `Subscriber` construction. This is one link in the normal RxJS parent/child subscription chain.

### Completion

The implementation supplies no custom `onComplete`. Normal `Subscriber` completion:

1. marks the operator subscriber stopped;
2. forwards `complete` to the downstream subscriber;
3. unsubscribes the operator subscriber and owned children.

No final emission is added.

### Source error

The implementation supplies no custom `onError`. A source error is forwarded unchanged to the downstream subscriber. Normal error handling closes the subscription chain.

### Comparator/key-selector exceptions

Both callbacks execute inside the `onNext` wrapper created by `createOperatorSubscriber`. That wrapper catches a thrown callback value and calls:

```typescript
destination.error(err);
```

There is no special conversion of callback exceptions to different exception types. The exact thrown value, including `null`, `undefined`, or a string, becomes the downstream error value.

The source subscription closes as a consequence of downstream error finalization.

The key is committed before `subscriber.next(value)`:

```typescript
first = false;
previousKey = currentKey;
subscriber.next(value);
```

This protects against reentrant notifications.

## 8. Reentry

The previous key is updated before output delivery. The official suite contains a `Subject<number | undefined>` reentry case:

```typescript
subject.pipe(distinctUntilChanged()).subscribe((value) => {
  results.push(value);
  subject.next(1);
});

subject.next(1);
```

The first external `subject.next(1)`:

1. is the first source value;
2. updates `previousKey` to `1`;
3. emits `1`;
4. enters the downstream observer;
5. downstream calls `subject.next(1)` reentrantly.

The reentrant `1` compares against `previousKey = 1`, is suppressed, and does not emit again. State therefore prevents a duplicate reentrant emission.

Without the commit-before-next behavior, reentrant code could treat the same first value as first again and emit repeatedly.

If a downstream observer changes the source synchronously after an accepted value with a different key, that later notification is processed under the newly committed key.

## 9. Synchronous cancellation

`distinctUntilChanged` does not itself stop a producer. RxJS subscription cancellation closes the downstream and source subscribers, and producers observe `subscriber.closed`.

The official test creates a custom synchronous Observable:

```typescript
new Observable<number>((subscriber) => {
  for (let i = 0; !subscriber.closed && i < 10; i++) {
    sideEffects.push(i);
    subscriber.next(i);
  }
})
```

with:

```typescript
.pipe(distinctUntilChanged(), take(3))
```

Because `take(3)` closes the chain after the third accepted value, the source loop stops after emissions `0`, `1`, and `2`; all 10 iterations do not execute.

The first and subsequent values are all distinct under the default strict comparator, so `take` gets exactly three values.

For a hot or asynchronous source, external unsubscription stops later notifications through the normal Subscriber chain. It does not call `complete`.

## 10. Sharing and independent state

`distinctUntilChanged` does not call `share`, `shareReplay`, or multicast. Its only state is local to the subscription-created operator subscriber.

Example:

```typescript
const sharedSource = of(1, 1, 2);
const result = sharedSource.pipe(distinctUntilChanged());

result.subscribe(console.log); // 1, 2
result.subscribe(console.log); // 1, 2
```

If the source is cold, it executes twice. If the source is hot and two consumers subscribe independently, each operator chain evaluates the source notification with independent `first` and `previousKey` state.

If an upstream operator shares execution, the downstream operators still get independent instances and independent state per downstream subscription.

## 11. Comparisons and practical examples

### Strict equality

```typescript
of(1, 1, 2, 2, 1, 1, 3)
  .pipe(distinctUntilChanged())
  .subscribe(console.log);
// 1
// 2
// 1
// 3
```

### Custom equality

```typescript
const products$ = of(
  { name: 'Notebook', category: 'office' },
  { name: 'Pencil', category: 'office' },
  { name: 'Pen', category: 'office' },
  { name: 'USB cable', category: 'electronics' }
);

const changes$ = products$.pipe(
  distinctUntilChanged(
    (previousCategory, currentCategory) =>
      previousCategory === currentCategory,
    product => product.category
  )
);

changes$.subscribe(console.log);
// Notebook
// USB cable
```

### Always equal comparator

```typescript
of('a', 'b', 'c')
  .pipe(distinctUntilChanged(() => true))
  .subscribe(console.log);
// a
```

### Always unequal comparator

```typescript
of('a', 'a', 'a')
  .pipe(distinctUntilChanged(() => false))
  .subscribe(console.log);
// a
// a
// a
```

### Comparator control direction

A comparator can implement a domain-specific "record remains unchanged" policy:

```typescript
of(30, 31, 20, 34, 33, 29, 35, 20).pipe(
  distinctUntilChanged((previousHigh, current) => {
    return current <= previousHigh;
  })
);
// 30, 31, 34, 35
```

This works because `true` suppresses and `false` emits. Here the previous key is itself the last emitted record high.

## 12. Implementation dependencies

The RxJS 7.8.2 implementation is in:

```text
src/internal/operators/distinctUntilChanged.ts
```

Relevant dependencies:

| Dependency | Responsibility |
| --- | --- |
| `MonoTypeOperatorFunction` | Public `Observable<T> -> Observable<T>` operator type |
| `identity` | Default key selector without a user key selector |
| `operate` / `lift.ts` | Creates the liftable `OperatorFunction` and initializes state upon subscription |
| `createOperatorSubscriber` | Wraps source `next` and catches callback exceptions |
| `OperatorSubscriber` / `Subscriber` | Notification forwarding, error/complete/unsubscribe behavior |
| `Subscription` | Parent/child cancellation and teardown |
| `Observable.lift` | Wires the lifted source and operator subscriber into the Observable chain |

`identity` is the function that returns its argument unchanged:

```typescript
export const identity = <T>(x: T): T => x;
```

`operate` receives the lifted source and outer subscriber. It invokes `init` once per subscription. Initialization and source subscription exceptions are converted into downstream errors.

`createOperatorSubscriber` protects comparator/key-selector callback exceptions by calling `destination.error(err)`. Normal source completion and error forwarding use `Subscriber` behavior because no custom callbacks are supplied.

The result is exported from:

```text
src/operators/index.ts
src/index.ts
```

and can be imported from `rxjs/operators` or `rxjs`.

## 13. Relation to neighboring operators

| Operator | Previous key | Output rule |
| --- | --- | --- |
| `distinctUntilChanged()` | Last emitted key | Strictly unequal to last emitted key |
| `distinctUntilChanged(comparator)` | Last emitted source/key | Comparator returns `false` |
| `distinctUntilChanged(comparator, keySelector)` | Last emitted selected key | Key differs according to comparator |
| `distinctUntilKeyChanged(key, compare?)` | Previous key property | Implemented through `distinctUntilChanged` |
| `distinct()` | All keys seen since subscription/flush | Emit once per key |

`distinctUntilKeyChanged<T, K>` calls `distinctUntilChanged` with an equality function that accesses `key` from previous and current values:

```typescript
distinctUntilChanged(
  (x, y) => compare
    ? compare(x[key], y[key])
    : x[key] === y[key]
);
```

This means `distinctUntilKeyChanged` is a thin convenience around `distinctUntilChanged` rather than a separate state implementation.

## 14. Existing RxJS 7.8.2 runtime tests

The official runtime suite covers:

- numeric and string sequences with repeated values;
- repeated values over a continuing source;
- hot sources that do not complete;
- cold `never`-style sources;
- hot sources that emit no value;
- empty sources;
- hot sources that emit no values but complete;
- single-element sources;
- scalar `of` values;
- source errors after emitted values;
- source-thrown errors;
- all-different sources;
- explicit early unsubscription;
- unsubscription chain integrity through `mergeMap -> distinctUntilChanged -> mergeMap`;
- all-same sources;
- a comparator that always returns `true`;
- a comparator that always returns `false`;
- custom comparator behavior;
- comparator throwing;
- key selector with custom comparator;
- key selector used on the first emitted source value;
- key selector throwing;
- synchronous source cancellation with `take`;
- synchronous reentrant subject notifications.

The reentry test specifically protects against a fixed bug class: when downstream code reemits the same value, the state must be committed before next delivery so the reentrant duplicate is not emitted again.

## 15. Existing RxJS 7.8.2 type tests

The dtslint suite verifies:

- no-argument use with an object source infers `Observable<Person>`;
- a direct object comparator is accepted;
- a key selector with a string comparator is accepted;
- a string used as the comparator is rejected;
- invalid properties in either comparator parameter are rejected;
- invalid properties in the key selector are rejected;
- explicit comparator parameter types incompatible with the key-selector result are rejected.

These tests confirm that:

- the input and output element type is preserved;
- comparator types match `T` without a key selector;
- comparator key types match `K` with a key selector;
- source and key properties must be valid TypeScript members.

## 16. Source references

- Implementation: `src/internal/operators/distinctUntilChanged.ts`
- Operator subscriber: `src/internal/operators/OperatorSubscriber.ts`
- Lift machinery: `src/internal/util/lift.ts`
- Identity default selector: `src/internal/util/identity.ts`
- Observable and subscription lifecycle: `src/internal/Observable.ts`, `src/internal/Subscriber.ts`, `src/internal/Subscription.ts`
- Public operator export: `src/operators/index.ts`
- Main package export: `src/index.ts`
- Runtime tests: `spec/operators/distinctUntilChanged-spec.ts`
- Type tests: `spec-dtslint/operators/distinctUntilChanged-spec.ts`
