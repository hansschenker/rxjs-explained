# from — Observable Input Conversion

RxJS 7.8.2

## 1. Semantic overview

- Converts one supported input into an RxJS Observable, adapting the input's consumption protocol to Observable notifications.
- Accepts Observables, interop Observables, array-like objects, Promise-like objects, async iterables, synchronous iterables and readable-stream-like objects.
- Returns an existing RxJS Observable unchanged when no scheduler is supplied.
- Determines the conversion strategy at creation time; newly created adapters start consumption on subscription.
- Preserves the ordering and values supplied by the selected input protocol; it does not recursively flatten emitted values.
- Timing and cardinality depend on the input protocol: synchronous, asynchronous, mixed, finite or potentially unbounded.
- Completion and error behavior depend on the input; ordinary invalid inputs are rejected with a synchronous TypeError at creation time.
- Unsubscription prevents further delivery to the closed subscriber, but cancellation of the underlying resource is input-dependent.
- Does not introduce sharing or guarantee a fresh, repeatable underlying resource per subscription.
- Supports a deprecated optional scheduler; prefer `scheduled(input, scheduler)` for explicitly scheduled conversion.

## 2. Fundamental mental model

**from is an adapter from input protocols to the RxJS notification protocol.**

An array describes indexed values; an iterable supplies values on request; a Promise represents eventual settlement; an Observable already delivers notifications. `from` makes these heterogeneous interfaces usable within the same reactive computation model.

```text
Array-like       ── indexed reads ───┐
Iterable         ── iterator pulls ──┤
AsyncIterable    ── awaited pulls ────┤
PromiseLike      ── settlement ───────┼── from ──► Observable<A>
InteropObservable── notifications ───┤
ReadableStream   ── reader pulls ────┘

Existing RxJS Observable ── identity (unscheduled) ──► same Observable
```

The conversion changes the consumption interface, not the domain values. It does not turn every input into an independent producer, nor does it guarantee asynchronous execution.

## 3. Succinct type notation

```text
ObservableInput<A> → A*

ArrayLike<A>       → A*
Iterable<A>        → A*
AsyncIterable<A>   → A*
PromiseLike<A>     → A*
Observable<A>      → A*
InteropObservable<A> → A*
ReadableStreamLike<A> → A*
```

Here `A*` denotes an Observable sequence of values of type `A`, with the notification and lifetime protocol understood. The Promise variant emits at most one fulfillment value for a conforming Promise.

The public TypeScript signature derives the emitted type from the actual input type:

```typescript
declare function from<O extends ObservableInput<any>>(
  input: O
): Observable<ObservedValueOf<O>>;

type ObservedValueOf<O> =
  O extends ObservableInput<infer T> ? T : never;
```

The scheduler overload is intentionally omitted here. The conditional type extracts the input's value type, not its consumption protocol.

```typescript
const numbers$: Observable<number> = from([10, 20, 30]);
const characters$: Observable<string> = from('RxJS');
const result$: Observable<number> = from(Promise.resolve(42));
const sources$: Observable<Observable<number>> = from([of(10), of(20)]);
```

The last example is higher-order: the emitted values are Observables; `from` does not subscribe to them merely because they are values in an array.

## 4. Behavior according to input protocol

| Input | Normal next values | Default timing | Normal completion | Cancellation and resource ownership |
| --- | --- | --- | --- | --- |
| Existing RxJS Observable | Source notifications | Source-defined | Source-defined | Unchanged; exact instance returned |
| Interop Observable | Source notifications | Source-defined | Source-defined | Delegates to the returned teardown |
| Array-like | Indexed elements in order | Synchronous | After traversal | Checks subscriber closure each iteration |
| Promise-like | One fulfillment value for a conforming Promise | Native Promise: asynchronous microtask; other thenables: input-defined | After fulfillment | Suppresses downstream delivery; does not cancel the Promise |
| Async iterable | Yielded values in iteration order | Asynchronous iteration | When iterator is done | Checks closure after each yielded value; pending pull is not immediately aborted |
| Synchronous iterable | Yielded values in iteration order | Synchronous | When iterator is done | Exits the loop on closure, invoking iterator.return when supported by normal iterator closing |
| Readable-stream-like fallback | Reader chunks in order | Asynchronous | When reader reports done | Adapter releases reader lock on generator finalization; it does not call reader.cancel |

An iterable, async iterable or Observable may be infinite or may never complete. A Promise may remain pending or reject. Errors can terminate consumption before normal completion.

### Dispatch precedence matters

Without a scheduler, `innerFrom` tests inputs in this order:

1. RxJS Observable instance.
2. Observable interop protocol.
3. Array-like.
4. Promise-like.
5. Async iterable.
6. Synchronous iterable.
7. Readable-stream-like.
8. Otherwise, reject the input.

The first matching strategy wins. For example, a nonempty string is normally recognized as array-like and emitted by UTF-16 code unit, not by Unicode code point or grapheme. An empty string is accepted through the iterable route and completes without a value. A readable stream that also implements async iteration is handled by the async-iterable route first.

A standalone Subscription, number, plain object, null or undefined is not a valid input merely by virtue of being a JavaScript value. `of` can emit those values whole.

### Runtime recognition versus protocol validity

| Input strategy | Runtime recognition in 7.8.2 |
| --- | --- |
| RxJS Observable | `instanceof Observable` |
| Interop Observable | Callable property at RxJS's observable interop key (`Symbol.observable`, or `@@observable` fallback) |
| Array-like | Truthy value with numeric `length`, excluding functions |
| Promise-like | Callable `then` |
| Async iterable | Callable `Symbol.asyncIterator`, when available |
| Synchronous iterable | Callable iterator-symbol property |
| Readable-stream-like | Callable `getReader` |

The checks are shallow protocol recognition, not full validation. A mere `subscribe` method does not establish Observable interop; a thenable that also has a `subscribe` method is still recognized as Promise-like unless a higher-priority protocol matches. Array-like recognition precedes Promise recognition. Functions carrying the required interop key are accepted. An invalid protocol implementation can thus pass recognition but fail during consumption.

## 5. Semantic distinction: of vs from vs defer

```text
of([10, 20, 30])    [ [10, 20, 30] ]  |
from([10, 20, 30])  (10) (20) (30)   |
```

Horizontal position represents order, not elapsed time. Both array examples are synchronous.

| Function | Responsibility |
| --- | --- |
| of | Emit the supplied data arguments whole |
| from | Adapt one supported input protocol |
| defer | Invoke a factory per subscription, then adapt its returned input |

`from(Promise.resolve(42))` wraps an already-created Promise. `defer(() => from(createPromise()))` delays calling the factory until subscription. A separate adapter subscription is not necessarily a separate underlying operation.

## 6. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Responsibility | Source creation / interoperability |
| Reactive order | First-order or higher-order, depending on emitted values |
| Input | One supported ObservableInput |
| Output | Observable of its observed value type |
| Activation | Input recognition at creation; adapter consumption on subscription |
| Cardinality | Zero to potentially unbounded; dependent on input |
| Ordering | Input protocol order |
| Transformation | Protocol adaptation; no recursive flattening |
| Timing | Input-defined; optionally scheduler-mediated |
| Distribution | No new multicast policy; inherits sharing and resource semantics |
| Internal state | Depends on adapter: index, iterator, Promise handler or source subscription |
| Cancellation | Closes delivery; resource teardown is input-dependent |
| Termination | Input-dependent completion or error |

### Reactive Lifetime Model: activation, ownership and dependency

- **Activation:** creating the adapter and activating its consumption are distinct events. Creation may inspect input properties and reject invalid inputs; subscription starts adapter work.
- **Ownership:** the adapter owns its subscription and any teardown it registers, not necessarily the lifetime of the input resource.
- **Dependency:** adapter output depends on values and terminal conditions of the underlying input.
- **Distribution:** separate subscriptions do not imply separate resources. An array can be traversed again; a generator object usually cannot restart; a Promise represents the same settlement; an existing Subject or shared Observable retains its distribution behavior.

The readable-stream-like fallback in this version creates an async generator object when constructing the adapter, not a fresh generator per subscription. It obtains its reader lazily when consumed. Subscriptions therefore cannot be assumed to each acquire an independent reader or replay the stream.

The most important distinction is **cancelling the Observable subscription is not always equivalent to cancelling the underlying computation.** In async iteration, cancellation while a pull is waiting does not immediately call iterator.return; the ordinary loop notices closure once that pull resolves, and then initiates normal iteration cleanup. If a pull never settles, cleanup is not guaranteed to happen promptly.

### Error boundaries

Invalid ordinary inputs fail synchronously at creation (not via the error callback of a subscription that was never created). Recognized but malformed input protocols can fail only when consumed. Synchronous iteration failures in the newly created unscheduled adapter and async iteration rejections are generally delivered as error notifications while subscribed. Promise rejection is delivered as an error while subscribed. User observer callback exceptions are handled by the RxJS consumer error-reporting mechanism rather than being converted into source errors in the same subscription. Custom sources, malformed thenables and scheduler callbacks need their own error analysis. The Promise adapter also attaches a second rejection handler to the Promise-like result of its first `then` call, routing failures in that chain to RxJS's unhandled-error reporter; this is separate from the source rejection's `error` notification.

## 7. Executable teaching examples

```typescript
import { from, of, defer, take, type Observable } from 'rxjs';

const numbers$: Observable<number> = from([10, 20, 30]);

console.log('before subscription');
numbers$.subscribe({
  next: number => console.log('array element:', number),
  complete: () => console.log('array complete'),
});
console.log('after subscription');

// before subscription
// array element: 10
// array element: 20
// array element: 30
// array complete
// after subscription

const promise$: Observable<number> = from(Promise.resolve(42));
promise$.subscribe(value => console.log('promise fulfillment:', value));
console.log('after attaching Promise handler');
// The synchronous line precedes the fulfillment notification.

function* generateNumbers(): Generator<number, void, unknown> {
  yield 10;
  yield 20;
  yield 30;
}

const generator = generateNumbers();
const oneShot$: Observable<number> = from(generator);
oneShot$.subscribe(value => console.log('first traversal:', value));
oneShot$.subscribe(value => console.log('second traversal:', value));
// First traversal: 10, 20, 30. Second traversal: no values.

const repeatable$: Observable<number> = defer(() => from(generateNumbers()));
repeatable$.subscribe(value => console.log('fresh traversal A:', value));
repeatable$.subscribe(value => console.log('fresh traversal B:', value));
// Both traversals: 10, 20, 30.

numbers$.pipe(take(1)).subscribe(value => console.log('first element:', value));
// first element: 10; upstream traversal stops.

const innerSources$: Observable<Observable<number>> = from([of(10), of(20)]);
innerSources$.subscribe(inner$ => console.log('inner Observable:', inner$));
// Two Observable objects, not the numbers 10 and 20.
```

## 8. Explicit scheduling and implementation

The public function chooses `innerFrom(input)` without a scheduler or `scheduled(input, scheduler)` when the scheduler argument is truthy. Passing `undefined` is equivalent to omitting the scheduler; other falsy non-scheduler values also take the unscheduled runtime path but are not valid scheduler values under the public type. Both paths use ordered runtime protocol detection. The scheduled path omits the direct Observable identity shortcut, because an RxJS Observable implements the interop protocol.

| Strategy | Scheduling mechanism in 7.8.2 |
| --- | --- |
| scheduleObservable | Schedules source subscription and notifications via subscribeOn and observeOn |
| scheduleArray | Schedules indexed emissions individually, then schedules completion; tracks a per-subscription index |
| schedulePromise | Schedules handler attachment and observation of resulting notifications; does not schedule creation of the original Promise |
| scheduleIterable | Schedules iterator creation and repeated pulls; registers iterator.return in teardown if available |
| scheduleAsyncIterable | Schedules iterator creation and repeated next calls; resolved Promise results deliver notifications |
| scheduleReadableStreamLike | Converts to an async generator and delegates to scheduleAsyncIterable |

### Important 7.8.2 limitations

- Scheduled async iteration does not wait for each pull to settle before scheduling another. A custom async iterator can have multiple pending requests; actual concurrency depends on the scheduler and input. Native async generators serialize their own queued requests.
- The scheduled async-iterator implementation has no rejection handler on the pull Promise and does not register an explicit iterator.return teardown. Errors may escape the Observable error channel and cancellation may fail to release resources promptly.
- The scheduled readable-stream fallback inherits these limitations.
- Array-like values are read during traversal, not snapshotted. In the scheduled path, the completion check compares the current index with the live length using strict equality; unusual mutations, such as shrinking length below the current index, can prevent the expected completion. Do not treat this as a desirable public contract.
- The scheduled synchronous-iterator implementation catches errors from iterator.next, but iterator creation is outside that try/catch.

The scheduler overload of `from` is deprecated in 7.8.2. Use explicit scheduling where needed:

```typescript
import { scheduled, asyncScheduler, type Observable } from 'rxjs';

const numbers$: Observable<number> =
  scheduled([10, 20, 30], asyncScheduler);
```

A scheduler does not automatically mean asynchronous execution; the selected scheduler defines when its actions run.

## 9. Verification and source references

Initial analysis: GitHub Copilot CLI and GitHub Copilot Chat, supplied by Hans Schenker. Semantic enrichment and source inspection: ChatGPT.

Verification status: the version-pinned implementation and focused original `from` test specification were inspected. The RxJS tests and illustrative examples have not been executed in this session.

The original test specification covers array conversion, invalid input rejection, synchronous and asynchronous generator finalization, protocol acceptance with and without a scheduler, interop functions, thenables carrying a subscribe method, iterator errors, and readable-stream lock release. These cases are useful starting points for a behavioral equivalence suite in `rxjs-clean-code`. They do not establish that every custom input or scheduling edge case is covered.

- [from-spec.ts — upstream tests](https://github.com/ReactiveX/rxjs/blob/7.8.2/spec/observables/from-spec.ts)
- [observable.ts — interop key](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/symbol/observable.ts)
- [isInteropObservable.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/isInteropObservable.ts)
- [isPromise.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/isPromise.ts)

- [from.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/from.ts)
- [innerFrom.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/innerFrom.ts)
- [types.ts — ObservableInput and ObservedValueOf](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/types.ts)
- [isArrayLike.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/isArrayLike.ts)
- [isReadableStreamLike.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/isReadableStreamLike.ts)
- [Subscriber.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/Subscriber.ts)
- [scheduled.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/scheduled.ts)
- [scheduleArray.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/scheduleArray.ts)
- [scheduleObservable.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/scheduleObservable.ts)
- [schedulePromise.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/schedulePromise.ts)
- [scheduleIterable.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/scheduleIterable.ts)
- [scheduleAsyncIterable.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/scheduleAsyncIterable.ts)
- [scheduleReadableStreamLike.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/scheduleReadableStreamLike.ts)
- [executeSchedule.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/executeSchedule.ts)

---

[Related: of — Observable Creation](of.md) | [Back to RxJS Explained](../README.md)
