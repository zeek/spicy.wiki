# Supported platforms

The setups tested in CI are intended to cover all platforms supported under [Zeek's platform support policy](https://github.com/zeek/zeek/wiki/Platform-Support-Policy). Some platforms are supported on a best effort basis.

The following configurations are continuously tested in CI, see the build configurations linked in the platform column for details:

| Platform                                                                               | Compiler    | Zeek | Supported platform | CI       | Notes                                                                                                            |
| ------------                                                                           | --------    | ---- | ------------------ | --       | -------                                                                                                          |
| [alpine-3.12](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.alpine-3.12) | gcc-9       | 3.0  | ✅                 | ✅       |                                                                                                                  |
| [centos-7](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.centos-7)       | gcc-9       | 3.0  | ✅                 | ✅       | Compiler from `devtoolset-9`                                                                                     |
| [centos-8](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.centos-8)       | gcc-9       | 3.0  | ✅                 | ✅       |                                                                                                                  |
| [fedora-32](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.fedora-32)     | gcc-10      | 3.0  | ✅                 | `master` |                                                                                                                  |
| [fedora-33](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.fedora-33)     | gcc-10      | 3.0  | ✅                 | `master` |                                                                                                                  |
| [freebsd-11.04](https://github.com/zeek/spicy/blob/master/ci/prepare_freebsd.sh)       | clang-10    | 3.0  | ✅                 | ✅       | Zeek from distribution                                                                                           |
| [freebsd-12.02](https://github.com/zeek/spicy/blob/master/ci/prepare_freebsd.sh)       | clang-10    | 3.0  | ✅                 | ✅       | Zeek from distribution                                                                                           |
| [ubuntu-16](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.ubuntu-16)     | clang-11    | 3.0  | ✅                 | `master` | [Compiler from LLVM upstream](https://apt.llvm.org/)                                                             |
| [ubuntu-18](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.ubuntu-18)     | clang-9     | 3.0  | ✅                 | `master` |                                                                                                                  |
| [ubuntu-20](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.ubuntu-20)     | gcc-9       | 3.0  | ✅                 | `master` |                                                                                                                  |
| [debian-9](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.debian-9)       | clang-11    | 3.2  | ✅                 | `master` | [Compiler from LLVM upstream](https://apt.llvm.org/)                                                             |
| [debian-10](https://github.com/zeek/spicy/blob/master/docker/Dockerfile.debian-10)     | clang-11    | 3.0  | 🚧                 | `master` | [Compiler from LLVM upstream](https://apt.llvm.org/); see [this issue](https://github.com/zeek/spicy/issues/629) |
| [MacOS Catalina](https://github.com/zeek/spicy/blob/master/.cirrus.yml)                | Apple Clang | 3.2  | ✅                 | ✅       |                                                                                                                  |
| [MacOS Catalina (Homebrew)](https://github.com/zeek/homebrew-zeek)                     | Apple Clang | 3.2  | ✅                 | `master` | Zeek and Spicy from Homebrew; only sanity checks                                                                 |
| [MacOS Big Sur](https://github.com/zeek/spicy/blob/master/.cirrus.yml)                 | Apple Clang | 3.2  | ✅                 | ✅       |                                                                                                                  |
| [MacOS Big Sur (Homebrew)](https://github.com/zeek/homebrew-zeek)                      | Apple Clang | 3.2  | ✅                 | `master` | Zeek and Spicy from Homebrew; only sanity checks                                                                 |

But for Zeek we typically prefer distribution packages over installing directly
from source; for Zeek we use prebuild pinned packages from [Zeek's build
service](https://build.opensuse.org/package/show/security:zeek/zeek). For some setups it might still be necessary to install requirements from non-distribution sources; we e.g., install LLVM from [upstream packages for Debian-like distributions](https://apt.llvm.org/) or from source; the same sometimes applies to Bison, Flex, or CMake.

# Additional configurations tested in CI

The following additional configurations are also tested in CI:

| Platform     | Compiler | Zeek     | CI       | Configuration                       | Notes                 |
| ------------ | -------- | ----     | --       | -------------                       | -------               |
| ubuntu-20.04 | clang-10 | 3.2      | ✅       | `--enable-debug --enable-sanitizer` | with ASAN             |
| ubuntu-20.04 | clang-10 | 3.0      | ✅       |                                     |                       |
| ubuntu-20.04 | clang-9  | 3.0      | ✅       | `--build-static-libs`               | uses static libraries |
| ubuntu-20.04 | gcc-9    | 3.0      | ✅       | `--build-toolchain=no`              | toolchain disabled    |
| ubuntu-20.04 | clang-11 | `master` | `master` |                                     |                       |


