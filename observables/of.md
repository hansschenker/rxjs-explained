# of — Observable Creation

RxJS 7.8.2

## 1. Semantic overview

- Creates an Observable from zero or more supplied data arguments.
- Emits each data argument as an individual `next` notification, in argument order.
- Preserves the values themselves, including object references; it does not unpack them.
- In the absence of a scheduler, emits synchronously during subscription.
- Does not emit before subscription; JavaScript evaluates the arguments at the time of the call.
- Completes after the final value, or without any values when called with no arguments.
- Each subscription initiates an independent traversal of the captured argument list.
- Stops emitting when the subscription is closed; unsubscription does not emit a completion notification.
- Accepts a deprecated optional final scheduler argument, which controls scheduling.
- A supplied array, Promise, function or Observable is normally emitted as one value.

## 2. Fundamental mental model

**RxJS moves packages; it does not need to know what is inside them.**

`of` packages a list of supplied values into a finite Observable sequence. It does not inspect the contents of its data arguments to decide what to emit.

The qualification in RxJS 7.8.2 is that the final argument is inspected for a callable `schedule` property to recognize the deprecated scheduler overload.

## 3. Succinct type notation

```text
(a₁, a₂, …, aₙ) → A*
```

Here, `A*` denotes an Observable sequence of values of type `A`; in this case the sequence is finite. For heterogeneous arguments, `A` is the union of their inferred types.

```typescript
// Simplified teaching signature (not the full public overload set).
declare function of<A>(...values: A[]): Observable<A>;
```

The actual API has dedicated overloads for no arguments, null, undefined, heterogeneous arguments and the deprecated scheduler.

```typescript
const numbers$: Observable<number> = of(10, 20, 30);
const arrays$: Observable<number[]> = of([10, 20, 30]);
const mixed$: Observable<number | string> = of(10, 'hello');
const empty$: Observable<never> = of();
const sources$: Observable<Observable<number>> = of(of(10));
```

## 4. Behavioral examples

| Expression | Next values (in order) | Termination if not cancelled |
| --- | --- | --- |
| `of()` | None | Complete |
| `of(10)` | `10` | Complete |
| `of(10, 20, 30)` | `10`, `20`, `30` | Complete |
| `of([10, 20, 30])` | One array | Complete |
| `of(null)` | `null` | Complete |
| `of(undefined)` | `undefined` | Complete |
| `of(of(10))` | One inner Observable | Complete |

The last example creates a higher-order Observable. It does not subscribe to its inner Observable.

## 5. Distinction from from

```text
of([10, 20, 30])    [ [10, 20, 30] ]   |
from([10, 20, 30])  (10) (20) (30)    |
```

The horizontal order represents notification order, not elapsed time. Both examples emit synchronously, and `|` means completion.

- `of` emits its data arguments whole.
- `from` converts one supported input into a sequence: for example, it emits the elements of an array or iterable, the fulfillment value of a Promise, or the notifications of an Observable.
- Neither function recursively flattens nested data.

## 6. Semantic classification

| Characteristic | Behavior |
| --- | --- |
| Responsibility | Source creation |
| Reactive order | First-order or higher-order, depending on the values |
| Activation | Subscription |
| Input | Finite list of data arguments |
| Output | A finite Observable sequence |
| Cardinality | Zero to N, exactly N if the subscription stays open |
| Ordering | Argument order |
| Transformation | None |
| Timing | Synchronous by default; optional explicit scheduler |
| Distribution | On-demand (cold), independent execution per subscription |
| Internal state | Current emission position, independently maintained per subscription |
| Cancellation | Stop remaining emissions on unsubscription |
| Termination | Completion after the final value, if not cancelled |
| Error | No error notification in ordinary unscheduled emission merely because a value is an Error, null, undefined or a rejected Promise object |

Independence of execution does not imply cloning: an object emitted to two subscribers remains the same object reference. Nor does it imply that externally created values such as Promises are lazy.

## 7. Verification examples

```typescript
import { of, from, take, scheduled, asyncScheduler, type Observable } from 'rxjs';

const numbers$: Observable<number> = of(10, 20, 30);

console.log('before subscription');
numbers$.subscribe({
  next: value => console.log('number:', value),
  complete: () => console.log('numbers complete'),
});
console.log('after subscription');

// Expected:
// before subscription
// number: 10
// number: 20
// number: 30
// numbers complete
// after subscription

const array = [10, 20, 30];
of(array).subscribe(value => console.log('same array:', value === array));
from(array).subscribe(value => console.log('array element:', value));

numbers$.pipe(take(1)).subscribe(value => console.log('first number:', value));
// first number: 10
// The take operator terminates its output and closes the upstream subscription.

numbers$.subscribe(value => console.log('second execution:', value));
// second execution: 10, 20, 30 (three separate log entries)

const scheduledNumbers$: Observable<number> = scheduled([10, 20, 30], asyncScheduler);
```

The final example is the preferred explicit scheduling alternative to the deprecated `of(10, 20, 30, asyncScheduler)` overload. An explicit scheduler does not necessarily imply asynchronous execution; this depends on the scheduler.

## 8. Implementation in RxJS 7.8.2

The implementation captures the argument list, removes a final scheduler when recognized and delegates to `from`. Without a scheduler, `from` dispatches the rest-argument array to the array-like emission mechanism. That mechanism checks whether the subscriber is closed before emitting each subsequent value. Its completion call does not notify an already closed subscriber.

With a scheduler, the execution instead proceeds through the scheduled array path; its iteration and completion are scheduled and its work is attached to the subscription.

Edge case: the scheduler detection uses the presence of a callable `schedule` property on the last argument. Consequently, such an object may be treated as a scheduler rather than an ordinary data argument. To emit a scheduler itself, use `from([scheduler])` instead.

### Version-pinned source references

- [of.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/of.ts)
- [from.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/from.ts)
- [innerFrom.ts — fromArrayLike](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/observable/innerFrom.ts)
- [args.ts — popScheduler](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/args.ts)
- [isScheduler.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/util/isScheduler.ts)
- [scheduleArray.ts](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/scheduled/scheduleArray.ts)

Verification status: inspected the version-pinned implementation; the illustrative TypeScript examples have not been executed as tests.

---

[Back to RxJS Explained](../README.md)
