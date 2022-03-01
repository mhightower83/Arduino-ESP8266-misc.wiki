DRAFT
Looks like my Dyslexia/ADHC and the unexpected were getting in the of following the changes described. 

1. The sketch folder optionally has a `build_opt.the file. At build time this file is copied to the build sketch folder as **`build.opt`**. 
2. There are no global dependencies to trigger a complete rebuild, when `build.opt` is changed.
3. 
Support for adding compiler command-line options to a Sketch has been added to some platforms. A sketch file `build_opt.h` is used to hold the command-line options. It must not contain any "C" code and must not be referenced by any `#include` statements. 
There are no dependencies to cause a rebuild. If you change `build_opt.h`, you may need to restart the Arduino IDE to get your sketch built correctly. Also, you may want to address the issue of [Overzealous Caching of `core.a`](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Overzealous-Caching-core.a)

While having non "C" code in a `.h` is a bit odd, the file having a `.h` extension allows you to edit it with the Arduino-IDE.

