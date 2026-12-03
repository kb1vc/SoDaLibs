CMAKE_MINIMUM_REQUIRED(VERSION 3.10.0) # this lets out really old distros like CentOS 6


CMAKE_POLICY(SET CMP0048 NEW)
SET(CMAKE_CXX_STANDARD 17)

PROJECT(SoDaLibs)

# version 5.1.0 adds charlicloud builds and RPM and DEB package builds
# version 5.2.0 removes the external jsoncpp-devel requirement -
# jsoncpp interactions with cmake are just too much to deal with.
# as per suggestion from the jsoncpp maintainers, the code has
# been integrated directly into the project. (See the JsonCpp subdirectory.)
# only way I could figure out how to keep the dependency away from
# client applications. dumb.
# version 5.4.0 seems to get this right, finally.
# charliecloud builds/tests/kit-generation appears to work for
# both unbuntu and fedora
# version 5.4.1 fixes a bug in SoDaUtils that broke "present" flags.
# version 5.4.1 makes SoDaSignals build contingent on finding FFTW
# version 5.5.0 adds SoDa::Format::addTD - add a time/date string.
# version 5.5.0 required C++17.  It is time.
# version 5.5.1 bumped SoDaUtils version - corrected problem with OptionsTest
# version 5.6.0 bumped Signals to 4.3.0 - fixed a problem with upsampling in ReSampler widget.
# version 5.6.1 bumped Signals to 4.3.1, Utils to 5.1.4 - fixes based on Claude review.
# version 5.6.2 applied recommended security/stability fixes from Claude
# version 5.7.0 Adds
#    SafeOut     Mutex protected file/stream IO.
#    TCPSockets  Secure (SSL) TCP sockets
#    UDSockets   Unix domain (filesystem) sockets (borrowed from SoDaRadio)
# version 5.7.1 fixes problems with include paths from Signals headers.
# version 5.8.0 Adds new resampler support
# version 5.9.0 Adds STATIC target and cleans up cmake config files
# version 5.9.1 Fixes deprecation warning in Periodogram re: std::fabs
# version 5.10.0 Added CI build for rpm and deb files. Safety updates to Utils.
# Performance and safety updates to Signals. See the associated CMakeLists.txt files
# version 5.10.1 Added doxygen generation to CI build - now creates
# kb1vc.github.io/SoDaLibs/
# version 5.10.2 Compiler compatibility fixes for MacOS
SET(SoDaLibs_VERSION_MAJOR 5)
SET(SoDaLibs_VERSION_MINOR 10)
SET(SoDaLibs_VERSION_PATCH 2)
SET(SoDaLibs_VERSION "${SoDaLibs_VERSION_MAJOR}.${SoDaLibs_VERSION_MINOR}.${SoDaLibs_VERSION_PATCH}")

INCLUDE(GNUInstallDirs)
INCLUDE(CTest)
INCLUDE(CMakePrintHelpers)

SET(CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake/Modules" ${CMAKE_MODULE_PATH} )

# optimizations
IF(NOT CMAKE_BUILD_TYPE)
  SET(CMAKE_BUILD_TYPE RELEASE)
ENDIF()


SET(CMAKE_ARGS "-DBUILD_SHARED_LIBS=0 ${CMAKE_ARGS}")

SET(CMAKE_CXX_FLAGS_DEBUG "-g")
SET(CMAKE_CXX_FLAGS_RELEASE "-O3 -ffast-math")
# -fno-finite-math-only keeps NaN/Inf checks working under -ffast-math.
# It is a compile-only flag: CMAKE_CXX_FLAGS_* is also passed to the link
# step, where clang warns that it is unused, so add it to compiles only.
add_compile_options("$<$<AND:$<CONFIG:Release>,$<COMPILE_LANGUAGE:CXX>>:-fno-finite-math-only>")



FIND_PACKAGE(Git QUIET)


IF((EXISTS "${CMAKE_SOURCE_DIR}/.git/") AND GIT_FOUND)
  EXECUTE_PROCESS(
    COMMAND git rev-parse --abbrev-ref HEAD
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
    OUTPUT_VARIABLE GIT_BRANCH
    OUTPUT_STRIP_TRAILING_WHITESPACE
    )
  EXECUTE_PROCESS(
    COMMAND git log -1 --format=%h
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
    OUTPUT_VARIABLE GIT_COMMIT_HASH
    OUTPUT_STRIP_TRAILING_WHITESPACE
    )
  SET(SoDaLibs_GIT_ID "${GIT_BRANCH}:${GIT_COMMIT_HASH}")
  FILE(WRITE ${CMAKE_BINARY_DIR}/saved_git_version.txt "${GIT_BRANCH}\n")
  FILE(APPEND ${CMAKE_BINARY_DIR}/saved_git_version.txt "${GIT_COMMIT_HASH}\n")    
elseIF(EXISTS ${CMAKE_BINARY_DIR}/saved_git_version.txt)
  MESSAGE("Retrieving GIT version info from saved_git_version.txt")
  FILE(STRINGS ${CMAKE_BINARY_DIR}/saved_git_version.txt git_version_strings)
  LIST(GET git_version_strings 0 GIT_BRANCH)
  LIST(GET git_version_strings 1 GIT_COMMIT_HASH)
  SET(SoDaLibs_GIT_ID "${GIT_BRANCH}:${GIT_COMMIT_HASH}")
else()
  SET(SoDaLibs_GIT_ID "UNKNOWN")  
ENDIF()

# this helps in debug, let's keep it around. 
if(0)
  get_cmake_property(_vns VARIABLES)
  list(SORT _vns)
  foreach(_vn ${_vns})
    message(STATUS "${_vn}=[${${_vn}}]")
  endforeach()
endif()


  

ADD_SUBDIRECTORY(Utils)

FIND_PACKAGE(SoDa_FFTW)
IF(SoDa_FFTW_FOUND)
  set(FFTW_USE_STATIC_LIBS TRUE)
  ADD_SUBDIRECTORY(Signals)
ENDIF()

# BUILD_PACKAGE=ON auto-detects the distro and sets BUILD_RPM or BUILD_DEB.
# BUILD_RPM and BUILD_DEB can also be set directly for cross-build scenarios.
option(BUILD_PACKAGE "Build a distribution package (auto-detects RPM vs DEB)" OFF)
if(BUILD_PACKAGE AND NOT BUILD_RPM AND NOT BUILD_DEB)
  if(EXISTS "/etc/fedora-release" OR EXISTS "/etc/redhat-release" OR
     (EXISTS "/etc/os-release" AND CMAKE_HOST_SYSTEM_NAME STREQUAL "Linux"
      AND EXISTS "/usr/bin/rpm"))
    set(BUILD_RPM ON)
  elseif(EXISTS "/etc/debian_version" OR EXISTS "/usr/bin/dpkg")
    set(BUILD_DEB ON)
  else()
    message(WARNING "BUILD_PACKAGE: unrecognized distro -- set BUILD_RPM or BUILD_DEB explicitly")
  endif()
endif()

if(BUILD_RPM OR BUILD_DEB)
  include(cmake/BuildPackage.cmake)
endif()


############################################################################
#
# BSD 2-Clause License
# 
# Copyright (c) 2025, kb1vc
# All rights reserved.
# 
# Redistribution and use in source and binary forms, with or without
# modification, are permitted provided that the following conditions are met:
# 
# 1. Redistributions of source code must retain the above copyright notice, this
#    list of conditions and the following disclaimer.
# 
# 2. Redistributions in binary form must reproduce the above copyright notice,
#    this list of conditions and the following disclaimer in the documentation
#    and/or other materials provided with the distribution.
# 
# THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
# AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
# IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
# DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
# FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
# DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
# SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
# CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
# OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
# OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
#
############################################################################
