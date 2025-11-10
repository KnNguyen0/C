add_executable(node Node.cpp)

target_link_libraries(node PUBLIC common)
target_include_directories(node PUBLIC ../common)
