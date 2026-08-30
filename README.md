# Shared

Arc Mutex guarded data

## Usage

`cargo add shared --git https://github.com/ApolloX939/shared`

```rust
use shared::Shared;

// Wrap your structure in Shared<S> via Shared::new(S) or Shared::with_timeout(S, deadlock_timeout)
```
