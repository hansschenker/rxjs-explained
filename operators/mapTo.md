# mapTo — Constant Value Transformation

RxJS 7.8.2 | B-02 in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code).

## 1. Semantic overview

- Emits the configured constant once for each source next notification received while connected.
- Uses the arrival time of a source value as the computational driver, regardless of its content.
- Changes the emitted value type to the type of the configured constant.
- Reuses the exact constant, including an object, array, function or Observable reference.
- Accepts falsy constants, including `undefined`, `null`, zero and `false`.
- Introduces no buffering, scheduler, flattening, deduplication or extra sharing.
- Forwards source completion and errors without emitting a constant for terminal notifications.
- Connects upstream only on subscription. Downstream cancellation tears down its owned upstream connection.
- In RxJS 7.8.2, both overloads are deprecated. They remain fully in scope for our version-pinned project.

## 2. Fundamental mental model

**The arrival of the next value drives computation. The configured constant supplies the emitted value.**

```text
Source: --a----b--c---|
mapTo('x')
Output: --x----x--x---|
```

The horizontal positions describe notification alignment without an added scheduler. The original input value and its type do not influence the result.

## 3. Succinct type notation (Cω)

```text
Operator:       A* → B*
Configuration:  B → (A* → B*)
```

Here `A*` means `Observable<A>`. The preferred overload can accept any source element type.

```typescript
declare function mapTo<B>(constantValue: B): OperatorFunction<unknown, B>
declare function mapTo<A, B>(constantValue: B): OperatorFunction<A, B>
```

Both overloads are deprecated in the 7.8.2 release documentation. The two-type-parameter overload additionally warns about signatures with non-inferable type parameters. Our project intentionally preserves these APIs for 7.8.2.

## 4. Behavioral specification

| Dimension | Specification |
| --- | --- |
| Topology | One source and one output |
| Order | First-order |
| Trigger | Every source next |
| Value | Configured constant |
| Cardinality | One output per successfully delivered source next |
| Time | Inherits source notification timing |
| State | Constant capture; delegated map has a subscription-local index |
| Sharing | No sharing policy added |
| Cancellation | Closing downstream closes the linked source subscription |
| Termination | Source completion or source error; manual cancellation produces no completion |

The constant may itself be an Observable. It is emitted as an ordinary value, with no new inner subscription.

### Response rules

```text
configure(c):
  capture c

subscribe:
  initialize delegated map subscription
  connect source

source next(a):
  emit(c)

source complete:
  forward complete

source error(e):
  forward error(e)

unsubscribe:
  close owned upstream connection
```

This is a value-independent transformation. Source execution may be independent or shared according to the original source and other operators. The constant capture is reused across subscriptions, so mutable object references remain shared if callers mutate those objects.

## 5. Practical example

```typescript
import { fromEvent, mapTo } from 'rxjs'
import type { Observable } from 'rxjs'

type Action = 'reset'

const resetClicks$: Observable<MouseEvent> =
  fromEvent<MouseEvent>(resetButton, 'click')

const resetActions$: Observable<Action> =
  resetClicks$.pipe(mapTo<Action>('reset'))
```

Every click becomes a reset action. The click content is irrelevant. The type flow goes from MouseEvent* to Action*. The event listener is established by subscription and removed at teardown. No sharing is added.

## 6. Source-level implementation

The complete 7.8.2 operator body delegates to map using a function that always returns the captured value:

```typescript
return map(() => value)
```

This gives the user a simple example of a specialized combinator constructed from a more general one.

- The map operator uses `operate` from `src/internal/util/lift.ts` in this release.
- `operate` builds the lifted Observable; the operator initializes its subscription-local index and connects via `createOperatorSubscriber`.
- The projection ignores both the source value and index. The usual map indexing still advances.
- The linked intermediate subscriber provides the usual completion, error and cancellation behavior.
- A user's normal subscribe-next handler is wrapped by ConsumerObserver. In the default configuration, an exception in that handler is reported as an unhandled error; it does not become an ordinary mapTo downstream error notification. This differs from an exception thrown inside a mapping projection.

The initial report described a direct Observable wrapper, `operate({ destination, next })` and `src/internal/operate.ts`. The release-tagged 7.8.2 source instead uses `util/lift.ts` and `OperatorSubscriber`. The alternate implementation description was corrected to match the release.

## 7. Verification

The upstream runtime tests cover repeated and single emissions, empty and errored sources, explicit cancellation, composition and stopping synchronous source work. The upstream dtslint tests confirm number/string inference, a required constant and deprecation.

The companion clean implementation uses its local map function and retains both 7.8.2 overloads. Independent differential tests cover constant substitution including falsy values, identity and nested Observable preservation, terminal notifications, independent subscription, synchronous and manual cancellation, virtual timing and composition. Separate strict TypeScript checks exercise output inference and invalid calls.

- [Clean implementation](https://github.com/hansschenker/rxjs-clean-code/blob/main/src/operators/transformation/mapTo.ts)
- [Behavioral tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/mapTo.test.mjs)
- [Type tests](https://github.com/hansschenker/rxjs-clean-code/blob/main/tests/operators/mapTo.types.ts)

## 8. References

- [mapTo.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/mapTo.ts)
- [map.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/map.ts)
- [lift.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Subscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Subscriber.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/mapTo-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/mapTo-spec.ts)

Initial source analysis supplied by Hans Schenker, created with GitHub Copilot. Reviewed and developed in collaboration with ChatGPT.

[Back to RxJS Explained](../README.md)
