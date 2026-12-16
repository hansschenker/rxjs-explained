# map — Value Transformation

RxJS 7.8.2 | Preparation for CC-02 — Semantic Naming, in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code/blob/main/ROADMAP.md).

## 1. Semantic overview

- Transforms each incoming source value using a supplied projection function.
- Produces one projected value per successfully processed source value while the subscription remains active.
- May preserve or change the emitted value type.
- Supplies the projection with the value and its zero-based, subscription-local source emission index.
- Emits the complete return value, including an Observable, Promise or array; it never automatically flattens nested values.
- Introduces no scheduler, buffering, filtering, deduplication or deliberate reordering.
- Subscribes to the source when the resulting Observable is subscribed to, not when the operator is configured.
- Creates an independent index for each subscription; the supplied function itself can still capture shared external state.
- Forwards source completion and error without applying the projection to terminal notifications.
- Turns a synchronously thrown projection exception into a downstream error and closes the associated subscription.
- Unsubscription closes the operator's source-side subscription; it does not itself emit completion or guarantee cancellation of independently owned producers.
- Supports a deprecated optional projection context (`thisArg`); prefer a closure.

## 2. Fundamental mental model

**map changes the contents of the packages flowing through an Observable, not the stream's ordinary delivery policy.**

In functional-programming terms, map lifts a value transformation into an Observable transformation. RxJS determines when the projection runs and transports its result; the user defines what the projection means.

```text
Source:  --2-----4-----6---|
           │     │     │
map(n => n * 10)
           │     │     │
Sink:    --20----40----60--|
```

The matching horizontal positions express the absence of additional scheduling or buffering; they are not a guarantee of zero computation latency in real time.

## 3. Succinct type notation (Cω)

```text
Projection:   (A, number) → B
Operator:     A* → B*
Configuration: ((A, number) → B) → (A* → B*)
```

Here `A*` means Observable<A>. In the ordinary unary, pure projection case the configuration simplifies to `(A → B) → (A* → B*)`.

```typescript
// Public signature without the deprecated thisArg overload.
declare function map<A, B>(
  project: (value: A, index: number) => B
): OperatorFunction<A, B>;

// Equivalent teaching shape of OperatorFunction:
type TransformStream<A, B> = (source: Observable<A>) => Observable<B>;
```

A second overload accepts a projection with an explicit `this` type and a matching `thisArg`. A normal function can use that context; an arrow function retains its lexical `this`. Changing the context can change the calculated values, not just how the function is invoked.

### Functional foundations

The operator factory configures a projection and returns a unary stream transformer. Its result can be passed to `pipe` or composed with other operators.

For total, pure, index-independent projections, map illustrates the Functor laws in terms of observable value traces and terminal behavior:

- Identity: mapping with `a => a` preserves the sequence.
- Composition: mapping with `f`, then with `g`, is equivalent to mapping with `a => g(f(a))`.

This is an observational teaching model, not literal identity of Observable objects or identical internal subscriptions. Arbitrary callbacks with effects, index dependence, exceptions, reentrancy or external mutable state are not automatically mathematical morphisms satisfying those laws under every notion of observation.

## 4. Behavioral examples

| Input | Projection | Output |
| --- | --- | --- |
| 2, 4, 6 | n => n * 10 | 20, 40, 60 |
| 2, 4, 6 | (_, index) => index | 0, 1, 2 |
| 2, 4, 6 | String | '2', '4', '6' |
| 2, 4 | n => [n, n * 2] | [2, 4], [4, 8] (two array values) |
| 2, 4 | n => of(n) | two inner Observable objects |
| empty source | any projection | no values, then completion |

The ordinary mapping pattern is first-order. If a projection returns Observables, its output is higher-order. The map operation itself still performs value projection rather than inner subscription or flattening.

With a Promise return value, map similarly emits the Promise object. A later Promise rejection does not become a map error merely because that Promise was emitted.

## 5. Semantic distinction

| Operator | Semantic responsibility | Cardinality on successful source next | Value |
| --- | --- | --- | --- |
| map | Value transformation | 1 → 1 | Projected result |
| filter | Value selection | 1 → 0 or 1 | Original value if retained |
| tap | Side-effect observation | 1 → 1 | Original value |
| mergeMap | Projection plus overlapping inner subscription policy | 1 → 0 to many | Inner values |

These are ordinary active-subscription semantics. Callback exceptions, reentrant cancellation and terminal notifications qualify the cardinality guarantees.

## 6. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Primary responsibility | Sequence: value transformation |
| Topology | One source → one output; no extra source subscription introduced per value |
| Reactive order | Ordinary first-order projection; may consume or produce higher-order values |
| Trigger | Source next |
| Configuration | Projection function; optional deprecated context |
| Cardinality | One output per successful projection while active |
| Sensitivity | Source value and optionally emission index; no intrinsic clock sensitivity |
| State | Zero-based index, local to the subscription |
| Time | Synchronous processing of each received notification; no scheduler introduced |
| Ordering | Ordinary source order with non-reentrant projections |
| Concurrency | No concurrency or inner-subscription policy |
| Distribution | No added sharing; state is allocated for each connection to map |
| Cancellation | Upstream subscription is closed through subscription ownership |
| Termination | Source complete/error, projection exception or external unsubscription |

### Reactive Lifetime Model

Activation: applying map declares a workflow; subscribing to its result initializes an index and connects to the source.

Ownership: the downstream Subscriber owns the intermediate operator Subscriber, which is the subscriber passed upstream. Closing the downstream connection closes the owned intermediate Subscriber and its registered source teardown.

Dependency: source next drives projection; source completion or error terminates the mapped subscription; projection failure can terminate it earlier.

Distribution: map itself neither multicasts nor changes a shared source into a cold one. If one map instance is upstream of a sharing boundary, its projection may run once for shared delivery. If placed downstream of sharing, each connected map subscription has its own counter and executes the projection.

### Behavior as State Transition + Action Policy

```text
State: nextIndex = 0 initially

While active:
  On source next(value):
    currentIndex := nextIndex
    nextIndex := nextIndex + 1
    evaluate project(value, currentIndex)
    if evaluation succeeds and output is still active:
      next(result)
    if evaluation throws:
      error(thrownValue), if output is still active
  On source complete: complete
  On source error(e): error(e)
  On external unsubscribe: close; no complete notification
```

The index is incremented before entering the projection, so reentrant source emissions can have later indexes and can even produce output before an outer projection returns. Map does not queue or serialize arbitrary reentrant user code. If projection code itself closes the downstream connection, its result need not be delivered.

## 7. Verification examples

```typescript
import { of, map, take, type Observable, type OperatorFunction } from 'rxjs';

type Product = { name: string; unitPrice: number };

const products$: Observable<Product> = of(
  { name: 'Notebook', unitPrice: 10 },
  { name: 'Pencil', unitPrice: 2 }
);

const selectUnitPrice = (product: Product): number => product.unitPrice;
const increaseTax = (unitPrice: number): number => unitPrice * 1.1;

const unitPrices$: Observable<number> = products$.pipe(map(selectUnitPrice));
const pricesWithTax$: Observable<number> = unitPrices$.pipe(map(increaseTax));

pricesWithTax$.subscribe({
  next: price => console.log('price with tax:', price.toFixed(2)),
  complete: () => console.log('pricing complete')
});
// price with tax: 11.00
// price with tax: 2.20
// pricing complete

const selectIndex: OperatorFunction<string, number> =
  map((_, index) => index);
const indexes$: Observable<number> = of('a', 'b', 'c').pipe(selectIndex);

indexes$.subscribe(index => console.log('first subscription index:', index));
indexes$.subscribe(index => console.log('second subscription index:', index));
// Each independent subscription: 0, 1, 2.

let projections = 0;
of(1, 2, 3).pipe(
  map(value => { projections++; return value * 10; }),
  take(1)
).subscribe(value => console.log('first projected value:', value));
// first projected value: 10
console.log('projection count:', projections);
// projection count: 1

of(1, 2, 3).pipe(
  map(value => {
    if (value === 2) throw new Error('Projection failed');
    return value * 10;
  })
).subscribe({
  next: value => console.log('projected value:', value),
  error: failure => console.log('projection error:', failure.message),
  complete: () => console.log('completed')
});
// projected value: 10
// projection error: Projection failed
// No third projection or completion notification.

const higherOrder$: Observable<Observable<number>> =
  of(10, 20).pipe(map(value => of(value)));
```

## 8. Actual implementation in RxJS 7.8.2

The original release defines map via `operate` from `src/internal/util/lift.ts` and `createOperatorSubscriber`:

```typescript
// Teaching representation of the 7.8.2 implementation; comments omitted.
export function map<T, R>(
  project: (value: T, index: number) => R,
  thisArg?: any
): OperatorFunction<T, R> {
  return operate((source, subscriber) => {
    let index = 0;
    source.subscribe(
      createOperatorSubscriber(subscriber, (value: T) => {
        subscriber.next(project.call(thisArg, value, index++));
      })
    );
  });
}
```

The important sequence is:

1. `operate` returns a source-to-output function. On application it checks for a callable lift method and invokes source.lift.
2. The lifted Observable initializes the operator's subscription logic on connection; the index is created at that time.
3. `createOperatorSubscriber` creates an intermediate Subscriber linked to the downstream Subscriber.
4. Its custom next handler projects the current value and increments the index before evaluating the projection.
5. OperatorSubscriber catches an exception escaping the custom next handler and forwards it to destination.error.
6. No custom terminal handlers are installed, so inherited Subscriber behavior forwards source terminal events.

Applying the operator to an unsupported source without a callable lift method throws at operator application. Normal use supplies an RxJS Observable.

### Version discrepancy in the initial analysis

The uploaded Copilot report described `operate({ destination, next })`, a direct new Observable wrapper, and a Subscriber override implementation, claiming that lift was avoided. That does **not** match the RxJS 7.8.2 release tag. The behavior claims were independently reviewed; implementation claims were replaced with the version-pinned source. The exact origin of the alternate local code was not established.

## 9. Clean Code implications — CC-02

- Name the projection by domain intention, such as selectUnitPrice or increaseTax, rather than a generic `fn`.
- Name the output stream by what flows through it: unitPrices$, pricesWithTax$.
- Separate pure domain transformations from the reusable reactive machinery.
- Make input and output types visible at domain boundaries.
- Do not hide filtering, inner subscription, or asynchronous coordination inside map.
- Prefer a closure over deprecated thisArg.
- Preserve the zero-based per-subscription index, including increment-before-call semantics, lifecycle ownership and projection error forwarding in any compatible internal refactoring.
- Assess production, execution, distribution and connection separately; renaming or refactoring must not relocate the sharing boundary.

The first objective for CC-02 is clearer application code. A proposed internal rewrite belongs to the later source-code milestone and must preserve the release behavior, including edge cases, or explicitly document intentional incompatibilities.

## 10. Verification and source references

Initial analysis: GitHub Copilot CLI, supplied by Hans Schenker. Semantic enrichment and independent version verification: ChatGPT.

Source review included the release implementation, internal subscription helpers, type definitions, runtime test specification and dtslint test specification. The upstream tests and illustrative examples have not been executed in this session.

The existing test specifications cover successful projection, empty sources, terminal propagation, projector failures, indexes, context, chained maps, early unsubscription, stopping synchronous producers, type inference, invalid projector types and deprecation.

- [map.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/map.ts)
- [lift.ts — operate](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Observable.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Observable.ts)
- [Subscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Subscriber.ts)
- [types.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/types.ts)
- [pipe.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/pipe.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/map-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/map-spec.ts)

---

[Back to RxJS Explained](../README.md)
