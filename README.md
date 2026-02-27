# O2

Thesis work at CERN on optimized array math for structs of arrays. This project provides an Entity–Component design for the O2 AOD (Analysis Object Data) framework, with vectorized and multithreaded array operations powered by expression templates and SIMD.

## Overview

- **Structs of arrays**: Data is laid out in columnar form (arrays per component) for cache-friendly, vectorized access.
- **Expression templates**: Array operations are built as lazy expressions and evaluated in a single pass, avoiding temporary allocations.
- **SIMD + OpenMP**: Uses [`vectorized_types`](https://github.com/HayleyDeckers/vectorized_types) for explicit vectorization (SSE/AVX/AVX2) and OpenMP for threading.
- **Entity–Component model**: Entities and components are defined in `Entities/` and `Components/`; entities reference collections and behave like lightweight structs.

## Dependencies

- [Boost](https://www.boost.org/) (iostreams)
- [vectorized_types](https://github.com/HayleyDeckers/vectorized_types) (submodule)
- [compute_arrays](https://github.com/HayleyDeckers/compute_arrays) (submodule)

## Build

### Prerequisites

- CMake 3.14+
- C++14 compiler (MSVC, GCC, or Clang)
- [vcpkg](https://vcpkg.io/) with Boost installed:
  ```bash
  vcpkg install boost-iostreams:x64-windows
  ```

### Configure and build

Using the preset (recommended; uses vcpkg toolchain automatically):

```bash
cmake --preset default
cmake --build build
```

Or manually with vcpkg:

```bash
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=C:/dev/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build
```

Adjust the vcpkg path if needed (e.g. `C:/dev/vcpkg` or your install location).

### Submodules

If you clone without `--recursive`, initialize submodules:

```bash
git submodule update --init --recursive
```

## Project layout

| Directory      | Description                                      |
|----------------|--------------------------------------------------|
| `Entities/`    | Entity type definitions                           |
| `Components/`  | Component types (structs of arrays)              |
| `ecs/`         | Entity–Component infrastructure, collections      |
| `Histogram.h`  | Histogram filling with vectorized expressions    |

## License

See repository for license information.
