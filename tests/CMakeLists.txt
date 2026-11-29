find_package(Catch2 3 QUIET)

if(NOT Catch2_FOUND)
  Include(FetchContent)
  set(FETCHCONTENT_QUIET false)
  FetchContent_Declare(
    Catch2
    GIT_REPOSITORY https://github.com/catchorg/Catch2.git
    GIT_TAG        v3.3.1
    GIT_SHALLOW true
    TLS_VERIFY ON
    INACTIVITY_TIMEOUT 60
    )
  FetchContent_MakeAvailable(Catch2)
  list(APPEND CMAKE_MODULE_PATH ${catch2_SOURCE_DIR}/extras)
endif()

file(GLOB SRCTEST CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp)

add_executable(stlbfgs-test-all ${SRCTEST})
target_compile_options(stlbfgs-test-all PRIVATE ${STLBFGS_WARNINGS})
target_link_libraries(stlbfgs-test-all PRIVATE stlbfgs Catch2::Catch2WithMain)

include(Catch)
catch_discover_tests(stlbfgs-test-all)
