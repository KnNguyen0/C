cmake_minimum_required(VERSION 3.20)
project(minidfs LANGUAGES CXX)

# Add subdirectories
add_subdirectory(src/common)
add_subdirectory(src/client)
add_subdirectory(src/node)
add_subdirectory(src/master)
