# Platforms tested in CI

| Distribution   | Compiler | Zeek   | LLVM (JIT enabled) | Static? |
| ------------   | -------- | ----   | ----               | ------- |
| ubuntu-19.10   | clang-9  | 3.2.2  | 9.0.0              | ❌      |
| ubuntu-19.10   | clang-10 | 3.0.11 | 10.0.0             | ❌      |
| ubuntu-19.10   | clang-9  | 3.0.11 | 9.0.0              | ✅      |
| ubuntu-19.10   | gcc-9    | 3.0.11 | ❌                 | ❌      |
| MacOS Catalina | clang-11 | 3.2.2  | 11.0.0             | ❌      |
| alpine-3.12    | clang-10 | 3.0.3  | 10.0.0             | ❌      |
| centos-7       | clang-11 | 3.0.11 | 11.0.0             | ❌      |
| centos-8       | clang-11 | 3.0.11 | 11.0.0             | ❌      |
