# take — First-Value Limit

RxJS 7.8.2

## 1. Semantic overview

- Emits at most the first `count` `next` values received from the source.
- If the source completes or errors before `count` values have arrived, forwards the source's terminal notification.
- Once `count` values have been forwarded, completes and unsubscribes from the source.
- Preserves the type and reference of each accepted value.
- Creates no scheduling, buffering, filtering policy, or flattening behavior.
- Subscribes independently for each subscription and maintains an independent `seen` counter.
- Does not share or transform the source.

**Mental model:** `take(count)` is a limit on the source's successful `next` notifications.

```text
Source: --10------20------30------40--|
take(2)     │       │
Output: --10------20|
```

After the second value, the downstream output completes at that point; later source values are not observed.

## 2. Type and configuration

```typescript
declare function take<T>(
  count: number
): MonoTypeOperatorFunction<T>;
```

`MonoTypeOperatorFunction<T>` means that `take` changes the sequence but preserves `Observable<T>`:

```text
Configuration: number -> (Observable<T> -> Observable<T>)
```

At compile time, `count` must be a `number`. The dtslint suite verifies that `take(7)` preserves `Observable<number>` and that `take('7')` is rejected. RxJS does not use a runtime integer assertion. JavaScript coercion and special numeric values therefore affect runtime behavior even though TypeScript normally prevents string counts.

## 3. Cardinality and edge cases

| Count or source | Accepted values | Terminal behavior |
| --- | --- | --- |
| `take(n)` with `n > 0` | Up to `n` source values | Completes after the limit; otherwise forwards source completion or error |
| Empty source | No values | Source completion is forwarded |
| Fewer than `count` values | Every source value | Source completion is forwarded |
| Infinite source | `count` values | Completes from `take` after the limit and unsubscribes |
| `take(0)` | No values | Completes immediately without subscribing to the source |
| `take(-n)` | No values | Completes immediately without subscribing to the source |
| Source error | Values accepted before the error | Source error is forwarded unchanged |
| Explicit unsubscription | Values accepted before closure | No completion; source is unsubscribed |

The no-value fast path is used for `count <= 0`, including negative values and zero. It returns `EMPTY`, a constant Observable that completes synchronously. It does not subscribe to the original source.

### Runtime count boundary behavior

The public contract describes a maximum number of values, but the implementation does not round or validate the count. Useful boundary distinctions are:

- A fractional positive count does not represent a legitimate whole-value limit. It is compared numerically after `seen` is incremented.
- `take(Infinity)` remains active through all values and completes only when the source completes.
- `take(NaN)` allows no value because `++seen <= NaN` is false.
- `take('2' as any)` still works in JavaScript: numeric coercion makes both limit comparisons succeed as for `take(2)`.
- `take(2.5)` accepts source values 1 and 2, then rejects value 3. It neither completes at value 3 under the `<=` test nor continues to emit later values, so a never-ending source can remain open; a terminating source forwards its terminal notification.

These fractional and coercive cases are implementation-realized JavaScript behavior rather than a TypeScript contract. Application code should supply a non-negative integer.

## 4. Fundamental control flow

For `count > 0`, `take` creates a subscription-local counter:

```text
seen := 0

On source next(value):
  seen := seen + 1
  if seen <= count:
    forward next(value)
    if seen >= count:
      complete downstream

On source complete:
  forward complete

On source error(error):
  forward error(error)

On explicit unsubscribe:
  close subscriber and unsubscribe source
```

The counter is incremented before the limit comparison. This matters for reentrancy: each nested source notification is counted even if the outer `next` delivery is still running.

The implementation uses `<=` in both the allowing and completion checks. The allowing check is `++seen <= count`; the completion check is `count <= seen`. The first is needed to stop a source reentrantly from emitting more values.

## 5. Lifecycle and timing

`take` is activated by subscription. Configuration itself does not process source values or subscribe upstream.

When the limit is reached:

1. The nth value is delivered to the downstream subscriber.
2. The take intermediate subscriber completes.
3. Downstream completion is invoked.
4. The intermediate subscriber unsubscribes and closes the source subscription.

Consequently, a synchronous source is generally prevented from continuing its loop after the nth value. Existing tests verify that a producer loop with `take(3)` observes only values 0, 1, and 2.

Completion can also occur from the source before the limit. `take` forwards the source completion directly and does not add an additional completion from itself.

Source error propagation has no special replacement:

```text
source: --a--b--#(too bad)
take(42): --a--b--#(too bad)
```

Explicit early unsubscription closes the take subscriber and the source chain, sends no completion notification, and retains values received before unsubscription.

## 6. Reentrancy

Synchronous and reentrant producers are supported. A downstream `next` callback can emit into the same source again before the outer notification's `take` handler has returned.

The counter prevents reentrant emissions beyond the limit. The existing Subject test uses `take(5)` and emits from the downstream `next` callback; after five notifications the source subscription completes.

Because `take` forwards a value before completing, downstream `next` runs before downstream `complete`. After the nth value, downstream code has already been called for that value even though no later value can arrive.

If the downstream next callback explicitly unsubscribes during the nth notification, there is no downstream completion; unsubscription wins locally. The source and any chained upstream subscriptions are closed.

## 7. Sharing and distribution

`take` does not create a subject, multicast connection, or shared subscription. It maintains one counter for each subscription.

```typescript
const source = interval(1000).pipe(take(2));

source.subscribe(...); // first subscription counts independently
source.subscribe(...); // second subscription counts independently
```

For a cold source, each subscription establishes a separate source execution and each observes at most two values. For a shared source, the source execution is shared, while this take stage can be placed before or after that sharing boundary. If an upstream source is shared and one take stage receives the shared multicast, its counter determines when that connection closes.

## 8. Observable examples

```typescript
import { of, interval, take } from 'rxjs';

of(10, 20, 30).pipe(take(2)).subscribe({
  next: value => console.log(value),
  complete: () => console.log('complete')
});
// 10
// 20
// complete

of(10, 20).pipe(take(5)).subscribe({
  next: value => console.log(value),
  complete: () => console.log('complete')
});
// 10
// 20
// complete

interval(1000).pipe(take(0)).subscribe({
  complete: () => console.log('complete')
});
// complete
// interval is not subscribed
```

## 9. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Responsibility | Cardinality limit; emit first `count` values |
| Topology | One source, one output |
| Reactive order | First-order pass-through |
| Trigger | Source `next` notifications |
| State | Subscription-local integer-like counter |
| Time | Synchronous delivery at source notification time; no scheduler |
| Ordering | Preserves source next order and timing |
| Concurrency | None introduced |
| Distribution | No added sharing; independent counters per subscription |
| Cancellation | Limit or explicit unsubscription unsubscribes upstream |
| Termination | Source completion/error, limit completion, or explicit unsubscription |
| Value behavior | Original value and original reference |

### Reactive lifetime model

- **Activation:** subscription to the result, not application of `take`.
- **Ownership:** the downstream take subscriber owns the intermediate upstream subscription and closes it at the limit.
- **Dependency:** source `next` increments the counter; source terminal notifications terminate normally.
- **Distribution:** `take` neither multicast nor coordinates independent subscriptions.
- **Cancellation:** reaching the limit or downstream unsubscription removes upstream delivery.

## 10. Implementation in RxJS 7.8.2

The public implementation in `src/internal/operators/take.ts` has two branches:

```typescript
export function take<T>(count: number): MonoTypeOperatorFunction<T> {
  return count <= 0
    ? () => EMPTY
    : operate((source, subscriber) => {
        let seen = 0;
        source.subscribe(
          createOperatorSubscriber(subscriber, (value) => {
            if (++seen <= count) {
              subscriber.next(value);
              if (count <= seen) {
                subscriber.complete();
              }
            }
          })
        );
      });
}
```

For positive counts, `operate` uses the source's lifted subscription mechanism. It creates a subscription-local `seen` counter and an `OperatorSubscriber` linked to the downstream subscriber.

No custom error or complete handler is supplied to `createOperatorSubscriber`; its inherited handlers forward source terminal notifications. The custom next handler catches a thrown exception through `OperatorSubscriber` and sends it to the destination error channel. It does not catch or transform source errors itself.

Completing the intermediate subscriber closes the destination and source chain. The source-side subscriber remains eligible to receive notifications only while it is open.

The source implementation should not be confused with a separate buffering or queue. All values are processed immediately and accepted values are forwarded directly.

## 11. Existing test coverage

The runtime suite `spec/operators/take-spec.ts` covers:

- Taking two values from a longer source and unsubscribing when the limit is reached.
- Empty and never-ending sources.
- `take(0)` and negative counts, both of which subscribe to nothing.
- `take(1)` from both one-value and many-value sources.
- Normal source completion and source error propagation.
- Explicit early unsubscription and preservation of already emitted values.
- Unsubscription-chain integrity through `mergeMap`, `take`, and another operator.
- Observer closure immediately after the nth synchronous emission.
- Reentrant Subject emissions.
- Stopping a synchronous source loop after the configured limit.
- Runtime string coercion in `take('2' as any)`.
- A skipped regression test for a known recursive synchronous upstream-error ordering limitation, explicitly tied to RxJS not fixing it until version 8.

The dtslint suite `spec-dtslint/operators/take-spec.ts` verifies:

- `of(1, 2, 3).pipe(take(7))` has type `Observable<number>`.
- `take('7')` is rejected by the type system.

These upstream tests cover normal behavior and lifecycle boundaries. The following implementation details remain boundary behavior rather than positive application examples: fractional counts, `NaN`, `Infinity`, and string coercion.

## 12. Clean Code implications

- Name count as a domain limit: `takeVisibleItems`, not merely a generic stream wrapper.
- Store or validate limits that represent business cardinality before passing them to `take`.
- Prefer `take(1)` for first-value access only when completion after the first value is the desired semantics.
- Do not rely on `take(0)` or negative values as user-facing validation; make the empty/invalid policy explicit.
- Do not rely on fractional or string counts. Declare `count: number` and enforce a non-negative integer at the application boundary.
- Place `take` carefully around shared sources: it limits each subscription's received notifications, not a single underlying multicast execution.
- Use source completion-aware handling if fewer than the requested values is meaningful. `take` cannot distinguish `source complete` from `take` completion by notification alone.

## 13. Verification and source references

- [take.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/take.ts)
- [lift.ts — operate](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [EMPTY](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/empty.ts)
- [Subscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Subscriber.ts)
- [types.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/types.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/take-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/take-spec.ts)
