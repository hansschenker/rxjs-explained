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
