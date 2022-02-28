[Old Global Defines](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Old-Global-Defines)

# WIP - Revising




## Another alternative
Support for adding compiler command-line options to a Sketch has been added to some boards. A sketch file `build_opt.h` is used to hold the command-line options. It must not contain any "C" code and must not be referenced by any `#include` statements. 
There are no dependencies to cause a rebuild. If you change `build_opt.h`, you may need to restart the Arduino IDE to get your sketch built correctly. Also, you may want to address the issue of [Overzealous Caching of `core.a`](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Overzealous-Caching-core.a)

While having non "C" code in a `.h` is a bit odd, the file having a `.h` extension allows you to edit it with the Arduino-IDE. Personally I would prefer encapsulating the command in a "C" block comment.

# prebuild.py
This python script may be a better way to do this [gist mhightower83/prebuild-v2.py](https://gist.github.com/mhightower83/0a26fcbf4683aee4b67c87ba56829366)
The script comments describe how to use it. I'll update this Wiki later. 
* Of concern: [Overzealous Caching of `core.a`](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Overzealous-Caching-core.a)

# Installing
Save [gist mhightower83/prebuild-v2.py](https://gist.github.com/mhightower83/0a26fcbf4683aee4b67c87ba56829366) in the ??/tools directory.

Add these entries to `platform.local.txt`
```
runtime.tools.prebuild={runtime.platform.path}/tools/prebuild-V2.py

build.opt.source.path={build.source.path}/build_opt.h
build.opt.path={build.path}/custom/build.opt
build_opt.proxy.path={build.path}/custom/PROXY.build_opt.h
globals.h.name={build.project_name}.globals.h

sketchbook.globals.h.path=
# If a sketchbook global inlcude is desired it can be added through
# platform.local.txt Specify full path from home directory
# Example: sketchbook.globals.h.path=Arduino/include/ide_globals.h

recipe.hooks.prebuild.2.pattern="{runtime.tools.python3.path}/python3" "{runtime.tools.prebuild}" "{build.opt.source.path}" "{build.opt.path}" "{build_opt.proxy.path}" "{globals.h.name}" "{sketchbook.globals.h.path}"

compiler.cpreprocessor.flags=-D__ets__ -DICACHE_FLASH -U__STRICT_ANSI__ -D_GNU_SOURCE @{build.opt.path} "-I{compiler.sdk.path}/include" "-I{compiler.sdk.path}/{build.lwip_include}" "-I{compiler.libc.path}/include" "-I{build.path}/core"
```
