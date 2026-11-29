cmake_minimum_required(VERSION 3.21...3.26)
project(stlbfgs VERSION 1.0 LANGUAGES CXX)

find_package(OpenMP COMPONENTS CXX)
include(GNUInstallDirs)

if(MSVC)
  set(STLBFGS_WARNINGS /W4)
else()
  set(STLBFGS_WARNINGS -Wall -Wextra -Wpedantic)
endif()

add_library(stlbfgs stlbfgs.cpp linesearch.cpp)
add_library(stlbfgs::stlbfgs ALIAS stlbfgs)
target_compile_features(stlbfgs PUBLIC cxx_std_14)
target_compile_options(stlbfgs PRIVATE ${STLBFGS_WARNINGS})
target_include_directories(stlbfgs PUBLIC
  $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
if(OpenMP_CXX_FOUND)
  target_link_libraries(stlbfgs PRIVATE OpenMP::OpenMP_CXX)
endif()
set_target_properties(stlbfgs PROPERTIES
  VERSION ${PROJECT_VERSION}
  SOVERSION ${PROJECT_VERSION_MAJOR}
  WINDOWS_EXPORT_ALL_SYMBOLS ON
  PUBLIC_HEADER "stlbfgs.h;linesearch.h")

# Everything below only applies when stlbfgs is built on its own, not via add_subdirectory/FetchContent
if(NOT PROJECT_IS_TOP_LEVEL)
  return()
endif()

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

if(NOT PROJECT_BINARY_DIR STREQUAL PROJECT_SOURCE_DIR)
  file(WRITE ${PROJECT_BINARY_DIR}/.gitignore "*") # keep the build directory out of git
endif()

add_executable(stlbfgs-helloworld helloworld.cpp)
target_compile_options(stlbfgs-helloworld PRIVATE ${STLBFGS_WARNINGS})
target_link_libraries(stlbfgs-helloworld PRIVATE stlbfgs)

option(STLBFGS_UNIT_TESTS "Build the unit tests" OFF)
if(STLBFGS_UNIT_TESTS)
  enable_testing()
  add_test(NAME helloworld COMMAND stlbfgs-helloworld)
  add_subdirectory(tests)
endif()

include(CMakePackageConfigHelpers)
set(STLBFGS_CMAKE_DIR ${CMAKE_INSTALL_LIBDIR}/cmake/stlbfgs)
configure_file(cmake/stlbfgsConfig.cmake.in stlbfgsConfig.cmake @ONLY)
write_basic_package_version_file(stlbfgsConfigVersion.cmake COMPATIBILITY SameMajorVersion)

install(TARGETS stlbfgs EXPORT stlbfgsTargets)
install(EXPORT stlbfgsTargets NAMESPACE stlbfgs:: DESTINATION ${STLBFGS_CMAKE_DIR})
install(FILES
  ${PROJECT_BINARY_DIR}/stlbfgsConfig.cmake
  ${PROJECT_BINARY_DIR}/stlbfgsConfigVersion.cmake
  DESTINATION ${STLBFGS_CMAKE_DIR})
