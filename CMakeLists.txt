# 3.25: needed for workflow presets (cmake --workflow)
cmake_minimum_required(VERSION 3.25)

project(myprogram LANGUAGES C)

# CMake passes -std=c2x to compilers that predate C23 and does not fail,
# even with C_STANDARD_REQUIRED, so check the compiler version here.
if(CMAKE_C_COMPILER_ID STREQUAL "Clang" AND CMAKE_C_COMPILER_VERSION VERSION_LESS 18)
  message(FATAL_ERROR "Clang 18 or newer is required (found ${CMAKE_C_COMPILER_VERSION})")
elseif(CMAKE_C_COMPILER_ID STREQUAL "GNU" AND CMAKE_C_COMPILER_VERSION VERSION_LESS 14)
  message(FATAL_ERROR "GCC 14 or newer is required (found ${CMAKE_C_COMPILER_VERSION}); "
                      "on Ubuntu 24.04 install gcc-14, see the README")
endif()

# A bare `cmake -S . -B dir` has no build type (no -O, no -g): default to Debug.
# Skipped for multi-config generators and when included by a parent project.
if(PROJECT_IS_TOP_LEVEL AND NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(SANITIZE "Enable AddressSanitizer + UndefinedBehaviorSanitizer" OFF)
option(WERROR "Treat warnings as errors" OFF)

# Sanitizers are Linux/macOS only: MinGW has no ASan runtime and clang on Windows
# supports only part of ASan/UBSan.
if(SANITIZE AND WIN32)
  message(WARNING "SANITIZE is not supported on Windows here: ignored")
  set(SANITIZE OFF)
endif()

find_program(CCACHE_PROGRAM ccache)
if(CCACHE_PROGRAM)
  set(CMAKE_C_COMPILER_LAUNCHER ${CCACHE_PROGRAM})
endif()
find_program(LLD_PROGRAM ld.lld)

# All .c files under src/. CONFIGURE_DEPENDS re-globs on every build,
# so added or removed files don't need a manual reconfigure.
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.c)

add_executable(${PROJECT_NAME} ${SOURCES})

target_include_directories(${PROJECT_NAME} PRIVATE include)

# Per target, not global: third_party code keeps its own standard.
set_target_properties(${PROJECT_NAME} PROPERTIES
  C_STANDARD 23
  C_STANDARD_REQUIRED ON   # fail instead of silently falling back to an older standard
  C_EXTENSIONS OFF)        # -std=c23, not -std=gnu23

# Warnings on our code only; third_party is not affected.
# GCC/Clang-style flags: use clang (GNU driver) or MinGW on Windows, not clang-cl or MSVC.
target_compile_options(${PROJECT_NAME} PRIVATE
  -Wall -Wextra -Wpedantic
  -Wshadow
  -Wconversion                 # implicit narrowing / sign changes
  -Wmissing-prototypes         # catches non-static functions missing from a header
  -Wformat=2                   # non-literal format strings, printf/scanf misuse (includes -Wformat-security)
  -Wdouble-promotion -Wundef -Wcast-qual)

if(WERROR)
  target_compile_options(${PROJECT_NAME} PRIVATE -Werror)
endif()

if(SANITIZE)
  # Frame pointers give readable stack traces; no-recover makes UBSan stop the program
  # on the first error instead of logging and continuing.
  target_compile_options(${PROJECT_NAME} PRIVATE
    -fsanitize=address,undefined -fno-omit-frame-pointer -fno-sanitize-recover=all)
  target_link_options(${PROJECT_NAME} PRIVATE -fsanitize=address,undefined)
endif()

if(LLD_PROGRAM)
  target_link_options(${PROJECT_NAME} PRIVATE -fuse-ld=lld)
endif()

# Hardening for optimized builds (Release, RelWithDebInfo, MinSizeRel), the same configs as LTO.
# _FORTIFY_SOURCE does nothing without optimization. -U first: some distro compilers predefine it.
# Skipped with sanitizers: fortify interferes with the ASan interceptors.
set(OPTIMIZED "$<NOT:$<CONFIG:Debug>>")
if(NOT SANITIZE)
  target_compile_options(${PROJECT_NAME} PRIVATE
    "$<${OPTIMIZED}:-U_FORTIFY_SOURCE;-D_FORTIFY_SOURCE=3>")
endif()
target_compile_options(${PROJECT_NAME} PRIVATE "$<${OPTIMIZED}:-fstack-protector-strong>")
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  # Full RELRO: the GOT becomes read-only after startup. ELF linkers only.
  target_link_options(${PROJECT_NAME} PRIVATE "$<${OPTIMIZED}:LINKER:-z,relro,-z,now>")
endif()

# LTO in every optimized config when the toolchain supports it. CMake picks
# -flto=thin for Clang (fast link) and -flto=auto for GCC.
include(CheckIPOSupported)
check_ipo_supported(RESULT IPO_OK OUTPUT IPO_MSG LANGUAGES C)
if(IPO_OK)
  set_target_properties(${PROJECT_NAME} PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION_RELEASE ON
    INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO ON
    INTERPROCEDURAL_OPTIMIZATION_MINSIZEREL ON)
else()
  message(STATUS "LTO disabled: ${IPO_MSG}")
endif()

# --- Helper targets (cmake --build <dir> --target <name>) ---
# Our code only: third_party/ keeps upstream formatting.
file(GLOB_RECURSE OUR_C_FILES CONFIGURE_DEPENDS src/*.c)
file(GLOB_RECURSE OUR_H_FILES CONFIGURE_DEPENDS src/*.h include/*.h)
set(OUR_FILES ${OUR_C_FILES} ${OUR_H_FILES})

# Runs from the project root, like VS Code (F5 and Ctrl+Shift+F5), so relative paths match.
add_custom_target(run COMMAND ${PROJECT_NAME} WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
  USES_TERMINAL COMMENT "Running ${PROJECT_NAME}")

find_program(CLANG_FORMAT clang-format)
find_program(CLANG_TIDY clang-tidy)

if(CLANG_FORMAT AND OUR_FILES)
  add_custom_target(format COMMAND ${CLANG_FORMAT} -i ${OUR_FILES} VERBATIM)
  add_custom_target(format-check COMMAND ${CLANG_FORMAT} --dry-run --Werror ${OUR_FILES} VERBATIM)
endif()

# Any warning fails the target. Run it from a Clang build dir (GCC-only flags confuse clang-tidy).
# .c files use their compile_commands.json entry. Headers are not in it: they are checked
# on their own as C headers (-xc-header), with flags borrowed from a nearby .c entry,
# so headers that no .c file includes yet are covered too.
if(CLANG_TIDY AND OUR_C_FILES)
  set(TIDY_CMD ${CLANG_TIDY} -p ${CMAKE_BINARY_DIR} --warnings-as-errors=*)
  set(TIDY_HEADERS_CMD)
  if(OUR_H_FILES)
    set(TIDY_HEADERS_CMD COMMAND ${TIDY_CMD} --extra-arg-before=-xc-header ${OUR_H_FILES})
  endif()
  add_custom_target(tidy COMMAND ${TIDY_CMD} ${OUR_C_FILES} ${TIDY_HEADERS_CMD} VERBATIM)
endif()

install(TARGETS ${PROJECT_NAME} RUNTIME DESTINATION bin)

# --- External libraries (uncomment once third_party/ has content) ---
# add_subdirectory(third_party)
# target_link_libraries(${PROJECT_NAME} PRIVATE mylib)   # target name defined in third_party
