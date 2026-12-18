# takeWhile — Predicate-Bounded Prefix

RxJS 7.8.2

## 1. Semantic overview

- Mirrors source values while a predicate accepts each value.
- Evaluates the predicate once for every source `next`, with the source value and a zero-based, subscription-local index.
- Emits accepted values unchanged.
- Completes as soon as the predicate returns a falsy value.
- Optionally includes the first rejected value in the output before completing.
- Propagates source completion and source error unchanged.
- Propagates an exception thrown by the predicate as a downstream error.
- Adds no scheduler, buffering, flattening, or sharing policy.

**Mental model:** `takeWhile` emits the prefix of the source for which the predicate remains true.

```text
predicate: value => value < 4

Source:  --2------3------4------5--|
take:    --2------3--|
```

With `{ inclusive: true }` expressed by the positional `true` argument:

```text
takeWhile(value => value < 4, true)

Source:  --2------3------4------5--|
Output:  --2------3------4|
```

The accepted-value type is unchanged by ordinary predicates. A type guard predicate can narrow the output element type to the guarded subtype.

## 2. Type notation

```typescript
declare function takeWhile<T>(
  predicate: (value: T, index: number) => boolean,
  inclusive?: boolean
): MonoTypeOperatorFunction<T>;
```

Teaching shape:

```text
Predicate:  (T, number) -> Boolean
Operator:   Observable<T> -> Observable<T>
```

The predicate receives the original value and a zero-based index. The index is local to one subscription and begins at `0`.

The implementation accepts any JavaScript truthy or falsy return value despite the public predicate overload being boolean-oriented. A truthy object, for example, passes the value; a `null` or `0` rejects it. Runtime tests cover truthy objects and `null`. Application code should return `boolean` explicitly for clear and portable behavior.

The complete overload set includes:

```typescript
takeWhile<T>(
  predicate: BooleanConstructor,
  inclusive: true
): MonoTypeOperatorFunction<T>;

takeWhile<T>(
  predicate: BooleanConstructor,
  inclusive: false
): OperatorFunction<T, TruthyTypesOf<T>>;

takeWhile<T>(
  predicate: BooleanConstructor
): OperatorFunction<T, TruthyTypesOf<T>>;

takeWhile<T, S extends T>(
  predicate: (value: T, index: number) => value is S
): OperatorFunction<T, S>;

takeWhile<T, S extends T>(
  predicate: (value: T, index: number) => value is S,
  inclusive: false
): OperatorFunction<T, S>;

takeWhile<T>(
  predicate: (value: T, index: number) => boolean,
  inclusive?: boolean
): MonoTypeOperatorFunction<T>;
```

`MonoTypeOperatorFunction<T>` preserves `T`. `OperatorFunction<T, S>` narrows the output to `S`.

### Boolean constructor typing

When `Boolean` is passed as the predicate, RxJS treats it as a truthiness filter:

- Without `inclusive`, the output contains only truthy elements.
- With `inclusive: false`, the output uses `TruthyTypesOf<T>`.
- With `inclusive: true`, a value that becomes falsy is also emitted, so the output remains `T`.

For example:

```typescript
of(false as const, 0 as const, '', null, undefined)
  .pipe(takeWhile(Boolean));
// Observable<never>

of(false as const, 0 as const, '', 'hi', null, undefined)
  .pipe(takeWhile(Boolean, true));
// Observable<false | "" | 0 | "hi" | null | undefined>
```

The second example is `T`, while the first has no value that can pass the Boolean predicate. With an ordinary predicate, even a literal `false as const` return does not always narrow the output type: the runtime suite and dtslint suite intentionally preserve `Observable<T>` for `takeWhile(() => false as const)` because the predicate is a general callback, not a type guard.

### Type guards

A user-defined type guard narrows accepted values:

```typescript
declare const xs: Observable<string | number>;

const isString = (value: string | number): value is string =>
  typeof value === 'string';

xs.pipe(takeWhile(isString));
// Observable<string>
```

A regular boolean predicate does not narrow:

```typescript
xs.pipe(takeWhile(value => typeof value === 'number'));
// Observable<string | number>
```

The guard overload also accepts the optional `false` argument:

```typescript
takeWhile(isString, false); // Observable<string>
```

The overload set does not provide an inclusive type guard overload in 7.8.2. Passing `true` with a type guard falls back to the ordinary predicate overload and preserves `T`.

## 3. Cardinality and stopping boundary

| Source event or predicate result | Output behavior |
| --- | --- |
| Predicate truthy | Emit the source value |
| Predicate falsy, inclusive false | Emit nothing for this value, then complete |
| Predicate falsy, inclusive true | Emit this rejected value, then complete |
| Predicate truthy for every value, source completes | Forward source completion |
| Predicate always truthy, source never completes | Remain subscribed and open |
| Empty source | Forward source completion with no values |
| Source error | Forward the source error unchanged |
| Predicate throws | Replace downstream flow with the thrown value as an error |
| Explicit unsubscription | Close output and unsubscribe upstream; no completion |

The predicate is not run for source completion or source error. It is run once for each source `next` that reaches the operator while the subscriber remains active.

If the predicate has user effects, calling `takeWhile` itself does not execute them. The predicate runs only after subscription and per source notification.

## 4. Fundamental control flow

For each subscription:

```text
index := 0

On source next(value):
  result := predicate(value, index)
  index := index + 1

  if result OR inclusive:
    next(value)

  if !result:
    complete()

On source complete:
  complete()

On source error(error):
  error(error)

On explicit unsubscribe:
  close; unsubscribe source
```

The actual implementation evaluates the predicate and increments the index by using:

```typescript
const result = predicate(value, index++);
```

The increment occurs as part of retrieving the argument before the predicate call. Thus, a predicate may observe index `i` and reentrant code observes the next index `i + 1`.

The runtime rules are JavaScript truthiness:

```typescript
if (result || inclusive) subscriber.next(value);
if (!result) subscriber.complete();
```

Therefore:

- `result = 1`, `{}`, or `'yes'` is accepted.
- `result = 0`, `-0`, `0n`, `''`, `NaN`, `null`, `undefined`, or `false` rejects.
- Inclusive mode emits the rejected value, but never delays completion; later values are not observed.

## 5. Inclusive behavior

`inclusive` defaults to `false`.

When it is `false`, the first rejected value is not forwarded:

```text
accepted values: 1, 2
rejected value:  3
output:          1, 2, complete
```

When it is `true`, the rejected value is forwarded first:

```text
accepted values: 1, 2
rejected value:  3
output:          1, 2, 3, complete
```

The inclusive value is still the trigger for termination. There is no possibility that a later source value will be delivered after this value.

## 6. Reentrancy and synchronous producers

The predicate and downstream `next` callbacks can execute synchronously. `takeWhile` does not serialize or introduce a scheduler for reentrant emissions.

When a source producer synchronously loops and the predicate eventually becomes false, the source subscriber is closed by downstream completion and the loop normally sees `subscriber.closed` and stops.

The runtime test constructs an `Observable<number>` that loops while `subscriber.closed` is false and uses:

```typescript
takeWhile(value => value < 2)
```

Its side effects stop after values `0`, `1`, and `2`, because `2` rejects the predicate and triggers completion. The source loop does not emit later values.

Reentrant source emissions count against the subscription-local index. The increment happens before predicate evaluation, and completion closes the intermediate subscriber.

Predicate exceptions are caught by `OperatorSubscriber`. They become a downstream error and close the takeWhile subscriber; the existing test verifies the source error trace rather than the original source completing.

## 7. Lifecycle and unsubscription

`takeWhile` is activated at subscription. Applying `.pipe(takeWhile(predicate))` does not subscribe or evaluate the predicate.

### On subscription

1. Create a new subscription-local index at `0`.
2. Lift the source Observable and create an intermediate `OperatorSubscriber`.
3. Subscribe the intermediate subscriber upstream.
4. Wait for source notifications.

### At a falsy predicate

1. Optionally deliver the rejected value.
2. Call `subscriber.complete()`.
3. Completion closes the output and intermediate subscriber.
4. The source subscription is unsubscribed, normally stopping later synchronous or future emissions.

There is no separate `takeWhile` on-complete callback; source completion and predicate-triggered completion follow the same downstream Subscriber completion path.

### Explicit unsubscription

An explicit downstream unsubscribe closes the takeWhile subscription and source chain. No `complete` notification is sent. The source's teardown is still owned and canceled through the subscription chain.

The runtime suite verifies both direct unsubscription and preservation of the unsubscription chain through an upstream `mergeMap`, `takeWhile`, and downstream `mergeMap`.

## 8. Sharing and distribution

`takeWhile` has no multicast behavior. It neither shares a cold source nor changes an existing shared source.

Each subscription has:

- A separate zero-based `index`.
- A separate execution of the predicate.
- A separate intermediate subscription.

Before a sharing boundary, two subscribers to a cold source receive separate predicate executions. After a sharing boundary, one source execution can fan out to multiple takeWhile stages; each stage evaluates the predicate independently with its own index.

If the predicate has external mutable state, state is shared only because the callback closes over that state, not because of `takeWhile` itself.

## 9. Observable examples

```typescript
import { of, takeWhile } from 'rxjs';

of(1, 2, 3, 4).pipe(
  takeWhile(value => value < 4)
).subscribe({
  next: value => console.log(value),
  complete: () => console.log('complete')
});
// 1
// 2
// 3
// complete

of(1, 2, 3, 4).pipe(
  takeWhile(value => value < 4, true)
).subscribe({
  next: value => console.log(value),
  complete: () => console.log('complete')
});
// 1
// 2
// 3
// 4
// complete

of(1, 2, 3).pipe(
  takeWhile((value, index) => index < 2)
).subscribe(value => console.log(value));
// 1
// 2
```

The plain example stops after value `3`; the inclusive example stops after value `4`; in both cases later values are not requested or delivered.

## 10. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Responsibility | Emit the accepted prefix and stop at the first rejection |
| Topology | One source to one output |
| Reactive order | First-order pass-through |
| Trigger | Source `next` only |
| Configuration | Predicate plus optional inclusive flag |
| Cardinality | Zero or one original value per source `next`; zero after rejection |
| State | Subscription-local predicate index and no emitted-value history |
| Sensitivity | Source value and zero-based source emission index |
| Time | Predicate and forwarding execute synchronously at notification time |
| Ordering | Preserves source order among accepted values |
| Concurrency | No concurrency or inner-subscription policy |
| Distribution | No added sharing |
| Cancellation | Predicate rejection or explicit unsubscription closes upstream |
| Termination | Rejection, source completion/error, predicate exception, or unsubscription |
| Value behavior | Accepted and inclusive values retain their original reference |

### Reactive lifetime model

- **Activation:** predicate and index are allocated for each subscription.
- **Ownership:** the downstream takeWhile subscriber owns an intermediate source subscription and unsubscribes it on rejection or explicit closure.
- **Dependency:** source `next` values drive predicate evaluation and potential output delivery.
- **Distribution:** no multicast policy is introduced.
- **Cancellation:** the first falsy result cancels further upstream next delivery after optional inclusive forwarding.

## 11. Implementation in RxJS 7.8.2

The implementation is in `src/internal/operators/takeWhile.ts`:

```typescript
export function takeWhile<T>(
  predicate: (value: T, index: number) => boolean,
  inclusive = false
): MonoTypeOperatorFunction<T> {
  return operate((source, subscriber) => {
    let index = 0;
    source.subscribe(
      createOperatorSubscriber(subscriber, (value) => {
        const result = predicate(value, index++);
        (result || inclusive) && subscriber.next(value);
        !result && subscriber.complete();
      })
    );
  });
}
```

The public function is overloaded to provide type guards and Boolean constructor narrowing, but the runtime implementation is one operator function.

`operate` returns an `OperatorFunction` and uses the source's lift mechanism. It throws a `TypeError` if applied to a source with no lift function. Normal RxJS `Observable` sources have that mechanism.

At subscription, `operate` runs the initialization closure and creates the subscription-local `index`. The source is subscribed through `createOperatorSubscriber`.

`createOperatorSubscriber` wraps the downstream subscriber and its custom next handler. If `predicate(...)` throws, `OperatorSubscriber` catches the exception and sends it to `destination.error(err)`. The source and intermediate chain are then closed by normal Subscriber/Subscription teardown.

No custom error or complete handlers are supplied. Therefore a source error or completion is handled by inherited Subscriber behavior and forwarded downstream. The `complete()` call used for rejection is the intermediate subscriber's complete path, not a source completion call.

## 12. Existing test coverage

The runtime suite `spec/operators/takeWhile-spec.ts` covers:

- Emitting only values before the first false predicate.
- Predicate functions that always return `true`.
- Truthy runtime values such as an object.
- `false` and falsy runtime values such as `null`.
- Skipping the first rejected value by default.
- Inclusive emission of the rejected value.
- Predicate index arguments.
- Empty and never-ending sources.
- Source completion after matching values.
- Source errors from hot and cold sources.
- Predicate exceptions.
- Explicit early unsubscription.
- Unsubscription-chain integrity through `mergeMap` on both sides.
- Runtime type-guard behavior for interfaces, classes, structural objects, and primitive unions.
- Synchronous source loops that stop after the predicate rejects.

The dtslint suite `spec-dtslint/operators/takeWhile-spec.ts` covers:

- Literal type guards narrowing emitted values.
- Guard narrowing with `inclusive: false`.
- Ordinary predicates preserving the original observable type.
- Ordinary predicates with `inclusive: true`.
- Boolean constructor truthiness narrowing.
- Boolean constructor inclusive narrowing.
- Predicates that always return `false as const`.
- A predicate returning `any`.

The existing tests establish normal and exceptional behavior. They do not replace runtime integer or predicate validation because `takeWhile` has neither.

## 13. Clean Code implications

- Name the predicate as a condition, such as `isWithinPriceRange`, rather than `predicate`.
- Keep predicates pure unless the index or external state is intentionally part of the domain rule.
- Prefer explicit boolean return values instead of relying on JS truthy/falsy coercion.
- Use a type guard when the downstream domain genuinely narrows the source type.
- Use `inclusive: true` only when the terminating value itself is meaningful to downstream subscribers.
- Keep index-dependent predicates easy to understand; the index is a zero-based count of source values reaching `takeWhile`, not wall-clock time.
- Do not place asynchronous work inside the predicate. It does not await it or flatten its result.
- Place sharing before or after `takeWhile` deliberately, because each subscription evaluates the predicate independently.
- Validate that downstream code has no reason to distinguish source completion from predicate-triggered completion unless the application needs an upstream-aware protocol.

## 14. Verification and source references

- [takeWhile.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/takeWhile.ts)
- [lift.ts — operate](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Subscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Subscriber.ts)
- [types.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/types.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/takeWhile-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/takeWhile-spec.ts)
