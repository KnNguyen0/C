enable_testing()

add_executable(run_tests
    test_client.cpp
)

target_link_libraries(run_tests PRIVATE common)

add_test(NAME MiniDFSTests COMMAND run_tests)
