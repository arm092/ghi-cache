# arm092/cache

In-memory and Redis caching for Ghi with TTL, atomic counters, read-through loading and ownership-checked locks.

## Install

```sh
mojave add arm092/cache https://github.com/arm092/ghi-cache.git v0.1.1
```

## Usage

For Redis, use Cache.redisURL(url, "app:") with a redis:// or rediss:// URL.
Values are strings. A missing key returns ("", false). Driver failures propagate.
Zero TTL means no expiry. Positive TTL starts at one millisecond. In memory,
reads enforce expiry immediately and writes sweep stale entries at most once
per minute. There is no size limit. Set GHI_REDIS for the Redis test.

## Example

```ghi
import arm092.cache.Cache
import context "go:context"
import time "go:time"

ctx := context.Background()
cache := new Cache("app:")
defer cache.close()
cache.set(ctx, "key", "value", 5 * time.Minute)
value, found := cache.get(ctx, "key")
println(found, value)
cache.remove(ctx, "key")
```

## Atomic operations

`add(ctx, key, value, ttl)` stores a value only when absent. `increment(ctx, key, delta)`
updates a signed 64-bit decimal counter without extending its TTL. The default delta
is one. `remember(ctx, key, ttl, loader)` reads through the cache. Concurrent misses
may call loader more than once. Only the first insert wins.

```ghi
owner := cache.acquire(ctx, "refresh", time.Minute)
if owner != "" {
    defer cache.release(context.Background(), "refresh", owner)
    println(cache.remember(ctx, "result", time.Minute, func() string { return "ok" }))
}
```

Reserve the __lock: prefix for locks. The owner token prevents a stale client
from deleting a replacement lock. Use Redis to coordinate separate processes.
Locks expire automatically and are not renewed.

## Development

Use Ghi 1.0.0 and Mojave. Run `mojave install`, `ghi lint .` and
`ghi test -v .` in the package directory. Integration tests with missing
service settings are skipped.

Requires Mojave 1.0.0 and a compiler embedding Mojave 1.0.0 for named libraries.
