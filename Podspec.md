``` ruby
Pod::Spec.new do |s|
  s.name             = 'libpng-apng'
  s.version          = '1.6.26'
  s.summary          = 'APNG patch provides APNG support to libpng.'
  s.description      = <<-DESC
The Animated Portable Network Graphics (APNG) is an unofficial extension of the Portable Network Graphics (PNG) format. APNG patch provides APNG support to libpng.
                       DESC
  s.homepage         = 'https://sourceforge.net/projects/libpng-apng/'
  s.license          = { :type => 'Open Source', :file => 'LICENSE' }
  s.author           = { 'libpng' => 'png-mng-implement@lists.sourceforge.net' }
  s.source           = { :git => 'https://github.com/rickytan/libpng-apng.git', :tag => s.version.to_s }
  s.requires_arc     = false
  s.ios.deployment_target = '7.0'
  s.osx.deployment_target = '10.7'
  s.prepare_command  = 'cp -v scripts/pnglibconf.h.prebuilt ./pnglibconf.h'
  s.source_files = '*.{h,c}', 'arm/*.{c,S}'
  s.exclude_files = 'example.c', 'pngtest.c', 'pngpread.c', 'pngtest.c'
  s.private_header_files = 'pngprefix.h', 'pngdebug.h', 'pnginfo.h', 'pngpriv.h', 'pngstruct.h'
  s.public_header_files = 'pnglibconf.h', 'png.h', 'pngconf.h'
  s.compiler_flags = "-DVERSION='1.6.26'", "-DPNG_ARM_NEON_API_SUPPORTED", "-DPNG_NO_CONFIG_H", "-DHAVE_DLFCN_H=1", "-DHAVE_INTTYPES_H=1", "-DHAVE_LIBZ=1", "-DHAVE_MEMORY_H=1", "-DHAVE_MEMSET=1", "-DHAVE_POW=1", "-DHAVE_STDINT_H=1", "-DHAVE_STDLIB_H=1", "-DHAVE_STRINGS_H=1", "-DHAVE_STRING_H=1", "-DHAVE_SYS_STAT_H=1", "-DHAVE_SYS_TYPES_H=1", "-DHAVE_UNISTD_H=1", "-DSTDC_HEADERS=1", "-Drestrict=__restrict"
  s.libraries = 'z'
end

```
