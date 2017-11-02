# Concurrent Computing

### [Volatile](https://en.wikipedia.org/wiki/Volatile_(computer_programming))
- Java: instead of reading cache value, read actual value of the volatile object or variable.

- C/C++: Hardware access.
- prevent compiler optimization. But due to that this keyword is not recommended. Lock is preferred.

- Further detail: [Double-checked locking](https://en.wikipedia.org/wiki/Double-checked_locking)