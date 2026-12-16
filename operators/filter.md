# filter — Value Selection

RxJS 7.8.2 | Preparation for CC-02 — Semantic Naming in [rxjs-clean-code](https://github.com/hansschenker/rxjs-clean-code/blob/main/ROADMAP.md).

## 1. Semantic overview

- Evaluates a supplied predicate for every source next received while the subscription is active.
- Emits the original value if the predicate result is truthy; otherwise emits nothing for that notification.
- Does not emit the predicate result, replace the original value or terminate merely because a value is rejected.
- Preserves the reference of an accepted object; it does not clone or protect it against mutation by user code.
- Passes the source value and a zero-based, subscription-local input index to the predicate.
- Increments that index for every checked input, including rejected values, before invoking the predicate.
- Introduces no scheduler, buffering, inner subscription or deliberate reordering.
- Allocates the index and connects upstream upon subscription, not upon configuration.
- Forwards source completion and error unchanged; a thrown predicate exception errors the downstream subscription and closes its owned upstream connection.
- Unsubscription stops further predicate calls and delivery to the closed subscriber, but underlying resource cancellation depends on ownership.
- Adds no sharing policy; predicate closures can still capture shared external state.
- Supports type-guard overloads, a specialized Boolean constructor overload, and deprecated thisArg overloads.

## 2. Fundamental mental model

**filter selects packages according to a predicate without replacing their contents.**

The predicate expresses a decision about whether a value should continue through the workflow. It returns a control value, not the downstream data value.

```text
Source:  --1--2--3--4--5--6--|
           ×  │  ×  │  ×  │
filter(n => n % 2 === 0)
              │     │     │
Sink:    -----2-----4-----6--|
```

A rejected value is discarded at this stage. Rejection does not close the workflow. Accepted values are delivered without additional scheduling or buffering; their positions express notification alignment, not zero processing latency.

## 3. Succinct type notation (Cω)

```text
Predicate:      (A, number) → Boolean
Operator:       A* → A*
Configuration:  ((A, number) → Boolean) → (A* → A*)
Type guard:     A* → B*     where B is a subtype of A
```

In our notation A* means Observable<A>. For ordinary index-independent predicates the configuration simplifies to (A → Boolean) → (A* → A*).

The ordinary public overload returns a MonoTypeOperatorFunction<A>, an endomorphism on Observable<A>:

```typescript
declare function filter<A>(
  predicate: (value: A, index: number) => boolean
): MonoTypeOperatorFunction<A>;

type SelectStream<A> = (source: Observable<A>) => Observable<A>;
```

This is an endomorphism at the stream-type level, not an identity operation on sequences: selected output can contain fewer values. The same-type operator is composable with other same-type operators and generally lacks an inverse.

### Static type narrowing versus runtime value preservation

The type-guard overload can return a narrower Observable type without modifying the underlying values:

```typescript
declare function filter<A, B extends A>(
  predicate: (value: A, index: number) => value is B
): OperatorFunction<A, B>;
```

This relies on a sound TypeScript predicate. RxJS checks truthiness, not whether the programmer's declared type guard is logically correct. An ordinary predicate explicitly returning boolean preserves the static input type; newer TypeScript compilers can sometimes infer a type predicate from an unannotated function. In that case the same RxJS 7.8.2 overload can infer a narrower output, so compiler version and predicate shape matter.

### Boolean as a predicate

The specialized BooleanConstructor overload returns OperatorFunction<A, TruthyTypesOf<A>>.

```typescript
type Falsy = null | undefined | false | 0 | -0 | 0n | '';
type TruthyTypesOf<A> = A extends Falsy ? never : A;
```

The type alias is a compile-time approximation. At runtime filter(Boolean) removes false, null, undefined, zeros, empty strings, NaN and the browser-specific falsy document.all value. TypeScript has no distinct NaN literal type and number cannot exclude zero or NaN through this conditional type. The conditional type distributes over unions: boolean conventionally narrows to true, as confirmed by the release's dtslint specification. Observable<never> means no well-typed next values, not necessarily immediate completion.

The deprecated thisArg overloads support both boolean predicates and type guards. Prefer closing over a context.

## 4. Behavioral examples

| Input | Predicate | Output |
| --- | --- | --- |
| 1, 2, 3, 4 | n => n % 2 === 0 | 2, 4 |
| 10, 20, 30 | (_, index) => index === 1 | 20 |
| 1, 2, 3 | () => true | 1, 2, 3 |
| 1, 2, 3 | () => false | no values, then completion if source completes |
| null, 0, 5, NaN, false | Boolean | 5 |
| empty source | any predicate | no predicate call, forward completion |
| never-emitting nonterminating source | any predicate | neither predicate call nor completion |

The predicate receives the index of the input reaching this particular stage. A second filter after the first increments its own counter only for the values that passed the first stage.

JavaScript applies truthiness to the return at runtime even though the regular TypeScript predicate requires boolean. A Promise object is normally truthy; returning one from an untyped or async predicate does not wait for the result and is not valid for the normal boolean overload. Filter neither subscribes to nor awaits Observable/Promise return values.

## 5. Distinction from related operators

| Operator | Responsibility | Successful per-input cardinality | Emitted value |
| --- | --- | --- | --- |
| map | Value transformation | 1 → 1 | Projection result |
| filter | Value selection | 1 → 0 or 1 | Original value if accepted |
| tap | Side-effect observation | 1 → 1 | Original value |
| takeWhile | Lifetime bound determined by a predicate | 1 → 0 or 1 (optional inclusive boundary) | Original value; false can complete the output |

For pure, total, value-only predicates p and q, two consecutive filter stages can be fused into one predicate using p(x) && q(x), preserving ordinary value and terminal traces. This is not generally valid with index-dependent predicates, effects, arbitrary reentrancy or all observations of execution. For example, after accepting only the even values from [1, 2, 3, 4, 5, 6], a second filter checking index === 1 selects 4; checking that index in a single filter with both conditions selects 2.

## 6. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Primary responsibility | Sequence: value selection |
| Topology | One source → one output |
| Reactive order | First-order selection policy, also applicable to values that are Observables |
| Trigger | Source next |
| Configuration | Predicate; deprecated context |
| Cardinality | Zero or one output for each successfully evaluated source value |
| Sensitivity | Value and optionally source emission index; no intrinsic clock sensitivity |
| Internal state | Next input index, local to the subscription |
| Ordering | Source order for ordinary non-reentrant predicates |
| Time | Processes the received notification synchronously; no scheduler added |
| Concurrency | No inner subscription or concurrency policy |
| Distribution | No new sharing; one index per connection to this filter stage |
| Cancellation | Downstream closes owned operator/source connection |
| Termination | Source complete/error, thrown predicate exception, or external unsubscription |

### Reactive Lifetime Model

- Activation: configuration creates a stream transformer; subscription initializes the counter and connects to the source.
- Ownership: the downstream Subscriber owns the intermediate OperatorSubscriber. Closing the downstream connection tears down that child and its registered source teardown.
- Dependency: source next activates a decision, source completion/error normally ends the output, predicate failure can terminate earlier.
- Distribution: filter does not introduce multicasting or guarantee that a producer can stop. Before a sharing boundary the predicate may run once for shared execution; after it each connected filter has its own execution and index.

### Behavior as State Transition + Action Policy

```text
State: nextIndex = 0 initially

While active:
  On source next(value):
    currentIndex := nextIndex
    nextIndex := nextIndex + 1
    evaluate predicate(value, currentIndex)
    if result is truthy and output remains active:
      next(value)
    if result is falsy:
      no next
    if evaluation throws:
      error(thrownValue), if output remains active
  On source complete: complete
  On source error(e): error(e)
  On external unsubscribe: close; no complete notification
```

A true predicate is not a guarantee that the value reaches a consumer if user code closes the subscription during evaluation. Reentrant code can trigger a later source notification before the current predicate returns; filter does not serialize arbitrary callback behavior.

## 7. Verification examples

```typescript
import { filter, of, take, type Observable } from 'rxjs';

type Product = {
  name: string;
  inStock: boolean;
};

const products$: Observable<Product> = of(
  { name: 'Notebook', inStock: true },
  { name: 'Pencil', inStock: false },
  { name: 'Pen', inStock: true }
);

const isInStock = (product: Product): boolean => product.inStock;

const availableProducts$: Observable<Product> =
  products$.pipe(filter(isInStock));

availableProducts$.subscribe(product =>
  console.log('available product:', product.name)
);
// available product: Notebook
// available product: Pen

const mixed$: Observable<number | string> = of(1, 'two', 3);

const isNumber = (value: number | string): value is number =>
  typeof value === 'number';

const numericValues$: Observable<number> = mixed$.pipe(filter(isNumber));
numericValues$.subscribe(value => console.log('number:', value));
// number: 1
// number: 3

const nullable$: Observable<number | null> = of(0, null, 42);
const isPresent = (value: number | null): value is number => value !== null;

nullable$.pipe(filter(isPresent)).subscribe(
  value => console.log('present value:', value)
);
// present value: 0
// present value: 42

nullable$.pipe(filter(Boolean)).subscribe(
  value => console.log('truthy value:', value)
);
// truthy value: 42

let predicateCalls = 0;
of(1, 2, 3, 4).pipe(
  filter(value => {
    predicateCalls++;
    return value % 2 === 0;
  }),
  take(1)
).subscribe(value => console.log('first even value:', value));
console.log('predicate evaluations:', predicateCalls);
// first even value: 2
// predicate evaluations: 2 (including the rejected first value)

of(1, 2, 3).pipe(
  filter(value => {
    if (value === 2) throw new Error('Predicate failed');
    return true;
  })
).subscribe({
  next: value => console.log('accepted value:', value),
  error: failure => console.log('predicate error:', failure.message),
  complete: () => console.log('completed')
});
// accepted value: 1
// predicate error: Predicate failed
// No third predicate call or completion.
```

An explicit domain predicate is preferable to filter(Boolean) when zero, false or the empty string carry meaningful information.

## 8. Actual implementation in RxJS 7.8.2

Teaching representation of the mechanism in the original source (comments omitted):

```typescript
export function filter<T>(
  predicate: (value: T, index: number) => boolean,
  thisArg?: any
): MonoTypeOperatorFunction<T> {
  return operate((source, subscriber) => {
    let index = 0;
    source.subscribe(
      createOperatorSubscriber(subscriber, (value) =>
        predicate.call(thisArg, value, index++) && subscriber.next(value)
      )
    );
  });
}
```

- operate from util/lift.ts builds the lifted stream transformer.
- The subscription allocates the local index.
- createOperatorSubscriber creates the linked intermediate Subscriber and installs a custom next handler.
- The predicate result is tested using JavaScript short-circuit evaluation; the original source value is passed to subscriber.next only if truthy.
- The increment precedes the predicate invocation, including on a rejected value or an exception.
- OperatorSubscriber catches an exception escaping the custom next handler and forwards it to destination.error.
- Default terminal behavior forwards source completion/error. Ordinary observer callback failures are handled separately by RxJS consumer error reporting rather than universally becoming source errors.

The uploaded Copilot report again describes a direct Observable wrapper and an operate({ destination, next }) override from src/internal/operate.ts. That is not the original 7.8.2 implementation. The version-pinned files use util/lift.ts and createOperatorSubscriber; the provenance of the alternate code is not established.

## 9. Clean Code implications — CC-02

- Name predicates as meaningful questions: isInStock, isValid, hasPermission, isPresent.
- Name streams as the domain values that are retained: availableProducts$, validOrders$, authorizedActions$.
- Prefer pure, explicit predicates with an annotated boolean or type-guard return when clarity matters.
- Keep value transformation in map and side effects in tap, not disguised inside a predicate.
- Preserve meaningful falsy values using an explicit domain criterion rather than generic truthiness.
- Preserve the per-subscription index, increment-before-call semantics, original value/reference, truthiness behavior, projection error handling and ownership chain in compatible internal refactoring.
- Never conflate rejecting a value with terminating a subscription.

For CC-02, application-level naming is the objective. Internal source rewrites belong to the later source-code milestone and require behavioral equivalence tests.

## 10. Verification and source references

Initial analysis: GitHub Copilot CLI, supplied by Hans Schenker. Semantic enrichment and version verification: ChatGPT.

The version-pinned implementation, types, internal helpers, and runtime/type test specifications were inspected. The tests and illustrative examples have not been executed in this session.

The original runtime tests cover selection, always-true/false predicates, predicate indexes and invocation counts, thrown values, source terminal signals, composition, thisArg, type guards, Boolean and synchronous cancellation. The dtslint suite covers inference, narrowing, invalid calls, generic guards and deprecated context overloads.

- [filter.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/filter.ts)
- [types.ts — MonoTypeOperatorFunction, Falsy, TruthyTypesOf](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/types.ts)
- [lift.ts — operate](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/lift.ts)
- [OperatorSubscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/OperatorSubscriber.ts)
- [Runtime tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/operators/filter-spec.ts)
- [Type tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec-dtslint/operators/filter-spec.ts)

---

[Related: map — Value Transformation](map.md) | [Back to RxJS Explained](../README.md)
