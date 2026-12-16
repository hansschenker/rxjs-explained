# pluck — Property Path Transformation

RxJS 7.8.2 | B-02 in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code).

## 1. Semantic overview

- Extracts the value at a configured property path for every source next notification.
- Produces one output for each successfully processed source value, including an `undefined` output for an unresolved path.
- Traverses string, numeric and symbol keys using ordinary JavaScript property access.
- Preserves a resolved value's reference and does not clone or flatten it.
- Supports inherited properties and invokes ordinary getters and proxy traps.
- Stops traversing a path when a property read yields `undefined`. A final `null` is preserved, while a null intermediate value prevents further useful traversal.
- Has no timer, buffering, inner subscription or sharing policy.
- Captures the path on configuration and establishes the upstream subscription only when connected.
- Throws immediately if the configured path is empty.
- Forwards completion and source errors. Synchronous exceptions during property reads terminate the stream with the thrown reason.
- Uses a linked subscription so downstream cancellation closes its owned source connection.
- Is deprecated in the reference version. We retain its existing behavior and overloads for RxJS 7.8.2.

## 2. Fundamental mental model

**Every incoming object or value supplies the data for a property-path transformation.**

```text
Source: --{a:{b:1}}---{a:{}}---{a:{b:2}}---|
pluck('a', 'b')
Output: ------1------undefined------2-------|
```

Missing data is represented by a normal output value of `undefined`. Each source notification still drives a computation. The operator introduces no deliberate scheduling delay.

## 3. Succinct type notation (Cω)

```text
Operator:       A* → B*
Configuration:  PropertyPath → (A* → B*)
```

For one resolved key, B is the indexed access type A[K]. Nested keys successively determine the next member type. The six precise overloads give one-to-six-key inference.

```typescript
declare function pluck<A, K extends keyof A>(
  key: K
): OperatorFunction<A, A[K]>

declare function pluck<
  A,
  K1 extends keyof A,
  K2 extends keyof A[K1]
>(key1: K1, key2: K2): OperatorFunction<A, A[K1][K2]>
```

The reference also provides a six-key overload with a remaining string path and a general string-path overload returning unknown. Runtime property keys can be strings, numbers or symbols. Public type acceptance depends on the available overloads and the source key types.

The version's static indexed access type can omit undefined even when a path fails at runtime. This is a compatibility limitation of the 7.8.2 signatures. A missing string key may resolve to the unknown fallback instead of being rejected by the compiler. A call with no keys also compiles through that fallback, then throws immediately at runtime. New application code can use map plus optional chaining for more transparent type flow.

## 4. Behavioral specification

| Dimension | Specification |
| --- | --- |
| Topology | One source and one output |
| Order | First-order |
| Trigger | Every source next |
| Value | Resolved property value or undefined |
| Cardinality | One output per successfully evaluated next |
| Time | Inherits source notification timing |
| State | Captured property path; delegated map index is subscription-local |
| Sharing | No sharing policy added |
| Cancellation | Closing downstream closes the linked source subscription |
| Termination | Source completion, source error, property access exception or unsubscription |

### Response rules

```text
configure(path):
  if path is empty: throw Error
  capture path

subscribe:
  connect through map

source next(a):
  current = a
  for key in path:
    current = nullish-safe bracket access of current[key]
    if current is undefined: stop traversal
  emit(current)

source complete:
  forward complete

source error(e):
  forward error(e)

property access throws(e):
  forward error(e) and close

unsubscribe:
  close owned upstream connection
```

Property lookup uses ordinary JavaScript semantics, including inherited keys, primitive boxing and property access side effects. In particular, false, zero, empty string and final null are valid values. A getter or proxy may throw, in which case that reason propagates through the map projection's exception handling.

## 5. Practical example

```typescript
import { of, pluck } from 'rxjs'
import type { Observable } from 'rxjs'

type Reading = Readonly<{
  sensor: Readonly<{ id: string }>
}>

const readings$: Observable<Reading> =
  of({ sensor: { id: 'A' } }, { sensor: { id: 'B' } })

const sensorIds$: Observable<string> =
  readings$.pipe(pluck('sensor', 'id'))
```

The newer expression with equivalent ordinary property-path semantics is:

```typescript
readings$.pipe(map(reading => reading?.sensor?.id))
```

The property access is a user-configured transformation of values over time. Subscription activates the workflow. Repeated subscriptions traverse the values they receive independently.

## 6. Version-pinned implementation

The original operator validates a non-empty path at construction, then delegates to map. Its projection carries a current property value through the path, reads each key with optional bracket access, and returns early on undefined.

Our initial analysis's description of the low-level subscription mechanism was corrected. RxJS 7.8.2 imports `operate` from `src/internal/util/lift.ts` and uses `createOperatorSubscriber` in map. It does not use the alternate `src/internal/operate.ts` mechanism described in the original report.

The companion clean implementation retains all eight overloads and separates property-path traversal from the mapping configuration. It uses `unknown` for the dynamic traversal result with one local property-access assertion. That assertion models JavaScript bracket access and performs no runtime conversion.

## 7. Verification

The original runtime suite checks ordinary and deep extraction, array indexes, symbol keys, unresolved paths, empty-path rejection, terminal notifications, composition and cancellation. Its dtslint suite verifies indexed-access type inference up to six levels, unknown fallback, dynamic paths, string keys, array indexes, symbols and the empty-call compatibility limitation.

The clean implementation has ten independent runtime tests against official 7.8.2 and specified expected traces. These include getter and proxy exceptions, inherited and primitive properties, reference identity, lazy traversal, source errors, early cancellation and virtual-time composition. Strict TypeScript checks exercise the precise and fallback overloads, invalid numeric keys and incompatible output contracts.

- [Clean implementation](https://github.com/hansschenker/rxjs-clean-code/blob/main/src/operators/transformation/pluck.ts)
- [Behavioral tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/pluck.test.mjs)
- [Type tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/pluck.types.ts)

## 8. References

- [pluck.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/pluck.ts)
- [map.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/map.ts)
- [lift.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/pluck-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/pluck-spec.ts)

Initial source analysis supplied by Hans Schenker, created with GitHub Copilot. Reviewed and developed in collaboration with ChatGPT.

[Back to RxJS Explained](../README.md)
