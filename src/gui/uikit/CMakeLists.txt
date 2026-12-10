add_library(CemuUiKitGui STATIC
  WindowSystem.mm
  NativeKeyboard.mm
)

# NativeKeyboard.mm is compiled with -fobjc-arc below. The target-wide PCH
# is generated without that source-specific flag, which makes Clang reject
# the PCH when compiling NativeKeyboard.mm. Disable PCH explicitly for this
# target so inherited/global PCH settings cannot add -include cmake_pch.
set_target_properties(CemuUiKitGui PROPERTIES
  DISABLE_PRECOMPILE_HEADERS ON
)

target_link_libraries(CemuUiKitGui PRIVATE
  CemuCommon
  CemuResource
  CemuConfig
  libzip::zip
  ZArchive::zarchive
  CemuComponents
  pugixml::pugixml
  CemuCafe
  "-framework QuartzCore"
  "-framework UIKit"
  PUBLIC
  CURL::libcurl
)

if(ENABLE_SDL)
  target_link_libraries(CemuUiKitGui PRIVATE SDL3::SDL3)
endif()

set_source_files_properties(NativeKeyboard.mm PROPERTIES COMPILE_OPTIONS "-fobjc-arc")
