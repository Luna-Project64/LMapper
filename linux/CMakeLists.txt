cmake_minimum_required(VERSION 3.24)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_C_COMPILER "clang" CACHE STRING "C compiler" FORCE)
set(CMAKE_CXX_COMPILER "clang++" CACHE STRING "C++ compiler" FORCE)

# set (CMAKE_C_FLAGS "" CACHE STRING "C flags" FORCE)
# set (CMAKE_CXX_FLAGS "" CACHE STRING "C++ flags" FORCE)

project(LMapper LANGUAGES C CXX)

set(CMAKE_C_STANDARD 99)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})

set(CMAKE_BUILD_RPATH_USE_ORIGIN ON)
set(CMAKE_INSTALL_RPATH "$ORIGIN/../../rt")
set(CMAKE_BUILD_RPATH "$ORIGIN/../../rt")
set(CMAKE_BUILD_WITH_INSTALL_RPATH TRUE)

# Optional: keep the source tree clean by using an out-of-source build.
if("${CMAKE_SOURCE_DIR}" STREQUAL "${CMAKE_BINARY_DIR}")
    message(WARNING "In-source build detected. It is recommended to build in a separate directory.")
endif()

get_filename_component(SRC_ROOT ${CMAKE_SOURCE_DIR}/.. ABSOLUTE)
set(SRC_DIR ${SRC_ROOT})

set(DOWS ${CMAKE_SOURCE_DIR}/dows-release)

set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
set(YAML_CPP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(YAML_CPP_BUILD_TOOLS OFF CACHE BOOL "" FORCE)
set(YAML_CPP_BUILD_CONTRIB OFF CACHE BOOL "" FORCE)
set(YAML_CPP_INSTALL OFF CACHE BOOL "" FORCE)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
add_subdirectory(${SRC_ROOT}/Thirdparty/yaml-cpp ${CMAKE_BINARY_DIR}/yaml-cpp EXCLUDE_FROM_ALL)

target_compile_options(yaml-cpp PRIVATE -include cstdint)

add_compile_options(
    -mssse3
    -fms-extensions
    -ivfsoverlay ${DOWS}/win.yaml
    -Wall -Wextra
    -Wno-missing-field-initializers
    -Wno-empty-body
    -Wno-unused-parameter
    -Wno-nan-infinity-disabled
    -ffast-math
    -ggdb
)

# TODO: enable LTO for Release when ready.
# add_compile_options($<$<CONFIG:Release>:-flto=thin>)

set(RC_FILE ${SRC_DIR}/LMapper/UI.rc)
set(RES_FILE ${CMAKE_RUNTIME_OUTPUT_DIRECTORY}/LMapper.res)
add_custom_command(
    OUTPUT ${RES_FILE}
    COMMAND env ASAN_OPTIONS=detect_leaks=0 ${DOWS}/wrc
        -I${SRC_DIR}/LMapper
        -I${DOWS}/include
        -I${DOWS}/idl
        -o ${RES_FILE}
        ${RC_FILE}
    DEPENDS ${RC_FILE} ${SRC_DIR}/LMapper/resource.h
    COMMENT "Compiling UI.rc with wrc"
    VERBATIM
)
add_custom_target(lmapper_res ALL DEPENDS ${RES_FILE})

set(LMAPPER_SOURCES
    ${SRC_DIR}/LMapper/config.cpp
    ${SRC_DIR}/LMapper/dllmain.cpp
    ${SRC_DIR}/LMapper/plugin.cpp
    ${SRC_DIR}/LMapper/ui.cpp
    ${SRC_DIR}/LMapper/Win.cpp
    ${SRC_DIR}/LMapper/Mapper/ControllerInterface.cpp
    ${SRC_DIR}/LMapper/Mapper/Group.cpp
    ${SRC_DIR}/LMapper/Mapper/Keyboard.cpp
    ${SRC_DIR}/LMapper/Mapper/Luna.cpp
    ${SRC_DIR}/LMapper/Mapper/Mapping.cpp
    ${SRC_DIR}/LMapper/Mapper/N64Controller.cpp
    ${SRC_DIR}/LMapper/Mapper/Serialization.cpp
    ${SRC_DIR}/LMapper/Mapper/Switch.cpp
    ${SRC_DIR}/LMapper/Mapper/Toggle.cpp
    ${SRC_DIR}/LMapper/Mapper/X360Controller.cpp
)

add_library(LMapper SHARED ${LMAPPER_SOURCES})

target_compile_definitions(LMapper PRIVATE
    LMAPPER_EXPORTS YAML_CPP_STATIC_DEFINE NOMINMAX
    DOWS __WINESRC__ WINE_UNICODE_NATIVE WINE_UNIX_LIB _M_X64
    WINVER=0x0600 _WIN32_WINNT=0x0600 _WIN32_IE=0x0600 _RICHEDIT_VER=0x0300
    _CRT_SECURE_NO_WARNINGS _ATL_NO_DOCHOSTUIHANDLER _WCHAR_T_DEFINED _WCTYPE_T_DEFINED
)

target_include_directories(LMapper PRIVATE
    /dows
    ${SRC_DIR}/LMapper
    ${SRC_DIR}/Thirdparty/yaml-cpp/include
    ${DOWS}/include
    ${DOWS}/include/ddk
    ${DOWS}/include/atl
    ${DOWS}/idl
)

target_link_libraries(LMapper PRIVATE
    yaml-cpp
    ${DOWS}/lib/libxinput.so
    ${DOWS}/libatl.a
    m
)

target_link_options(LMapper PRIVATE
    "-Wl,--version-script=${CMAKE_SOURCE_DIR}/lmapper.sym")

add_dependencies(LMapper lmapper_res)
