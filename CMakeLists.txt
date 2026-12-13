cmake_minimum_required(VERSION 3.22)
project(swap_hands CXX)
set(CMAKE_CXX_STANDARD 23)
include(FetchContent)
FetchContent_Declare(preloader_android
  GIT_REPOSITORY https://github.com/LiteLDev/preloader-android.git
  GIT_TAG 0.2.2)
FetchContent_MakeAvailable(preloader_android)
add_library(swap_hands SHARED main.cpp)
target_link_libraries(swap_hands PRIVATE preloader)
