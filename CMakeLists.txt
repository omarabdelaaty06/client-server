cmake_minimum_required(VERSION 3.10)
project(client_server)

add_executable(myserver server.cpp)
add_executable(myclient client.cpp)
