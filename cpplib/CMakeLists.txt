cmake_minimum_required(VERSION 3.28...4.5)

project(cpplib)

find_package(Scapix REQUIRED)

file(GLOB_RECURSE bridge_headers CONFIGURE_DEPENDS "${CMAKE_CURRENT_LIST_DIR}/source/*.h")
scapix_add_target(cpplib "com.example.cpplib" "${bridge_headers}")

file(GLOB_RECURSE sources CONFIGURE_DEPENDS "${CMAKE_CURRENT_LIST_DIR}/source/*")
source_group(TREE "${CMAKE_CURRENT_LIST_DIR}" FILES ${sources})
target_sources(cpplib PRIVATE ${sources})

target_include_directories(cpplib PUBLIC "${CMAKE_CURRENT_LIST_DIR}")
