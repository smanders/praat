cmake_minimum_required(VERSION 3.31)
set(CMAKE_PROJECT_TOP_LEVEL_INCLUDES .devcontainer/cmake/xproinc.cmake)
project(praat)
include(xpflags)
include(GNUInstallDirs)
include(ExternalProject)
set_property(DIRECTORY PROPERTY "EP_BASE" ${CMAKE_BINARY_DIR}/epbase)
ExternalProject_Add(${PROJECT_NAME}
  DOWNLOAD_COMMAND sudo dnf -y install --setopt=tsflags=nodocs alsa-lib-devel pulseaudio-libs-devel
  SOURCE_DIR ${CMAKE_CURRENT_LIST_DIR} BINARY_DIR ${CMAKE_CURRENT_LIST_DIR}
  CONFIGURE_COMMAND ${CMAKE_COMMAND} -E copy ${CMAKE_CURRENT_LIST_DIR}/makefiles/makefile.defs.chrome64 ${CMAKE_CURRENT_LIST_DIR}/makefile.defs
  )
set(XP_INSTALL_CMAKEDIR ${CMAKE_INSTALL_DATADIR}/cmake)
xpPackageDevel(EXE_PATH ${CMAKE_INSTALL_BINDIR}/praat)
install(PROGRAMS ${CMAKE_CURRENT_LIST_DIR}/praat DESTINATION ${CMAKE_INSTALL_BINDIR})
