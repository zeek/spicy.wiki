# Platforms

The setups tested in CI are intended to cover all platforms supported under [Zeek's platform support policy](https://github.com/zeek/zeek/wiki/Platform-Support-Policy). Some platforms are supported on a best effort basis.

The following configurations are continuously tested in CI:

| Distribution              | Compiler    | Zeek     | LLVM   | Supported platform | Notes                                                           |
| ------------              | --------    | ----     | ----   | ------------------ | -------                                                         |
| ubuntu-20.04              | clang-9     | 3.2.2    | 9.0.0  | ✅                 |                                                                 |
| ubuntu-20.04              | clang-10    | 3.0.11   | 10.0.0 | ✅                 |                                                                 |
| ubuntu-20.04              | clang-9     | 3.0.11   | 9.0.0  | ✅                 | uses static libraries                                           |
| ubuntu-20.04              | gcc-9       | 3.0.11   | N/A    | ✅                 | JIT disabled                                                    |
| ubuntu-20.04              | clang-11    | `master` | 11.0.0 | Best effort        | `master` only                                                   |
| ubuntu-16                 | clang-11    | 3.0.11   | 11.0.0 | ✅                 | `master` only                                                   |
| ubuntu-18                 | clang-9     | 3.0.11   | 9.0.0  | ✅                 | `master` only                                                   |
| ubuntu-20                 | clang-9     | 3.0.11   | 9.0.0  | ✅                 | `master` only                                                   |
| debian-9                  | clang-11    | 3.2.2    | 11.0.0 | ✅                 | `master` only                                                   |
| debian-10                 | clang-11    | 3.0.11   | 11.0.0 | 🚧                 | `master` only                                                   |
| MacOS Catalina            | clang-11    | 3.2.2    | 11.0.0 | ✅                 |                                                                 |
| MacOS Catalina (Homebrew) | Apple clang | 3.2.2    | 11.0.0 | Best effort        | `master` only; Zeek and Spicy from Homebrew; only sanity checks |
| MacOS Big Sur             | clang-11    | 3.2.2    | 11.0.0 | 🚧                 |                                                                 |
| MacOS Big Sur (Homebrew)  | Apple clang | 3.2.2    | 11.0.0 | 🚧                 | `master` only; Zeek and Spicy from Homebrew; only sanity checks |
| alpine-3.12               | clang-10    | 3.0.3    | 10.0.0 | Best effort        |                                                                 |
| centos-7                  | clang-11    | 3.0.11   | 11.0.0 | ✅                 |                                                                 |
| centos-8                  | clang-11    | 3.0.11   | 11.0.0 | ✅                 |                                                                 |
| fedora-32                 | clang-10    | 3.0.11   | 10.0.1 | ✅                 | `master` only                                                   |
| fedora-32                 | clang-10    | 3.0.11   | 10.0.1 | ✅                 | `master` only                                                   |
| fedora-33                 | clang-11    | 3.0.11   | 11.0.1 | ✅                 | `master` only                                                   |
| freebsd-11.04             | clang-11    | 3.0.12   | 11.0.0 | ✅                 | Zeek from distribution                                          |
| freebsd-12.02             | clang-11    | 3.0.12   | 11.0.0 | ✅                 | Zeek from distribution                                          |

But for Zeek we typically prefer distribution packages over installing directly
from source; for Zeek we use prebuild pinned packages from [Zeek's build
service](https://build.opensuse.org/package/show/security:zeek/zeek). For some setups it might still be necessary to install requirements from non-distribution sources; we e.g., install LLVM from [upstream packages for Debian-like distributions](https://apt.llvm.org/) or from source; the same sometimes applies to Bison, Flex, or CMake.



