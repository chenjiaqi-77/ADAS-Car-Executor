cmake_minimum_required(VERSION 3.10)
project(ADAS-Car-Executor)

set(CMAKE_CXX_STANDARD 11)
include(FetchContent)
FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.tar.gz
)
FetchContent_MakeAvailable(googletest)

add_executable(executor_test tests/ExecutorTest.cpp src/ExecutorImpl.cpp)
target_include_directories(executor_test PRIVATE include)
target_link_libraries(executor_test GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(executor_test)