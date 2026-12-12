# noqeri-sync

A Noqeri sync library for Noqeri edition 2026. The source stays portable; host-dependent operations are exposed only through explicit, validated extern boundaries.

## Layout

- `package.noqeri`: canonical package manifest.
- `src/sync.noqeri`: exported library source.
- `tests/release_smoke.noqeri`: deterministic source-level smoke fixture.
- `API_REFERENCE.md`: public API and host-boundary notes.

Run the smoke fixture with the Noqeri compiler available in the SDK:

```sh
noqeri check src/sync.noqeri
noqeri test tests
```

The canonical distribution archive is a deterministic `.ndl` tar.gz containing this manifest, source, docs, and tests.

## Concurrency contract

`RingQueue` serializes slot and index mutations using an atomic guard. `TryPush` and `TryPop` may fail due to contention as well as full/empty state; callers may retry with backoff. Initialization and backing storage replacement require exclusive access; storage must outlive the queue. `syncQueueLen` may spin and is not wait-free. `syncOnceTryReset` is for the initializer after failure, not a general reset of a completed Once. `syncSemaphoreTryRelease` refuses overflow. Concurrent stress and memory-model qualification are still required; passing sequential tests is not a thread-safety certification.
