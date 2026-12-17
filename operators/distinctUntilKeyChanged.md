<<<<<<< HEAD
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
=======
# distinctUntilKeyChanged — Property-Based Change Detection

RxJS 7.8.2 | B-03 in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code).

## 1. Semantic overview

- Always emits the first source value without reading its configured property.
- Subsequently compares the specified property of the last emitted source value with that of the current source value.
- Reads both properties at comparison time, previous first, then current.
- Uses strict equality by default. A configured comparator compares the property values.
- A true comparator result suppresses the current value; a false result admits it.
- Emits the complete original value, preserving its source type and reference.
- Remembers the last emitted complete source value; suppressed values do not replace it.
- Introduces no separate state machine, subscription, scheduler, reset input or sharing policy.
- Specializes distinctUntilChanged by supplying a property comparison policy.
- Forwards source completion and error; exceptions during property access or comparison terminate the result; downstream cancellation closes the owned source connection.

## 2. Fundamental mental model

**The change of one property determines whether the complete value is admitted.**

```text
Data:    --Foo/4--Bar/7--Foo/5--Foo/6--|
Result:  --Foo/4--Bar/7--Foo/5---------|
```

For distinctUntilKeyChanged('name'), the first Foo is admitted, Bar changes the name, the second Foo changes it again, and the final Foo is suppressed. The age is not used to make the selection decision.

The comparison is against the property of the last emitted object, not an independent history of property values.

## 3. Succinct type notation (Cω)

```text
Data:           A* → A*
Property:       K ∈ keyof A
Comparison:     (A[K], A[K]) → boolean
```

The two 7.8.2 overloads:

```typescript
function distinctUntilKeyChanged<A>(
  propertyKey: keyof A
): MonoTypeOperatorFunction<A>

function distinctUntilKeyChanged<A, K extends keyof A>(
  propertyKey: K,
  compareProperties: (previous: A[K], current: A[K]) => boolean
): MonoTypeOperatorFunction<A>
```

The key must be a member of the static source type. The indexed access type A[K] determines both comparator argument types. The output remains Observable<A>, not Observable<A[K]>.

With a typed source in pipe, TypeScript 5.9.3 can infer the source shape, the property and comparator arguments. In particular, a string-valued property gives string comparator inputs, while an optional boolean property gives boolean | undefined. Numeric and symbol keys are supported when they belong to the source type.

The runtime API does not validate property existence. An explicitly supplied undefined comparator is accepted at runtime but rejected by the strict two-argument overload. Both public overloads are preserved in the clean implementation.

## 4. Behavioral specification

| Dimension | Specification |
| --- | --- |
| Topology | One source, one output |
| Order | First-order selection |
| Trigger | Every source next |
| Value | Complete original source value |
| Cardinality | One first output, zero or one per subsequent next |
| Time | Inherits source notification timing |
| State | Last emitted complete value, inherited from distinctUntilChanged |
| Sharing | No sharing policy added |
| Cancellation | Delegated downstream-to-upstream cancellation |
| Termination | Source completion, source error, comparison or property access exception, or unsubscription |

### State transition and action policy

Let propertyKey be k, and remember the last emitted complete value p.

| Previous state | Input / condition | Next state | Output action |
| --- | --- | --- | --- |
| Empty | next(a) | Ready(a) | next(a), no property access |
| Ready(p) | next(a), compare(p[k], a[k]) true | Ready(p) | None |
| Ready(p) | next(a), compare(p[k], a[k]) false | Ready(a) | next(a) |
| Ready(p) | Property access or comparator throws(e) | Terminated | error(e) |
| Either | complete | Terminated | complete |
| Either | error(e) | Terminated | error(e) |
| Either | unsubscribe | Terminated | Close owned connection |

The default compare operation is strict equality. As with distinctUntilChanged, a custom comparator acts as a suppression policy and need not be a mathematical equality relation. The first value is emitted without invoking that policy. At runtime truthy comparator results suppress and falsy results admit.

The inherited state is committed before forwarding an accepted value, so downstream reentry compares with the newly remembered object.

### Equality and ordinary property access

- Missing properties and explicit undefined are indistinguishable to strict property equality.
- Two NaN property values are considered unequal; positive and negative zero are equal.
- Object-valued properties compare by reference, not structural equality.
- Bracket access supports inherited properties, getters, proxy traps, and numeric and symbol keys.
- A nullish source value can pass as the first value at runtime when types are bypassed. Later attempts to access a property of a nullish value throw and terminate the result.

The first value can even contain a throwing getter without causing an error until a subsequent comparison reads it. For non-nullish objects missing the key, the property lookup yields undefined; there is no separate missing-key branch.

### A subtle distinction: retained object versus retained key

These two expressions agree for many immutable data sources, but are not interchangeable in general:

```typescript
type Person = { name: string }

distinctUntilKeyChanged<Person>('name')
distinctUntilChanged<Person, string>(
  (previous, current) => previous === current,
  person => person.name
)
```

The first remembers the complete previous object and rereads its property on every later comparison. The second selects a property on every arrival, including the first, and remembers the selected key.

If an emitted object initially has name A and is later mutated to B before another object with name A arrives, distinctUntilKeyChanged emits the new A object. It compares the retained object's current name B with A. The key-selector version suppresses that new object because it retained the original selected key A.

A getter may likewise be called a different number of times, in a different order. We retain the property comparison form to preserve RxJS 7.8.2 behavior. In particular, no cloning, freezing or memoizing of source values is added.

## 5. Practical example

```typescript
import { of, distinctUntilKeyChanged } from 'rxjs'
import type { Observable } from 'rxjs'

type Reading = { sensorId: string; value: number }

const readings$: Observable<Reading> = of(
  { sensorId: 'A', value: 10 },
  { sensorId: 'B', value: 20 },
  { sensorId: 'A', value: 12 },
  { sensorId: 'A', value: 15 }
)

const sensorChanges$: Observable<Reading> =
  readings$.pipe(distinctUntilKeyChanged('sensorId'))

sensorChanges$.subscribe(reading =>
  console.log('Sensor changed:', reading)
)
// A/10, B/20, A/12
```

A custom comparator can specify case-insensitive identity without modifying the objects that flow.

```typescript
const changes$ = readings$.pipe(
  distinctUntilKeyChanged('sensorId',
    (previousId, currentId) =>
      previousId.toLowerCase() === currentId.toLowerCase()
  )
)
```

The property and comparison express the domain decision. The delegated state machine supplies reactive memory, forwarding, lifetime and cancellation. Every independent subscription starts with empty state. No scheduling, delay or sharing is introduced.

## 6. Version-pinned implementation

The original 7.8.2 function returns distinctUntilChanged with a comparator that reads the specified property from both complete values. It uses a truthiness test for the optional custom comparator and otherwise applies strict equality. No other operator mechanism is implemented here.

The clean implementation delegates to our own distinctUntilChanged from B-03 and reuses its KeyComparator type alias, with explicitly typed previousProperty and currentProperty locals. It reads the previous property before the current property and retains the original truthy comparator choice. It has no separate state or connection adapter.

This realizes a useful Clean Code principle: specialize a reusable behavior through a named configuration policy instead of duplicating its state machine.

The supplied explanation correctly identified the two distinct memory models and the version-specific delegation. The review clarifies that a missing property's first value is not actually read, distinguishes live property reading from key projection, and corrects the custom comparison example description (the upstream numeric test checks a parity-based selection policy, not prefix comparison). The exact first-value and comparator truthiness behavior is preserved.

## 7. Verification

Upstream runtime tests cover property equality, missing properties, custom comparators, source errors and completion, cancellation and higher-order composition. Upstream dtslint checks source-preserving inference, valid property keys and incompatible comparator types.

The clean implementation adds 16 independent runtime tests against official RxJS 7.8.2 and explicit expected behavior, including original-reference preservation, strict equality, ordinary bracket access, first-value property access avoidance, getter order, mutation versus key projection, custom comparator policies, nullish values, getter/proxy/comparator exceptions, reentry, separate subscription state, cancellation and virtual time.

Strict TypeScript checks cover exact source-preserving output, inferred property types, optional properties, symbol and numeric keys, composition with map, and rejected incompatible property or comparator types.

- [Clean implementation](https://github.com/hansschenker/rxjs-clean-code/blob/main/src/operators/selection/distinctUntilKeyChanged.ts)
- [Behavioral tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/distinctUntilKeyChanged.test.mjs)
- [Type tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/distinctUntilKeyChanged.types.ts)

## 8. References

- [distinctUntilKeyChanged.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/distinctUntilKeyChanged.ts)
- [distinctUntilChanged.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/distinctUntilChanged.ts)
- [lift.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/distinctUntilKeyChanged-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/distinctUntilKeyChanged-spec.ts)

Initial source analysis supplied by Hans Schenker, created with GitHub Copilot. Reviewed and developed in collaboration with ChatGPT.

[Back to RxJS Explained](../README.md)
>>>>>>> e91f251e3b28b840c79a54362115ca11b5191078
