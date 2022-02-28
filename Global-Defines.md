If you are looking for the details of the previous method follow this link:
[Old Global Defines](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Old-Global-Defines)

# WIP - Revising




## Another alternative
Support for adding compiler command-line options to a Sketch has been added to some boards. A sketch file `build_opt.h` is used to hold the command-line options. It must not contain any "C" code and must not be referenced by any `#include` statements. 
There are no dependencies to cause a rebuild. If you change `build_opt.h`, you may need to restart the Arduino IDE to get your sketch built correctly. Also, you may want to address the issue of [Overzealous Caching of `core.a`](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Overzealous-Caching-core.a)

While having non "C" code in a `.h` is a bit odd, the file having a `.h` extension allows you to edit it with the Arduino-IDE. Personally, I would prefer encapsulating the command in a "C" block comment.

# prebuild.py
This python script may be a better way to do this [GitHub Gist mhightower83/prebuild-v2.py](https://gist.github.com/mhightower83/0a26fcbf4683aee4b67c87ba56829366)
The script comments describe how to use it. I'll update this Wiki later. 
* Of concern: [Overzealous Caching of `core.a`](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Overzealous-Caching-core.a)

# Setup/Install
0. Prerequisites:
* A current version of the Arduino IDE.
* ESP8266 3rd Party Board support installed.

To get started you need to find the _platform_ folder to save `platform.local.txt` in.
You can locate that folder by doing the following steps.
* Select a board from the ESP8266 list.
* Set *Preferences* for a verbose compile,
   * From the Arduino IDE select *Edit->File->Preferences*.
   * Find the selection: *"Show verbose output during: [] compilation [] upload"*
   * Check the box for *"compilation"*
* Open a new sketch.
* Run *Verify*, (*Sketch->Verify/Compile*).
* Scroll up to the top of the Arduino IDE *message area*.
* Look for the text "Using core 'esp8266' from platform in folder"
and make note of the path. This line will be near the top, before "Detecting libraries used...".
This is the location you need to remember for saving `platform.local.txt`.

A sample of Arduino IDE *message area* text:
```
  C:\Program Files (x86)\Arduino\arduino-builder -dump-prefs ...
  C:\Program Files (x86)\Arduino\arduino-builder -compile -logger=machine ...
  Using board 'generic' from platform in folder: /home/mhightower83/Arduino/hardware/esp8266com/esp8266
> Using core 'esp8266' from platform in folder: /home/mhightower83/Arduino/hardware/esp8266com/esp8266
  Detecting libraries used...
  ...
```

1. Using the platform folder you found above, save [GitHub Gist mhightower83/prebuild-v2.py](https://gist.github.com/mhightower83/0a26fcbf4683aee4b67c87ba56829366) to the _platform path_/tools/ directory.

2. Add/Create these entries to `platform.local.txt` in the platform folder.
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
3. When used with compiler command-line option in `build.opt`, the **Aggressively cache compiled core** feature will eventually lead to bad builds. To turn this off, you need to find the location of `preferences.txt`. Using the Arduino IDE, go to _File->Preferences_. Make note of the path to `prefereces.txt`. You cannot edit the file while the Arduino IDE is running. Close all Arduino IDE windows and edit the file `preferences.txt`. Change `compiler.cache_core=true` to `compiler.cache_core=false` and save. For a longer description of the issue see [Overzealous Caching core.a](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Overzealous-Caching-core.a)
