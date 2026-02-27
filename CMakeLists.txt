cmake_minimum_required(VERSION 3.14)

# Use the bundled FindBoost on CMake 3.30+ (CMP0167)
if(POLICY CMP0167)
  cmake_policy(SET CMP0167 OLD)
endif()

project(O2 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# --- Dependencies ---

find_package(Boost REQUIRED COMPONENTS iostreams)
find_package(OpenMP)

# vectorized_types: build from submodule with MSVC-compatible flags
add_subdirectory(extern/vectorized_types)
target_include_directories(vectorized_types PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/extern/vectorized_types/include>
)
if(MSVC)
  target_compile_options(vectorized_types PRIVATE /arch:AVX2)
endif()

# compute_arrays: header-only, depends on vectorized_types
add_library(compute_arrays INTERFACE)
target_include_directories(compute_arrays INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/extern/compute_arrays/include>
)
target_link_libraries(compute_arrays INTERFACE vectorized_types)

# --- Header-only library ---

add_library(O2 INTERFACE)
target_include_directories(O2 INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
  $<INSTALL_INTERFACE:include>
)
target_link_libraries(O2 INTERFACE
  Boost::boost
  Boost::iostreams
  compute_arrays
)

if(OpenMP_CXX_FOUND)
  target_link_libraries(O2 INTERFACE OpenMP::OpenMP_CXX)
endif()

# --- Install ---

install(TARGETS O2 compute_arrays vectorized_types
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
)
install(FILES Histogram.h DESTINATION include)
install(DIRECTORY ecs/ DESTINATION include/ecs)
install(DIRECTORY Entities/ DESTINATION include/Entities)
install(DIRECTORY Components/ DESTINATION include/Components)
