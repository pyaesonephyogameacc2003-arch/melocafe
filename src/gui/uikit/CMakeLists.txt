add_library(CemuUiKitGui STATIC
  WindowSystem.mm
  NativeKeyboard.mm
)

# NativeKeyboard.mm is compiled with -fobjc-arc below. The target-wide PCH
# is generated without that source-specific flag, which makes Clang reject
# the PCH when compiling NativeKeyboard.mm. This target is small enough that
# compiling these two Objective-C++ files without a shared PCH is preferable
# to changing ARC semantics for WindowSystem.mm.
# cemu_use_precompiled_header(CemuUiKitGui)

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
