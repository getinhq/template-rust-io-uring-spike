# io_uring Spike (optional Linux)

## Description
Prototype a minimal read/write loop with io_uring (tokio-uring or raw crate). Document kernel version requirements and fallback if unavailable.

## Grading Rubric
- README documents Linux/kernel requirements
- Code compiles on supported platform or cfg-gates unsupported targets
- Demonstrates async read/write of a file or socket
- Fallback path documented when io_uring unavailable
