cmake_minimum_required(VERSION 3.15)
project(lr11 CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(Mathfuncslib STATIC Mathfuncslib/Mathfuncslib.cpp)
target_include_directories(Mathfuncslib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/Mathfuncslib)

add_executable(Myexecrefslib Myexecrefslib/Myexecrefslib.cpp)
target_link_libraries(Myexecrefslib PRIVATE Mathfuncslib)
