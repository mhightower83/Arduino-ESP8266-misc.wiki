## Focusing on PR#1442
It looks like the topic of providing more advanced build options in the Arduino IDE was ongoing long before I started using it 4 years ago and after an initial search, made my own solution to handle global defines. 
So 3.5 years later I search again. Maybe it is the Dyslexia/ADHD, I could not get a clear picture of what is what and where things are going or if they really are going anywhere. With that said, this comment only considers the immediate contents of https://github.com/stm32duino/Arduino_Core_STM32/pull/1442#issue-942145032.

Observations of `build_opt.h` in PR#1442
* To hold the command-line options, the sketch folder optionally contains the `build_opt.h` file.
* It must not contain any "C" code and must not be referenced by any `#include` statements. 
* At build time, `build_opt.h` in the source sketch folder is copied to the build sketch folder as **`build.opt`**. 
* There are no global dependencies to respond to `build_opt.h` changes.
* If you change `build_opt.h`, you may need to restart the Arduino IDE to get a good build.
* After global dependencies are addressed, need to address the issue of the default, "Aggressively cache compiled core".
* While having non "C" code in a `.h` is a bit odd, the file having a `.h` extension allows you to edit it with the Arduino-IDE.

An easy solution for a global dependency is to create a proxy .h file to use with @d-a-v's `-include ...` suggestion. The proxy file is updated each time a new version of `build.opt` is written.

To confirm the ideas expressed above work, I updated your script and expanded on the thoughts in PR#1442. Plus, added dependency support.

<details>
  <summary>Revised script:</summary>

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
#
# prebuild.py — This script manages updates to build.opt in the build directory
# with changes from build_opt.h in the Sketch directory.
#
# Copy build_opt.h from the source sketch folder to build.opt in the build
# sketch folder. If source sketch folder does not have a build_opt.h file,
# create am empty build_opt.h files in the build sketch folder.
#
# For dependencies to work, maintain timestamp on a proxy .h file for build.opt.
#
# Written by brainelectronics, 2021.
#
# Update by M Hightower, 2022.
#
"""
"Aggressively cache compiled core" must be turned off for a reliable build process.
In ~/.arduino15/Preferences.txt, to disable the feature:
  compiler.cache_core=false

Reference:
https://forum.arduino.cc/t/no-aggressively-cache-compiled-core-in-ide-1-8-15/878954/2
"""

"""
# Updates or Additions for platform.txt or platform.local.txt

runtime.tools.prebuild={runtime.platform.path}/tools/prebuild.py

build.opt.source.path={build.source.path}/build_opt.h
build.opt.path={build.path}/sketch/build.opt
build_opt.proxy.path={build.path}/sketch/PROXY.build_opt.h

recipe.hooks.prebuild.2.pattern="{runtime.tools.python3.path}/python3" "{runtime.tools.prebuild}" "{build.opt.source.path}" "{build.opt.path}" "{build_opt.proxy.path}"

compiler.cpreprocessor.flags=-D__ets__ -DICACHE_FLASH -U__STRICT_ANSI__ -D_GNU_SOURCE @{build.opt.path} -include "{build_opt.proxy.path}" "-I{compiler.sdk.path}/include" "-I{compiler.sdk.path}/{build.lwip_include}" "-I{compiler.libc.path}/include" "-I{build.path}/core"
"""
import os
import sys
from shutil import copyfile

def main():
    if len(sys.argv) == 4:
        src_build_opt_path = sys.argv[1]
        dst_build_opt_path = sys.argv[2]
        dst_build_opt_proxy_path = sys.argv[3]

        build_path_sketch, not_used = os.path.split(dst_build_opt_path)

        if not os.path.exists(build_path_sketch):
            os.makedirs(build_path_sketch)

        # Conditionally copy a newer build_opt.h from source directory to the
        # build/sketch directory as build.opt. When build_opt.h does not exist
        # in the source  directory, create an empty build.opt file in the
        # build/sketch directory.
        if os.path.exists(src_build_opt_path):
            if (os.path.exists(dst_build_opt_path)) and \
            (os.path.getmtime(dst_build_opt_path) >= os.path.getmtime(src_build_opt_path)):
                # only copy newer file - do nothing, all is good
                print("Using sketch compiler command-line options in " + dst_build_opt_path)
            else:
                # The new copy gets stamped with the current time, just as other
                # files copied by `arduino-builder`.
                copyfile(src_build_opt_path, dst_build_opt_path)
                open(dst_build_opt_proxy_path, 'w').close()
                print("Updated sketch compiler command-line options in " + dst_build_opt_path)
        else: # The Sketch currently does not have a build_opt.h.
            if os.path.exists(dst_build_opt_path) and \
            os.path.getsize(dst_build_opt_path) == 0:
                # All done, the Sketch has not changed.
                pass
            else:
                # Place holder - Create an empty `build.opt` to satisfy the
                # `@file` parameter. Create proxy .h to track changes to
                # `build.opt`. This will help trigger dependency builds.
                open(dst_build_opt_path, 'w').close()
                open(dst_build_opt_proxy_path, 'w').close()

    else:
        print("Wrong argument count")
        print("  All arguments FQFN. Source path build_opt.h, Build path build.opt, Build path PROXY.build_opt.h")
        sys.exit(1)

if __name__ == '__main__':
    sys.exit(main())
```
</details>

## Aggressive Caching of `core.a`
A compiler command-line option file and the **Aggressively cache compiled core** feature does not work well together.
For the case of `build.opt` in the build sketch folder, `build.opt` can contain defines that require `core.a` to be recompiled. When multiple Sketches are open, they can no longer reliably share one cached `core.a`. (Looks like) The 1st Sketch to be built has its version of `core.a` cached. Other sketches will get this cached version for their builds.

To see the issue:
1. Close all Arduino IDE windows and do a fresh start of Arduino IDE.
2. Do _File->New_, then click on _Verify_. Wait for the build to complete.
3. Create another new sketch add this example code:
```cpp
#include <umm_malloc/umm_malloc.h>
void setup() {
  Serial.begin(115200);
  delay(200);
  Serial.printf("\r\nRunning on empty\r\n\r\n");
  Serial.printf("Heap Low Watermark %u\r\n", umm_free_heap_size_min());
}
void loop() {}
```
4. Add _New Tab_ `build_opt.h` with the following:
```
-DUMM_STATS_FULL=1
```
5. Click on _Verify_. The build will fail.

To use a compiler command-line option file reliably, you need to set `compiler.cache_core=false`. Then each sketch will maintain its _own_ copy of `core.a`. The alternative when using `compiler.cache_core=true`, is to close all Arduino IDE sketch windows. Start and run _only_ one instance of the IDE, while building a Sketch that uses `build.opt`.