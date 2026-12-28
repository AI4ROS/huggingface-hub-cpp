cmake_minimum_required(VERSION 3.10)
project(huggingface_hub_cpp VERSION 1.1.7 LANGUAGES CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# The sources use std::variant and <filesystem>, so C++17 is required.
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Build with ament/colcon when available, with plain CMake otherwise.
find_package(ament_cmake QUIET)

# Find CURL package
find_package(CURL REQUIRED)

# CURL::libcurl exists only from CMake 3.12 (Ubuntu 18.04 ships 3.10).
if(TARGET CURL::libcurl)
  set(HFHUB_CURL CURL::libcurl)
else()
  set(HFHUB_CURL ${CURL_LIBRARIES})
endif()

# Define the static library and link it to CURL
add_library(${PROJECT_NAME} STATIC src/huggingface_hub.cpp)
# Allow downstream shared to link this static archive.
set_target_properties(${PROJECT_NAME} PROPERTIES POSITION_INDEPENDENT_CODE ON)

# Ensure CURL is available for consumers
target_include_directories(${PROJECT_NAME} PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include/${PROJECT_NAME}>
  ${CURL_INCLUDE_DIRS}
)
target_link_libraries(${PROJECT_NAME} PUBLIC ${HFHUB_CURL})

# <filesystem> lives in a separate libstdc++fs on GCC < 10 (Ubuntu 18.04/20.04).
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU" AND CMAKE_CXX_COMPILER_VERSION VERSION_LESS 10)
  target_link_libraries(${PROJECT_NAME} PUBLIC stdc++fs)
endif()

# Export target
install(TARGETS ${PROJECT_NAME}
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
  INCLUDES DESTINATION include/${PROJECT_NAME}
)
install(DIRECTORY include/ DESTINATION include/${PROJECT_NAME})

add_executable(hfhub_demo src/main.cpp)
target_link_libraries(hfhub_demo ${PROJECT_NAME})
install(TARGETS hfhub_demo DESTINATION lib/${PROJECT_NAME})

if(ament_cmake_FOUND)
  # ament generates and installs the CMake package config for downstream users.
  ament_export_targets(export_${PROJECT_NAME} HAS_LIBRARY_TARGET)
  ament_export_dependencies(CURL)
  ament_package()
else()
  # Plain CMake install: generate the package config by hand.
  include(CMakePackageConfigHelpers)
  write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY AnyNewerVersion
  )

  install(EXPORT export_${PROJECT_NAME}
    FILE ${PROJECT_NAME}Targets.cmake
    NAMESPACE ${PROJECT_NAME}::
    DESTINATION lib/cmake/${PROJECT_NAME}
  )

  configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake/${PROJECT_NAME}Config.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    INSTALL_DESTINATION lib/cmake/${PROJECT_NAME}
  )

  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    DESTINATION lib/cmake/${PROJECT_NAME}
  )
endif()
