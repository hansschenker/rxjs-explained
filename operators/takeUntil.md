# takeUntil — Notifier-Bounded Observable

RxJS 7.8.2

## 1. Semantic overview

- Mirrors a source Observable until a separate notifier emits its first value.
- On the notifier's first `next`, completes the output immediately and unsubscribes both the source and notifier.
- The notifier's value is not emitted by the output.
- If the notifier completes without emitting, it has no effect on the source and is disposed.
- If the notifier errors, the error becomes the output error.
- If the source completes or errors first, its terminal notification is forwarded and the notifier is unsubscribed.
- Explicit downstream unsubscription closes both source and notifier subscriptions.
- Preserves the source value type and source value reference.
- Adds no scheduling, buffering, flattening, or sharing policy.

**Mental model:** `takeUntil(notifier)` is an external completion trigger.

```text
Source:   --a------b------c------d------e--|
Notifier: -----------z----------------------|
Output:   --a------b---|
```

The value `z` is a notification, not an emitted output value. The output completes at the notifier's first notification time and not at the next source value.

## 2. Type notation

```typescript
declare function takeUntil<T>(
  notifier: ObservableInput<any>
): MonoTypeOperatorFunction<T>;
```

Teaching shape:

```text
Notifier: ObservableInput<any>
Operator: Observable<T> -> Observable<T>
```

`MonoTypeOperatorFunction<T>` means the source and result keep the same element type `T`. The notifier's element type does not become part of the result.

`ObservableInput<T>` accepts:

- `Observable<T>`
- Interoperable observables implementing `Symbol.observable`
- `PromiseLike<T>`
- `ArrayLike<T>`
- `Iterable<T>`
- `AsyncIterable<T>`
- `ReadableStreamLike<T>`

The notifier argument is declared as `ObservableInput<any>` because its emitted values are irrelevant to the result. The dtslint suite verifies that:

```typescript
of(1, 2, 3).pipe(takeUntil(of(1, 2, 3)));
// Observable<number>
```

and that a callback is rejected:

```typescript
takeUntil(value => value < 3); // Type error
```

That callback would be neither an observable nor another supported `ObservableInput`. RxJS does not use predicate semantics in `takeUntil`.

## 3. Cardinality and trigger boundaries

| Event | Output behavior |
| --- | --- |
| Source `next` before notifier first `next` | Forward source value unchanged |
| Notifier first `next` | Complete immediately; do not emit notifier value |
| Notifier subsequent `next` | Already closed or about to be closed; no additional effect |
| Notifier completes without `next` | Pass all source notifications normally |
| Notifier error | Error the output with the notifier error |
| Source completes | Forward source completion and unsubscribe notifier |
| Source error | Forward source error and unsubscribe notifier |
| Explicit downstream unsubscribe | Unsubscribe source and notifier; send no completion |

The notifier must emit for it to terminate the source. Completion alone is intentionally not a termination signal.

If the notifier has already emitted once, the output and its subscription chain are closed, so later notifier values cannot cause another notification or replace the terminal result.

## 4. Fundamental control flow

On each subscription:

```text
subscribe to notifier

On notifier next(value):
  complete output
  unsubscribe both source and notifier

On notifier complete:
  no output terminal notification
  leave source active

On notifier error(error):
  error output(error)
  unsubscribe source if subscribed

On source next(value):
  next(value)

On source complete:
  complete output
  unsubscribe notifier

On source error(error):
  error output(error)
  unsubscribe notifier

On explicit downstream unsubscribe:
  close output
  unsubscribe source and notifier
```

The actual implementation subscribes to the notifier before the source:

```typescript
innerFrom(notifier).subscribe(
  createOperatorSubscriber(subscriber, () => subscriber.complete(), noop)
);
!subscriber.closed && source.subscribe(subscriber);
```

This ordering has important synchronous implications:

- A synchronous notifier `next` closes the main subscriber. The source is never subscribed.
- A synchronous notifier `complete` does not close the main subscriber. The source is then subscribed normally.
- A synchronous notifier `error` closes the main subscriber as an error. The source is then skipped.
- An asynchronous or scheduler-driven notifier is observed while the source is active.

The runtime test suite verifies that `takeUntil(of(...))` produces no source subscription and immediate completion, while `takeUntil(EMPTY)` allows the source to subscribe and mirror normally.

## 5. Notifier input conversion

The implementation calls `innerFrom(notifier)` rather than `from(notifier)`. `innerFrom` recognizes an existing RxJS Observable first, then converts supported ObservableInput variants.

For arrays and iterables, the first emitted element is a notifier notification; that value triggers completion, and synchronous conversion stops after the subscriber closes.

For Promises:

- Resolve emits one notifier `next` and triggers output completion.
- Reject emits notifier `error` and becomes the output error.

For async iterables and readable streams, the first asynchronously delivered value triggers completion.

Invalid notifier inputs throw the standard invalid Observable type error through subscription rather than being silently ignored.

The notifier's value itself is never passed downstream.

## 6. Subscription activation and timing

`takeUntil` is declarative until subscription.

Applying `takeUntil(notifier)` creates an operator function but does not subscribe to either observable. Each subscription to the result:

1. Initializes the lifted output subscription.
2. Converts the notifier with `innerFrom`.
3. Subscribes to the notifier.
4. Subscribes to the source only if the notifier has not synchronously closed the main subscriber.

Notifier subscription precedes source subscription. This makes the notifier the external cancellation boundary even for synchronous sources.

For a source that emits synchronously during its subscription, a notifier subscribed first can either:

- Close the result before the source starts.
- Stay open while the source emits, so emitted source values pass normally.

If source subscription completes synchronously before the notifier can emit, the notifier is unsubscribed as a child of the main subscriber.

## 7. Lifecycle and ownership

`takeUntil` uses the downstream main subscriber as the shared owner:

- It passes the main subscriber directly to `source.subscribe`.
- It creates a notifier subscriber with that main subscriber as its destination.
- Both source and notifier subscriptions are therefore connected to the same parent subscription chain.

Closing the main subscriber unsubscribes its children, normally including:

- The notifier subscriber.
- The source subscriber.
- Teardown for both underlying producers.

The notifier subscriber is configured as:

```typescript
createOperatorSubscriber(
  subscriber,
  () => subscriber.complete(),
  noop
);
```

The arguments mean:

- Custom `next`: complete the main subscriber.
- Custom `complete`: `noop`, so notifier completion does not complete or error the main subscriber.
- No custom `error`: inherited notifier handling forwards an error to the main subscriber.

When notifier completion is ignored with `noop`, `takeUntil` continues mirroring the source.

`OperatorSubscriber` catches exceptions escaping its custom next or terminal handlers and forwards them to the destination. In this implementation, notifier `next` only calls `subscriber.complete()`, which safely closes the chain through Subscriber/Subscription behavior.

### Source wins vs notifier wins

If source and notifier race at the same notification instant, whichever reaches the shared main subscriber first normally wins:

- Source `complete` or `error` closes the result before a later notifier event.
- Notifier `next` or `error` closes the result before a later source event.

Synchronous scheduling and reentrancy can change exact ordering. Application code should not assume simultaneous events are delivered deterministically unless the source model gives a single ordering.

## 8. Reentrancy and synchronous producers

Notifier and source interactions can be synchronous:

- A notifier that emits in the middle of a source loop closes the source subscription.
- An upstream source or notifier that synchronously invokes reentrant notifications is observed according to the subscription and Subscriber closed flags.
- The notifier subscription is registered before source subscription, unless it synchronously closes the output.

There is no queue or serialization policy. RxJS's Subscriber closed state prevents notifications from a closed side; producers that honor `subscriber.closed` can stop their loops after `takeUntil` closes.

The synchronous notifier test demonstrates that the source `unsubscribe` subscriptions array remains empty. The notifier already emitted before source subscription, so no source subscription exists to close.

## 9. Sharing and distribution

`takeUntil` does not share or multicast either side:

- Each result subscription subscribes to its notifier.
- Each result subscription subscribes to its source unless the notifier closes it synchronously.
- Each subscription owns independent subscription teardown and independent notifier/source execution according to the source's cold/hot behavior.

If the source and notifier are cold, each takeUntil subscription creates separate source and notifier executions. If they are hot or shared, each subscription observes the same underlying multicast as applicable.

Sharing boundaries should be placed explicitly:

- A `share()` on the source causes source producers to be shared, while separate takeUntil notifier subscriptions remain independent.
- A shared notifier emits to each takeUntil subscriber only through the notifier's own sharing policy.
- `takeUntil` itself never introduces or removes sharing.

## 10. Observable examples

```typescript
import { interval, Subject, takeUntil, type Observable } from 'rxjs';

const stop$ = new Subject<void>();

const ticks$: Observable<number> = interval(1000).pipe(
  takeUntil(stop$)
);

const subscription = ticks$.subscribe({
  next: value => console.log('tick', value),
  complete: () => console.log('stopped')
});

stop$.next();
// stopped
subscription.closed; // true

ticks$.subscribe({
  complete: () => console.log('another subscription stopped'),
  next: value => console.log(value)
});
// The interval is re-subscribed for this connection.
```

A completion-only notifier does not stop:

```typescript
import { interval, takeUntil, EMPTY } from 'rxjs';

interval(1000).pipe(takeUntil(EMPTY)).subscribe({
  next: value => console.log(value),
  complete: () => console.log('source complete')
});
```

`EMPTY` completes before the source starts, but its completion is ignored, so the interval remains active until it completes or an explicit notification closes it.

A synchronous notifier closes before source subscription:

```typescript
import { NEVER, of, takeUntil } from 'rxjs';

const output = NEVER.pipe(takeUntil(of('stop')));
output.subscribe({
  next: () => console.log('not emitted'),
  complete: () => console.log('complete')
});
// complete
// NEVER is not subscribed
```

## 11. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Responsibility | Pass source values until external notifier first emits |
| Topology | One source plus one notifier to one output |
| Reactive order | First-order pass-through for source; notifier never contributes values |
| Trigger | Source notifications and notifier terminal/next notifications |
| Configuration | One `ObservableInput<any>` notifier |
| Cardinality | One source value per source `next` before termination |
| State | No explicit operator state; shared closed state of main subscription |
| Time | No scheduler; delivery follows source/notifier notification timing |
| Ordering | Source values preserve source order |
| Concurrency | Both subscriptions are active in parallel |
| Distribution | No added sharing |
| Cancellation | Notifier next, source terminal, or explicit unsubscribe closes ownership |
| Termination | Notifier next (complete), notifier error, source terminal, explicit unsubscribe |
| Value behavior | Source value and reference are preserved |

### Reactive lifetime model

- **Activation:** subscribing to the result activates notifier and possibly source subscriptions.
- **Ownership:** the downstream main subscriber owns the notifier and source subscriptions.
- **Dependency:** notifier `next` drives external completion; notifier `error` drives external error; source terminal signals drive normal termination.
- **Distribution:** no implicit share policy.
- **Cancellation:** first notifier `next`, notifier/source terminal, or explicit unsubscription closes the result and corresponding subscriptions.

## 12. Implementation in RxJS 7.8.2

The public implementation in `src/internal/operators/takeUntil.ts` is:

```typescript
export function takeUntil<T>(
  notifier: ObservableInput<any>
): MonoTypeOperatorFunction<T> {
  return operate((source, subscriber) => {
    innerFrom(notifier).subscribe(
      createOperatorSubscriber(
        subscriber,
        () => subscriber.complete(),
        noop
      )
    );
    !subscriber.closed && source.subscribe(subscriber);
  });
}
```

The notifier subscriber is an `OperatorSubscriber`:

- Its custom `next` handler completes the main subscriber.
- Its custom `complete` handler is `noop`, intentionally preserving source mirroring.
- It has no custom `error`, so `Subscriber._error` forwards notifier error to the main destination.

The source is subscribed directly with the main subscriber. Therefore source next/error/complete use inherited Subscriber behavior and forward normally.

`operate` creates the operator on the source's lift mechanism. At initialization it catches synchronous exceptions and sends them through `subscriber.error`.

The key dependency paths are:

- `innerFrom.ts` converts the notifier input.
- `lift.ts` provides subscription activation and lift validation.
- `OperatorSubscriber.ts` wraps notifier notifications and catches escaping callback exceptions.
- `Subscriber.ts` provides terminal notification behavior and parent/child subscription teardown.
- `Subscription.ts` performs chained unsubscription and teardown.

## 13. Existing test coverage

The runtime suite `spec/operators/takeUntil-spec.ts` covers:

- Notifier emission terminates the source and completes the output.
- Notifier error becomes an output error.
- Notifier completion without emission leaves the source active.
- Notifier never emits or completes while the source completes normally.
- Synchronous notifier emission prevents source subscription.
- Synchronous notifier completion still permits source subscription.
- Explicit early downstream unsubscription.
- Notifier emission before source emits.
- Source error before notifier emission.
- Immediate source throw.
- Disposal of the source when notifier emits.
- Disposal of the notifier when source completes.
- Unsubscription-chain integrity through `mergeMap`, `takeUntil`, and another operator.
- Source and notifier both active without completing.
- Source error racing against notifier.

The dtslint suite `spec-dtslint/operators/takeUntil-spec.ts` covers:

- `takeUntil(of(...))` preserves `Observable<number>`.
- A predicate callback is rejected as a notifier.

The upstream tests also establish `ObservableInput` behavior as the implementation uses `innerFrom`, although the suite primarily exercises Observable notifiers, `of`, and `EMPTY`.

## 14. Clean Code implications

- Name the notifier by the event that stops work, such as `stop$`, `destroy$`, `cancelLoad$`, or `firstUserAction$`.
- Name the source by what continues to flow, not by the operator.
- Use `takeUntil` for external completion; use `takeWhile` for value-based completion and `takeUntil` for a separate trigger.
- Use notifier completion carefully: completion alone does not stop. Use notifier `next` for explicit termination.
- Prefer an empty `Subject` or a concrete trigger event if notifier element values are semantically irrelevant.
- Place sharing explicitly for hot/cold source and notifier lifecycles.
- Unsubscribe with `takeUntil(destroy$)` for lifecycle cleanup, but keep notifier ownership explicit and avoid subscribing to the same destroy Subject after it has already completed or emitted.
- In application code, ensure source and notifier teardown is idempotent. RxJS closes both through subscription ownership.

## 15. Verification and source references

- [takeUntil.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/takeUntil.ts)
- [lift.ts — operate](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [innerFrom.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/innerFrom.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Subscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Subscriber.ts)
- [types.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/types.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/takeUntil-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/takeUntil-spec.ts)
