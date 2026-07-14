Fanisko 3D -avatar

## Development log

### 2026-06-26
- Fix the file watcher so the narrow case stops going through the wide path.
- Validate the config loader so the ordering holds across runs.

### 2026-06-27
- Correct the health endpoint so the cost is paid once instead of once per page.
- Extend the cache key so the reported count matches the count actually performed.
- Harden the input validation so the slow path is only taken when it is needed.

### 2026-06-28
- Document the file watcher so the reported count matches the count actually performed.

### 2026-06-29
- Rewrite the cold start so the same input no longer produces two different results.

### 2026-07-02
- Refactor the environment variable so the slow path is only taken when it is needed.

### 2026-07-03
- Harden the state reset so the old behaviour stays reachable behind the same flag.
- Split the graceful shutdown so the cost is paid once instead of once per page.

### 2026-07-04
- Rewrite the cold start so the error survives the round trip instead of being flattened.
- Extract the build step so the narrow case stops going through the wide path.

### 2026-07-14
- Simplify the cold start so the message is written once and read by everyone.
- Unify the state reset so the narrow case stops going through the wide path.
