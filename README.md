# Nodejs Deadlocks

A minimal example of a deadlock between two worker threads in Node.js. Two workers share two locks built on `SharedArrayBuffer` and `Atomics`, and take them in opposite order.

## Requirements

Node.js 18 or newer.

## Files

```
.
├── app.js      # creates the shared memory and starts both workers
├── calc1.js    # worker 1: locks A, then B
└── calc2.js    # worker 2: locks B, then A
```

## How it works

`app.js` creates two `SharedArrayBuffer`s, `A` and `B`, and passes both to each worker. Each buffer is a lock: `0` means free, `1` means taken.

Each worker uses two small functions:

```js
function lock(seal) {
  // If seal is 0, stores 1 to it. Always returns the old value.
  while (Atomics.compareExchange(seal, 0, 0, 1) === 1) {
    Atomics.wait(seal, 0, 1); // the lock is taken, so suspend this thread
  }
}

function unlock(seal) {
  Atomics.store(seal, 0, 0); // set the lock back to free
  Atomics.notify(seal, 0, 1); // wake up one suspended thread
}
```

The two workers differ only in the order in which they take the locks:

| Worker | Takes first | Takes second |
| --- | --- | --- |
| `calc1.js` | A | B |
| `calc2.js` | B | A |

If worker 1 holds A while worker 2 holds B, each one waits for a lock the other will never release. Neither can continue, and the process never exits.

## Run

```bash
node app.js
```

Run it from inside this folder, because `app.js` loads the worker files from the working directory.

## Why it usually does not hang

With the code as written, the first worker normally takes both locks and finishes before the second one even starts, so you will most likely see both messages and the program exits:

```
1 doing work with both A & B...
2 doing work with both B & A...
```

A deadlock needs the two workers to overlap. That is what makes it dangerous in real programs: it can work for a long time and then hang under different timing.

## Reproduce the deadlock

Add a short pause between the two `lock()` calls in both `calc1.js` and `calc2.js`, where the placeholder comments are:

```js
lock(A);

// Doing some operations...
Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 200); // sleep 200 ms

lock(B);
```

Now each worker holds its first lock while the other one takes its own, and the program hangs every time. Stop it with Ctrl+C.

## Fix

Make every thread take the locks in the same order. In `calc2.js`, lock A first and then B, and release them in the same order as `calc1.js`:

```js
lock(A);
// ...
lock(B);
// ...
unlock(A);
unlock(B);
```

With the pause still in place, both workers now finish every time, because whoever gets A first also gets B first.

## Another way to get stuck

`calc1.js` ends with a commented-out snippet about a thread that throws an error while it holds a lock. A lock that is never released leaves every other thread waiting forever, which is the same symptom as a deadlock. Releasing the lock in a `finally` block guarantees it is freed even when something throws.

The snippet works on a shared counter and a single lock, so it is meant to be used with a shared-counter example rather than with the A and B locks here.
