set(LIBRARY_SOURCES
    "CityJsonWriter.cpp"
    "PointCloudReaderLASlib.cpp"
    "PointCloudWriterLASlib.cpp"
    "RasterWriterGDAL.cpp"
    "StreamCropper.cpp"
    "VectorReaderOGR.cpp"
    "UnderpassReader.cpp"
    "VectorWriterOGR.cpp"
    SpatialReferenceSystemOGR.cpp)
set(LIBRARY_HEADERS
    "${ROOFER_INCLUDE_DIR}/roofer/io/CityJsonWriter.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/PointCloudReader.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/PointCloudWriter.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/RasterWriter.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/StreamCropper.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/VectorReader.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/UnderpassReader.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/VectorWriter.hpp"
    "${ROOFER_INCLUDE_DIR}/roofer/io/SpatialReferenceSystem.hpp")
set(LIBRARY_INCLUDES
    "${ROOFER_INCLUDE_DIR}")

# conda-forge lastools 2.0.5 ships a LASlib CMake config whose imported
# location (lib/LASlib/libLASlib.a) does not exist; the library is installed
# as lib/libLASlib.a. Calling find_package on that config aborts configuration
# with a fatal error, so detect the broken config up front and create the
# target from the library and headers instead.
# TODO: remove once conda-forge ships a fixed lastools.
set(_rf_laslib_broken_config FALSE)
find_file(
  RF_LASLIB_TARGETS_RELEASE laslib-targets-release.cmake
  PATH_SUFFIXES lib/cmake/LASlib
  NO_CACHE)
if(RF_LASLIB_TARGETS_RELEASE)
  file(READ "${RF_LASLIB_TARGETS_RELEASE}" _rf_laslib_targets)
  if(_rf_laslib_targets MATCHES
     "IMPORTED_LOCATION_RELEASE \"\\\${_IMPORT_PREFIX}/([^\"]+)\"")
    # The targets file lives in <prefix>/lib/cmake/LASlib
    cmake_path(GET RF_LASLIB_TARGETS_RELEASE PARENT_PATH _rf_laslib_prefix)
    cmake_path(GET _rf_laslib_prefix PARENT_PATH _rf_laslib_prefix)
    cmake_path(GET _rf_laslib_prefix PARENT_PATH _rf_laslib_prefix)
    cmake_path(GET _rf_laslib_prefix PARENT_PATH _rf_laslib_prefix)
    if(NOT EXISTS "${_rf_laslib_prefix}/${CMAKE_MATCH_1}")
      set(_rf_laslib_broken_config TRUE)
    endif()
  endif()
endif()

if(_rf_laslib_broken_config)
  message(
    STATUS
      "LASlib CMake config at ${RF_LASLIB_TARGETS_RELEASE} references a missing "
      "library; locating LASlib manually")
  find_library(
    RF_LASLIB_LIBRARY
    NAMES libLASlib.a LASlib
    HINTS "${_rf_laslib_prefix}/lib" REQUIRED)
  find_path(
    RF_LASLIB_INCLUDE_DIR lasreader.hpp
    HINTS "${_rf_laslib_prefix}/include"
    PATH_SUFFIXES LASlib REQUIRED)
  add_library(LASlib UNKNOWN IMPORTED)
  set_target_properties(
    LASlib PROPERTIES IMPORTED_LOCATION "${RF_LASLIB_LIBRARY}"
                      INTERFACE_INCLUDE_DIRECTORIES "${RF_LASLIB_INCLUDE_DIR}")
  # The sources include <LASlib/lasreader.hpp>, so also expose the parent
  cmake_path(GET RF_LASLIB_INCLUDE_DIR PARENT_PATH _rf_laslib_include_parent)
  set_property(
    TARGET LASlib
    APPEND
    PROPERTY INTERFACE_INCLUDE_DIRECTORIES "${_rf_laslib_include_parent}")
else()
  find_package(laslib CONFIG REQUIRED)
endif()
find_package(nlohmann_json CONFIG REQUIRED)
find_package(PROJ CONFIG REQUIRED)
# GDAL
find_package(GDAL CONFIG REQUIRED)

if(TARGET laslib::laslib)
  set(LASLIB_TARGET laslib::laslib)
elseif(TARGET LASlib)
  set(LASLIB_TARGET LASlib)
else()
  message(FATAL_ERROR "Could not find a usable LASlib target")
endif()

add_library("io" OBJECT ${LIBRARY_SOURCES} ${LIBRARY_HEADERS})
target_include_directories("io" PUBLIC ${LIBRARY_INCLUDES})
target_link_libraries("io" PUBLIC GDAL::GDAL ${LASLIB_TARGET} nlohmann_json::nlohmann_json fmt::fmt PRIVATE logger roofer-core)

if(DEFINED gdal_PACKAGE_FOLDER_RELEASE AND EXISTS "${gdal_PACKAGE_FOLDER_RELEASE}/res/gdal")
  install(
    DIRECTORY "${gdal_PACKAGE_FOLDER_RELEASE}/res/gdal"
    DESTINATION "share")
endif()

if(DEFINED proj_PACKAGE_FOLDER_RELEASE AND EXISTS "${proj_PACKAGE_FOLDER_RELEASE}/res")
  install(
    DIRECTORY "${proj_PACKAGE_FOLDER_RELEASE}/res/"
    DESTINATION "share/proj")
endif()
