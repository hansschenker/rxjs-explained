# distinctUntilKeyChanged - Property-Based Adjacent Distinction

RxJS 7.8.2

## 1. Semantic overview

`distinctUntilKeyChanged` emits the source value only when the selected object property differs from that property on the previously emitted source value.

- It requires a property key belonging to the source value type.
- It always emits the first source value.
- For later values, it reads `value[key]`.
- With no comparator, it compares those property values using strict equality (`===`).
- With a comparator, it calls `compare(previousValue[key], currentValue[key])`.
- The comparator follows the `distinctUntilChanged` convention: `true` means equal/suppress, `false` means different/emit.
- The emitted value is the complete original source object, not the property value.
- A suppressed value does not become the previous value.
- Therefore repeated property values separated by differing emitted property values can become eligible again.
- The operator has no scheduler, buffering, set, flushing mechanism, inner subscription, or sharing policy of its own.
- It is implemented as a convenience wrapper over `distinctUntilChanged`.
- Source completion and source errors are forwarded; external unsubscription closes the source connection.

The result of:

```text
{ name: "Foo", age: 4 }
{ name: "Bar", age: 7 }
{ name: "Foo", age: 5 }
{ name: "Foo", age: 6 }
```

with `distinctUntilKeyChanged("name")` is:

```text
{ name: "Foo", age: 4 }
{ name: "Bar", age: 7 }
{ name: "Foo", age: 5 }
```

The last `"Foo"` object is suppressed because it follows an emitted `"Foo"` value.

## 2. Fundamental mental model

The public operator is structurally a property comparator:

```typescript
distinctUntilKeyChanged(key, compare?)
```

It creates this `distinctUntilChanged` comparator:

```typescript
(previous: T, current: T) =>
  compare
    ? compare(previous[key], current[key])
    : previous[key] === current[key]
```

The effective state is not a retained property key alone. The underlying `distinctUntilChanged` retains the previous emitted complete source value and calls the wrapper comparator with that value and the current value.

```text
On first source next(value):
  emit value
  underlying previousValue = value

On later source next(current):
  comparator(previousValue, current)

  if true:
    suppress current

  if false:
    emit current
    underlying previousValue = current
```

The property comparison itself is:

```typescript
equal =
  compare
    ? compare(previous[key], current[key])
    : previous[key] === current[key];
```

The result emits no property-only projection and does not copy or freeze source objects.

## 3. Public API

The overloads are:

```typescript
export function distinctUntilKeyChanged<T>(
  key: keyof T
): MonoTypeOperatorFunction<T>;

export function distinctUntilKeyChanged<T, K extends keyof T>(
  key: K,
  compare: (x: T[K], y: T[K]) => boolean
): MonoTypeOperatorFunction<T>;
```

The implementation signature is:

```typescript
export function distinctUntilKeyChanged<T, K extends keyof T>(
  key: K,
  compare?: (x: T[K], y: T[K]) => boolean
): MonoTypeOperatorFunction<T>;
```

The result type is a mono-type operator:

```typescript
MonoTypeOperatorFunction<T>
// equivalent to OperatorFunction<T, T>
// equivalent to Observable<T> -> Observable<T>
```

It does not infer or return `T[K]`. The property type exists only as the comparator input type.

Example:

```typescript
const people = of(
  { name: 'Foo', age: 4 },
  { name: 'Bar', age: 7 }
);

people.pipe(distinctUntilKeyChanged('name'));
// Observable<{ name: string; age: number }>
```

The result keeps the exact source element shape as inferred by TypeScript.

## 4. Default comparator

Without a comparator:

```typescript
previous[key] === current[key]
```

is used.

Therefore strict equality applies to the property values:

| Property pair | Default result |
| --- | --- |
| `1`, `1` | Equal/suppress |
| `"Foo"`, `"Foo"` | Equal/suppress |
| `NaN`, `NaN` | Not equal/emit |
| `+0`, `-0` | Equal/suppress |
| `null`, `null` | Equal/suppress |
| `undefined`, `undefined` | Equal/suppress |
| Same object reference | Equal/suppress |
| Two equal-looking objects | Not equal/emit |

This strict-property behavior differs from `distinct`, which uses `Set`/SameValueZero semantics and remembers every key, and differs from `distinctUntilChanged()` only in that it compares `previous[key] === current[key]` rather than `previous === current`.

`NaN` is a notable special case:

```typescript
of(
  { value: NaN },
  { value: NaN }
).pipe(distinctUntilKeyChanged('value'));
```

emits both objects because `NaN === NaN` is false.

## 5. Custom comparator

The custom comparator receives property values:

```typescript
distinctUntilKeyChanged(
  'name',
  (previousName, currentName) => previousName === currentName
);
```

The return value is equality, not inequality:

```text
true  => suppress current
false => emit current
```

The official suite demonstrates custom prefix comparison:

```typescript
of(
  { val: 1 },
  { val: 2 },
  { val: 3 },
  { val: 4 },
  { val: 5 }
).pipe(
  distinctUntilKeyChanged(
    'val',
    (previous, current) => current % 2 === 0
  )
);
// Comparator true for 2, 4:
// 1, 3, 5
```

The comparator is never a structural-copy or default equality mechanism. RxJS uses exactly its boolean result.

If it always returns `true`, only the first source value is emitted. If it always returns `false`, every later source value is emitted.

The custom comparator is also invoked on property values from two source objects. It is not invoked for the first source value because the underlying `distinctUntilChanged` always emits the first value before calling its comparator.

## 6. TypeScript types

`K` is constrained to `keyof T`:

```typescript
K extends keyof T
```

The key argument therefore must be one of the source object's known property keys.

The dtslint suite confirms:

```typescript
const sample = { name: 'foobar', num: 42 };

of(sample).pipe(distinctUntilKeyChanged('name'));
// Observable<{ name: string; num: number }>

distinctUntilKeyChanged('name', () => true);
// Observable<{ name: string; num: number }>
```

The following are rejected:

- a property absent from `T`;
- an absent property with a comparator;
- a comparator that explicitly declares `number` parameters for a `name: string` property;
- an absent key combined with a typed comparator.

The overload constrains comparator parameters to `T[K]`:

```typescript
interface Person {
  name: string;
  age: number;
}

distinctUntilKeyChanged(
  'name',
  (previousName: string, currentName: string) => true
);
```

is valid.

This is invalid:

```typescript
distinctUntilKeyChanged(
  'name',
  (previousAge: number, currentAge: number) => true
);
```

because `T['name']` is `string`, not `number`.

The operator preserves `T` rather than narrowing to an object with only the key:

```typescript
Observable<Person> -> Observable<Person>
```

It also performs no runtime property existence check. A key is statically constrained, but runtime values can be missing or have `undefined` values. The official suite uses `hot<any>` inputs to verify that objects missing `"val"` are handled by strict property comparison.

TypeScript cannot prove that the comparator is a true equality relation. It only verifies parameter types and boolean return types.

## 7. Missing-property behavior

The implementation does not special-case missing properties.

For:

```typescript
object[key]
```

if `key` is absent:

- JavaScript returns `undefined`;
- strict comparison compares `undefined` against `undefined`;
- missing properties can therefore be considered equal.

The official runtime test supplies objects containing only `valOther`, while invoking:

```typescript
distinctUntilKeyChanged('val')
```

Every property lookup yields `undefined`. The underlying behavior:

```text
First object:
  always emit
  previous property result = undefined

Every later object:
  previous undefined === current undefined
  suppress
```

The expected sequence emits only the first object.

This also means a mix of:

```text
{ val: undefined }
{ valOther: 1 }
```

can be suppressed because both selected property values are `undefined` at runtime, even though the objects are structurally different.

## 8. Cardinality and ordering

For a source sequence:

- the first value is always emitted;
- every later value produces zero or one output;
- source notification order is preserved among emitted values;
- no extra notification is emitted for completion;
- no output is buffered or delayed;
- an accepted value is forwarded synchronously at source notification time.

For a finite source of `n >= 1` values:

```text
1 <= outputCount <= n
```

An empty source emits no value. It forwards source completion.

Example:

```typescript
of(
  { val: 1 },
  { val: 1 },
  { val: 2 },
  { val: 2 },
  { val: 1 }
).pipe(distinctUntilKeyChanged('val'));

// emits:
// { val: 1 }
// { val: 2 }
// { val: 1 }
```

## 9. Lifecycle

### Construction

Calling `distinctUntilKeyChanged(key, compare?)` creates and returns a function that calls `distinctUntilChanged`:

```typescript
return distinctUntilChanged(
  (x: T, y: T) =>
    compare
      ? compare(x[key], y[key])
      : x[key] === y[key]
);
```

The call creates the underlying operator function. It does not subscribe to the source and does not allocate the underlying `previousKey`/`first` state.

### Subscription

The underlying `distinctUntilChanged` allocation occurs when the result is subscribed:

```text
previousValue = uninitialized
first = true
```

Every subscription creates independent state. A cold source is subscribed independently, and a hot source can be observed by multiple subscriptions that each maintain independent previous emitted values.

The implementation itself introduces no sharing. If the result is subscribed twice:

- each subscription has a separate `first` flag;
- each retains its own previous emitted source value;
- comparator calls are independent;
- a cold source runs independently;
- a hot/shared source shares upstream notification delivery only if the source is shared.

### First value

`distinctUntilChanged` always emits the first value. The property comparator and custom comparator are not invoked on the first value.

The underlying `previousKey` is set to the complete first source value, not merely to `T[K]`.

That complete object is later used by the wrapper comparator:

```typescript
previous[key]
current[key]
```

### Later values

For each later source notification:

1. `distinctUntilChanged` calls the wrapper comparator with `previousValue` and `currentValue`.
2. The wrapper optionally calls `compare(previousValue[key], currentValue[key])`.
3. With no comparator, it computes `previousValue[key] === currentValue[key]`.
4. `true` suppresses and leaves `previousValue` unchanged.
5. `false` sets `previousValue = currentValue` and emits `currentValue`.

Suppressed values are intentionally not retained as the new previous object.

### State commit

An accepted value is committed before downstream `next` delivery:

```typescript
previousKey = currentValue;
subscriber.next(currentValue);
```

This protects reentrant downstream code through the underlying `distinctUntilChanged` implementation.

## 10. Exceptions and source termination

### Custom comparator throws

The wrapper comparator closure runs inside `distinctUntilChanged`'s `OperatorSubscriber` callback.

If `compare(...)` throws:

1. the `OperatorSubscriber` catches the thrown value;
2. it forwards it as `destination.error(err)`;
3. the result subscription closes;
4. source subscriptions and owned resources are unsubscribed.

The thrown value is not normalized. A thrown string, object, `null`, or `undefined` can become the downstream error value exactly as supplied.

The official runtime suite verifies a thrown string at the fourth distinct property value:

```text
val 1 -> emit
val 2 -> emit
val 3 -> emit
val 4 -> throw
```

and expects the result to end with `error("error")`.

### Property getter throws

Property access also occurs inside the wrapper comparator:

```typescript
previous[key]
current[key]
```

If a getter throws, that exception occurs in the underlying comparator callback and is caught by the same `OperatorSubscriber` mechanism. The result errors and closes.

Property access is not invoked for the first source value by this wrapper, but it is invoked for later values during the comparator call.

### Source completion

`distinctUntilKeyChanged` supplies no custom completion callback. The underlying source subscriber uses normal `Subscriber.complete()` behavior:

- forward `complete` to the downstream subscriber;
- unsubscribe the source/operator subscription chain.

No extra final value is emitted for a last key.

### Source error

A source error is forwarded unchanged. It does not emit an extra value or run the comparator.

### External unsubscription

Calling `unsubscribe()` on the result:

- closes the downstream subscriber;
- closes the underlying `OperatorSubscriber`;
- unsubscribes the source subscription;
- does not emit `complete`;
- discards the retained previous source value.

## 11. Reentrant and synchronous behavior

The implementation has no explicit reentry logic. It inherits reentry protection from `distinctUntilChanged`:

```text
previous emitted value is committed before subscriber.next()
```

If downstream reentrant code emits the same key, the wrapper compares it against the committed previous value and suppresses or emits according to the comparator.

For synchronous sources, callback execution and state updates occur in the producer call stack. A downstream `take` or explicit unsubscribe closes the subscriber, and a producer that checks `subscriber.closed` stops iterating.

The official synchronous test:

```typescript
new Observable<number>((subscriber) => {
  for (let i = 0; !subscriber.closed && i < 10; i++) {
    subscriber.next(i);
  }
})
.pipe(
  map(value => ({ value })),
  distinctUntilKeyChanged('value'),
  take(3)
)
```

confirms that only side effects `0`, `1`, and `2` occur. The `take(3)` close is honored before the fourth loop iteration.

## 12. Sharing and memory

`distinctUntilKeyChanged` has no sharing policy and retains only the most recent emitted source value through the underlying `distinctUntilChanged` state.

It does not retain:

- suppressed values;
- every prior key;
- a `Set`;
- a history of property values.

Its underlying previous-value reference can keep an emitted object alive for the lifetime of the subscription. A large object with the property key can therefore remain retained until emission of another different key or until the subscription ends.

Suppressed objects are not assigned to the previous-value state. If the source contains a reference to a suppressed object and no other references exist, it can become eligible for garbage collection.

`distinctUntilKeyChanged` itself does not flush or clear state; it only retains the current last emitted object until subscription termination or replacement by an accepted object.

## 13. Implementation dependencies

The implementation is in:

```text
src/internal/operators/distinctUntilKeyChanged.ts
```

and depends directly on:

| Dependency | Role |
| --- | --- |
| `distinctUntilChanged` | State machine and source subscription wrapper |
| `MonoTypeOperatorFunction<T>` | Public result type |
| `operate` | Indirectly reached through `distinctUntilChanged` |
| `createOperatorSubscriber` | Indirectly catches comparator/property-access throws |
| `OperatorSubscriber` / `Subscriber` | Indirect notification, error, completion and unsubscribe behavior |
| `Subscription` | Parent/child cancellation |
| `identity` / strict comparison | Used indirectly by `distinctUntilChanged` default key/comparison logic |

The dependency chain is:

```text
distinctUntilKeyChanged
  -> distinctUntilChanged(comparator)
     -> operate(...)
        -> Observable.lift(...)
           -> source.subscribe(createOperatorSubscriber(...))
```

The wrapper itself contains no separate `Set`, `previousKey`, `first` flag, or direct source subscription.

The public function is exported by:

```text
src/operators/index.ts
src/index.ts
```

and can be imported from `rxjs/operators` or `rxjs`.

## 14. Relation to neighboring operators

| Operator | Comparison unit | State retained |
| --- | --- | --- |
| `distinctUntilKeyChanged(key, compare?)` | Property `value[key]` | Last emitted complete object |
| `distinctUntilChanged()` | Complete source value | Last emitted key/value |
| `distinctUntilChanged(comparator, keySelector)` | Selected key | Last emitted selected key |
| `distinct()` | All source/selector keys seen | All keys since last subscription/flush |

For `distinctUntilKeyChanged("name")`, the implementation is effectively:

```typescript
distinctUntilChanged(
  (previous, current) => previous.name === current.name
)
```

For a custom property comparator:

```typescript
distinctUntilKeyChanged(
  'name',
  (previousName, currentName) => previousName === currentName
)
```

is effectively:

```typescript
distinctUntilChanged(
  (previousPerson, currentPerson) =>
    previousPerson.name === currentPerson.name
)
```

The convenience function is more compact but does not add different state or lifecycle behavior.

Compared with `distinct`:

```text
distinctUntilKeyChanged("name"):
  Foo -> Bar -> Foo -> Foo
  emits Foo, Bar, Foo

distinct(person => person.name):
  Foo -> Bar -> Foo -> Foo
  emits Foo, Bar
```

The former compares against the last emitted value; the latter remembers every key since subscription.

## 15. Existing RxJS 7.8.2 runtime tests

The official runtime suite verifies:

- values with a property key `k` are suppressed, emitted and re-emitted in source order;
- all repeated property values emit only once consecutively;
- hot sources that continue after the last assertion do not complete;
- missing property keys are treated as `undefined` and do not prevent the first source value from being emitted;
- source streams that never complete do not complete;
- hot sources that emit no value do not complete;
- empty sources complete;
- sources that emit no value but complete complete;
- single-element sources emit;
- scalar `of` objects emit and complete;
- source errors forward after emitted values;
- source-thrown errors are forwarded;
- all-different property values preserve all source values;
- explicit early unsubscription stops output and unsubscribes upstream;
- unsubscription chain integrity is preserved through `mergeMap -> distinctUntilKeyChanged -> mergeMap`;
- all-same property values emit once;
- a comparator that always returns `true` emits once;
- a comparator that always returns `false` emits every value;
- custom property selectors suppress according to the comparator result;
- comparator throws become downstream errors;
- synchronous sources stop after downstream `take` closes the subscription.

The suite also demonstrates the central missing-key behavior: if every object lacks the selected key, every later selected value is `undefined`, strict equality suppresses later objects, and only the first object is emitted.

## 16. Existing RxJS 7.8.2 type tests

The dtslint suite verifies:

- `distinctUntilKeyChanged('name')` infers the original object shape;
- `distinctUntilKeyChanged('name', () => true)` preserves the original object shape;
- an absent key is a compile-time error;
- an absent key with a comparator is a compile-time error;
- a number comparator against a string property is a compile-time error;
- an absent key with a number comparator is a compile-time error.

These tests confirm property-key correctness and comparator parameter types while preserving `Observable<T>` as the result type.

## 17. Source references

- Implementation: `src/internal/operators/distinctUntilKeyChanged.ts`
- Delegated implementation: `src/internal/operators/distinctUntilChanged.ts`
- Operator subscriber: `src/internal/operators/OperatorSubscriber.ts`
- Lift machinery: `src/internal/util/lift.ts`
- Observable and subscription lifecycle: `src/internal/Observable.ts`, `src/internal/Subscriber.ts`, `src/internal/Subscription.ts`
- Public types: `src/internal/types.ts`
- Public exports: `src/operators/index.ts`, `src/index.ts`
- Runtime tests: `spec/operators/distinctUntilKeyChanged-spec.ts`
- Type tests: `spec-dtslint/operators/distinctUntilKeyChanged-spec.ts`
