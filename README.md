# asyncflow

Async execution flow analysis for Rust.

## What it does

`asyncflow` helps you understand how your async tasks behave at runtime:
- measure wait vs compute time
- identify bottlenecks
- analyze async execution flow

## Example

```rust
use asyncflow::instrument;

instrument(async {
    // your async code
}).await;