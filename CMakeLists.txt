cmake_minimum_required(VERSION 3.22)

project(RocketForge_Swishy)

set(LIBRARY_OUTPUT_PATH "${CMAKE_BINARY_DIR}")
set(EXECUTABLE_OUTPUT_PATH "${CMAKE_BINARY_DIR}")
set(RLBOT ON CACHE BOOL "Build the portable RLBot runtime" FORCE)

set(RLBOT_CPP_BUILD_BENCHMARK OFF CACHE BOOL "Exclude RLBotCPP benchmark" FORCE)

# RLBot's shared PyTorch archive uses the pre-C++11 libstdc++ string ABI.
if(NOT WIN32)
    add_compile_definitions(_GLIBCXX_USE_CXX11_ABI=0)
endif()

add_subdirectory(ForgeTraining/RLGym)
add_subdirectory(ForgeTraining/GigaLearn/GigaLearnInfer)
add_subdirectory(Bots)
add_subdirectory(RocketForgeRLBot)

target_compile_definitions(RLBotCore PRIVATE
    RLBOT_DEFAULT_AGENT="Swishy"
)
