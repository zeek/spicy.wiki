# Platforms tested in CI

The following configurations are tested in CI:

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


# Supported platforms

_This is currently work in progress._

We plan to follow Zeek on supported platforms. For that the following platforms are required:

| Distribution | Release | Zeek | LLVM | CI? |
| ------------ | ------- | ---- | ---- | --- |
| Centos | 7 | 3.0.11 | 11.0.0 | ✅ | 
| Centos | 8 | 3.0.11 | 11.0.0 | ✅ |
| Debian | 9 | 3.0.11 | 11.0.0 | 🚧 |
| Debian | 10 | 3.0.11 | 11.0.0 | 🚧 |
| Fedora | 32 | 3.0.11 | 10.0.0 | 🚧 |
| Fedora | 33 | 3.0.11 | 11.0.0 | 🚧 |
| FreeBSD | 11.4 | | | 🚧 |
| FreeBSD | 12.2 | | | 🚧 |
| MacOS | Catalina | 3.2.2 | 11.0.0 | ✅ |
| Ubuntu | 16.04 | | | |
| Ubuntu | 18.04 | | | 🚧 |
| Ubuntu | 20.04 | | | 🚧 |
