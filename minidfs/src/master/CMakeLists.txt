add_executable(master Master.cpp)

target_link_libraries(master PUBLIC common)
target_include_directories(master PUBLIC ../common)
