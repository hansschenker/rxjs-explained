# tap — Side-Effect Execution

RxJS 7.8.2 | Preparation for CC-02 — Semantic Naming in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code/blob/main/ROADMAP.md).

## 1. Semantic overview

- Provides designated hooks for side effects at source notifications and subscription lifecycle events.
- Ordinarily forwards the original next value after the corresponding effect runs.
- Preserves the emitted value type and object reference; callback return values are ignored.
- Supports next, error, complete, subscribe, unsubscribe and finalize hooks through a partial TapObserver.
- Introduces no scheduler, buffering, filtering, flattening or intentional reordering.
- Runs configured effects when the relevant event occurs, not when tap is configured.
- Executes its hooks per connection to the operator, with no new sharing policy.
- Converts a synchronous exception escaping a next/error/complete hook into a downstream error while delivery remains active.
- Runs the subscribe hook before connecting upstream; a failure there errors downstream before tap registers its own lifecycle hooks.
- Distinguishes source terminal notifications from unsubscription without a source terminal notification.
- Runs the unsubscribe hook before the finalize hook on the latter path; finalization is normally once per established subscription.
- Does not await asynchronous effects or automatically own resources started inside effects.
- Returns an identity function on its no-handler fast path; separate positional error/complete callbacks are deprecated.

## 2. Fundamental mental model

**tap executes effects while passing source notifications through the workflow.**

```text
Source: --10------20------30--|
          │       │       │
tap:    log(10) log(20) log(30)  (effects)
          │       │       │
Sink:   --10------20------30--|
```

The effect is a separate responsibility from value transformation or selection. There is no deliberate change in notification timing, although the work performed by the callback can take time. A callback can also mutate a reference, cause reentrancy, cancel the subscription or throw, so tap is not a pure identity operator for all observations.

## 3. Succinct type notation (Cω)

```text
Next effect:     A → void
Operator:        A* → A*
Configuration:  (A → void) → (A* → A*)
```

A* denotes Observable<A>. The configuration above models the next-only overload; the full observer form also includes terminal and lifecycle hooks.

```typescript
declare function tap<A>(
  observerOrNext?: Partial<TapObserver<A>> | ((value: A) => void)
): MonoTypeOperatorFunction<A>;

type Effect<A> = (value: A) => void;
```

The emitted type remains A; callback return types do not determine it. TypeScript's contextual void return type permits functions with a return value, including async functions, but RxJS ignores that result. A Promise returned by an async hook is not awaited and its rejected settlement is not automatically delivered through the tap error channel. Choose an explicit higher-order execution policy if asynchronous work must be coordinated, awaited or cancelled.

The partial observer form supports six callbacks: next, error, complete, subscribe, unsubscribe and finalize. None is mandatory. The older positional next/error/complete overload is deprecated, while tap(nextFunction) remains supported.

## 4. Six effect triggers

| Hook | Trigger | Timing relative to local forwarding |
| --- | --- | --- |
| subscribe | Activation of the tap stage | Before the upstream subscription is made |
| next(value) | Source next | Before passing the original value downstream |
| error(err) | Source error | Before forwarding the source error |
| complete | Source completion | Before forwarding completion |
| unsubscribe | Tap's established subscription closes without processing a source terminal notification | During teardown, before its finalize hook |
| finalize | Tap's intermediate subscription is finalized | After base unsubscription returns, following unsubscribe hook if applicable |

For ordinary successful hooks and teardown:

```text
Source completes:       subscribe → next* → complete → finalize
Source errors:          subscribe → next* → error → finalize
External cancellation:  subscribe → next* → unsubscribe → finalize
Next effect throws:     subscribe → next(throws) → unsubscribe → finalize
```

These traces show the tap hooks, not the complete order of all upstream teardown functions and downstream hooks. In particular, a synchronous source can return its teardown only after terminal delivery, so not all upstream teardown work is necessarily registered by the time the tap finalizer executes.

## 5. Behavioral examples and boundaries

| Input or event | Configured effect | Usual downstream result |
| --- | --- | --- |
| 10, 20, 30 | log each number | 10, 20, 30 |
| Object value | log the value | Same object reference |
| Object value | mutate a property | Same object reference, now potentially mutated |
| Source completes | complete hook returns | Forward completion |
| Source errors | error hook returns | Forward original error |
| Next effect throws | throw failure | Error with failure; triggering value is not forwarded |
| Error effect throws | throw other failure | Replacement downstream error |
| Complete effect throws | throw failure | Error instead of completion |
| Manual unsubscribe | unsubscribe and finalize hooks | No completion notification |
| No handler | tap() | Identity function: exact input Observable returned |

### Subtle but important 7.8.2 lifecycle distinctions

The implementation maintains a boolean named isUnsub, initialized true for each established tap subscription. It is set false *only when the intermediate subscriber processes a source complete or error*, before invoking the respective hook.

- A synchronous next hook exception is caught by OperatorSubscriber and sent directly to the downstream destination.error. The tap error hook is not entered by that path. Downstream termination closes the tap subscriber while isUnsub is still true, so the unsubscribe hook normally runs, followed by finalize.
- A synchronous subscribe hook exception happens before the intermediate subscriber and its finalizer are installed. operate catches it and errors downstream. That tap instance does not call its own error, unsubscribe or finalize hooks, and does not connect to the source.
- An error or complete hook that throws has already set isUnsub false; the thrown value becomes the downstream error, without the tap unsubscribe hook, and normal finalization still follows.
- A teardown hook failure is not simply a source error. The finalization code invokes unsubscribe and finalize sequentially without a try/finally around them. If unsubscribe throws, finalize is skipped. If base unsubscription throws (for instance an upstream teardown fails), the operator's onFinalize may not be reached. Explicit parent unsubscription can aggregate teardown errors as UnsubscriptionError; terminal/error paths and already closed subscribers may report failures differently.
- Repeated unsubscription does not repeat established finalization. These ordinary lifecycle guarantees assume successful earlier teardown and hook calls.
- A downstream take(1) often closes an upstream tap through unsubscription while completing its own downstream. The same tap after take(1) instead sees a completion notification. Thus the classification is local to its position in the workflow rather than the ultimate end user's reason for termination.

## 6. Semantic distinction

| Operator | Primary sequence responsibility | User function | Ordinary result |
| --- | --- | --- | --- |
| map | Value transformation | Projection: A → B | New projected value |
| filter | Value selection | Predicate: A → Boolean | Original value or nothing |
| tap | Side-effect execution | Effect: A → void | Original value |
| finalize | Finalization effect | () → void | Original notification sequence; effect on finalization |

map and filter can technically execute effects inside user functions, but placing observation and effects in tap makes the intention explicit and permits pure projections and predicates wherever possible. tap({ finalize }) and finalize(callback) express the same ordinary finalization intent; their implementations and exceptional or relative teardown ordering need not be identical.

The three same-type forms have different semantics: an endomorphism (A* → A*) preserves the type, not necessarily the behavior. A tap configured with effects is not observationally interchangeable with identity when effects are part of the observations.

## 7. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Responsibility | Sequence: effectful notification pass-through; lifecycle observation is a secondary responsibility |
| Topology | One source → one output; possible user-defined external effects |
| Reactive order | First-order effect hook, can observe higher-order values without flattening |
| Trigger | Source next/error/complete and subscription lifecycle events |
| Configuration | Partial TapObserver or next effect; deprecated positional callbacks |
| Cardinality | One unchanged next per successfully handled input while active |
| Internal state | Subscription-local isUnsub flag on the active observer path |
| Sensitivity | Notification and lifecycle events; no intrinsic clock sensitivity |
| Time | Synchronous hook invocation at its trigger; no scheduler added |
| Concurrency | None introduced; returned asynchronous work is not joined |
| Distribution | No new sharing; runs relative to the sharing boundary |
| Cancellation | Downstream closes the owned upstream connection |
| Termination | Source terminal signals, notification hook errors or external unsubscription |
| Effects | User-supplied effects; mutation, thrown errors and resource creation are possible |

### Reactive Lifetime Model

- Activation: configuration is declarative, activation starts at subscription. The subscribe hook runs before the operator connects to the source.
- Ownership: the downstream Subscriber owns the intermediate OperatorSubscriber. tap does not automatically own an asynchronous operation merely because an effect launched it; its return is ignored.
- Dependency: source notifications drive effects and ordinarily forward; synchronous hook exceptions can cause terminal error; external closure activates cleanup as described.
- Distribution: before sharing, one upstream tap connection can execute an effect once for multiple consumers; after sharing, separate tap connections execute the effect separately.

### Behavior as State Transition + Action Policy

```text
On connection:
  invoke subscribe hook
  if successful:
    isUnsub := true
    install intermediate subscriber and connect upstream

While active:
  On next(value):
    run next effect
    if success and destination remains active: next(value)
    if failure: destination.error(thrownValue)
  On source error(e):
    isUnsub := false
    run error effect
    forward error(e), or replacement error if effect throws
  On source complete:
    isUnsub := false
    run complete effect
    forward complete, or error if effect throws

On established intermediate subscriber finalization:
  if base teardown succeeds:
    if isUnsub: run unsubscribe hook
    if previous hook succeeds: run finalize hook
```

If tap has no configured observer or next/terminal handlers and takes the identity path, none of this intermediate state or hook machinery is installed. An empty object is truthy and therefore takes the active operator path.

## 8. Verification examples

```typescript
import { of, map, filter, tap, take, type Observable } from 'rxjs';

type Product = { name: string; inStock: boolean; unitPrice: number };

const products$: Observable<Product> = of(
  { name: 'Notebook', inStock: true, unitPrice: 10 },
  { name: 'Pencil', inStock: false, unitPrice: 2 },
  { name: 'Pen', inStock: true, unitPrice: 3 }
);

const isInStock = (product: Product): boolean => product.inStock;
const selectUnitPrice = (product: Product): number => product.unitPrice;
const logUnitPrice = (unitPrice: number): void => {
  console.log('available unit price:', unitPrice);
};

const availableUnitPrices$: Observable<number> = products$.pipe(
  filter(isInStock),
  map(selectUnitPrice),
  tap(logUnitPrice)
);

availableUnitPrices$.subscribe();
// available unit price: 10
// available unit price: 3

const trace: string[] = [];
of(1, 2).pipe(
  tap({
    subscribe: () => trace.push('subscribe'),
    next: value => trace.push('next ' + value),
    error: () => trace.push('tap error'),
    complete: () => trace.push('tap complete'),
    unsubscribe: () => trace.push('tap unsubscribe'),
    finalize: () => trace.push('tap finalize')
  }),
  take(1)
).subscribe({
  next: value => trace.push('sink next ' + value),
  complete: () => trace.push('sink complete')
});
// trace:
// subscribe, next 1, sink next 1, sink complete, tap unsubscribe, tap finalize

const failedEffects: string[] = [];
of(1, 2).pipe(
  tap({
    next: () => { throw new Error('Effect failed'); },
    error: () => failedEffects.push('tap error'),
    unsubscribe: () => failedEffects.push('tap unsubscribe'),
    finalize: () => failedEffects.push('tap finalize')
  })
).subscribe({
  error: () => failedEffects.push('sink error')
});
// failedEffects: sink error, tap unsubscribe, tap finalize

const failedActivation: string[] = [];
of(1).pipe(
  tap({
    subscribe: () => { throw new Error('Activation failed'); },
    error: () => failedActivation.push('tap error'),
    unsubscribe: () => failedActivation.push('tap unsubscribe'),
    finalize: () => failedActivation.push('tap finalize')
  })
).subscribe({
  error: () => failedActivation.push('sink error')
});
// failedActivation: sink error
```

## 9. Implementation in RxJS 7.8.2

The public factory normalizes the deprecated positional callbacks into an observer-like object. If that result is falsy, it returns identity directly (no lift, no extra Subscriber). Otherwise the real implementation uses operate from util/lift.ts and createOperatorSubscriber. The key sequence is:

1. Lift the source and activate tap at subscription.
2. Invoke the subscribe hook.
3. Initialize isUnsub to true.
4. Subscribe upstream with an intermediate OperatorSubscriber whose next, complete, error and finalize hooks implement the state/behavior described above.
5. In terminal handlers set isUnsub false before calling the respective hooks and forwarding the source terminal notification.
6. In onFinalize, invoke unsubscribe if isUnsub, then invoke finalize.

The intermediate Subscriber is linked to the downstream Subscriber. Its custom notification handlers catch synchronous errors; OperatorSubscriber.unsubscribe invokes its onFinalize only after base unsubscribe returns and only on the first close.

The uploaded Copilot report describes a direct new Observable wrapper, operate({ destination, next, ... }) and Subscribe overrides that do not match the release. The corrected analysis uses the version-pinned lift/createOperatorSubscriber mechanism. The provenance of the alternate local implementation is not established.

## 10. Clean Code implications — CC-02

| Responsibility | Name pattern | Example |
| --- | --- | --- |
| Projection (map) | Domain transformation verb | selectUnitPrice |
| Predicate (filter) | Decision/question | isInStock |
| Effect (tap) | Effect verb + target | logUnitPrice |
| Lifecycle effect (tap) | Resource/lifetime action | markRequestStarted, recordDisconnect |

Name the Observable for what flows through it (availableUnitPrices$). Name the functions by their business intention and put them into operators whose responsibility matches their behavior.

Prefer pure predicates and projections; name external effects explicitly. If an effect launches async work that must be awaited or cancelled, use a suitable higher-order execution policy rather than treating tap as asynchronous orchestration. Keep sharing placement explicit to avoid unintentionally duplicating effects. Clean Code refactoring must preserve hook order, local terminal state, pass-through value reference, ignored callback results, closure ownership and error behavior, or document intentional incompatibilities.

## 11. Verification and source references

Initial analysis: GitHub Copilot CLI, supplied by Hans Schenker. Semantic enrichment and independent source review: ChatGPT.

The release implementation, lifecycle helpers and original runtime/type test specifications were inspected. The examples and original tests have not been executed in this session. In particular, the exceptional lifecycle cases above are source-derived observations and candidates for dedicated equivalence tests.

- [tap.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/tap.ts)
- [lift.ts — operate](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Subscription.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Subscription.ts)
- [finalize.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/finalize.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/tap-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/tap-spec.ts)

---

[map — Value Transformation](map.md) | [filter — Value Selection](filter.md) | [Back to RxJS Explained](../README.md)
