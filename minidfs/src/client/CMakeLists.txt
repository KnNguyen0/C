add_executable(client main.cpp)  # make sure main.cpp exists
target_link_libraries(client PRIVATE common)