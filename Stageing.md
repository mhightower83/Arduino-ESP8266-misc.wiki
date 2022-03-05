## Global Defines and options for a Build
To create global defines for a Sketch, create a file with a name based on your sketch's file name, followed by `.globals.h`.
For example, if the main Sketch file is called `LowWatermark.ino`, its global defines file would be `LowWatermark.ino.globals.h`.
Any defines placed in this file will be present in all modules built.

SketchName.ino.globals.h
    A global h file in the Source Sketch directory. The string SketchName is
    the actual name of the sketch. A matching copy is kept in the build path/core
    directory. The file is empty when it does not exist in the source directory.


To create global defines for your Sketch, you simply create a file by the name
`SketchName.ino.globals.h` in your Sketch's directory and place your defines in it. Note `SketchName` must be replaced with the real name of the Sketch.

This `.h` also supports embedding compiler command-line options in a block comment.

An example of `SketchName.ino.globals.h`:
```cpp
/*@create-file:build.opt@
// This comment block is an alternative to using `build_opt.h`
// If `build_opt.h` is in your sketch folder, it takes priority over this block.
-DMYDEFINE="\"Chimichangas do not exist\""
-O3
-fanalyzer
-DUMM_STATS_FULL=1
*/

#ifndef SKETCH_INO_GLOBALS_H
#define SKETCH_INO_GLOBALS_H

#if defined(__cplusplus)
// Defines kept private to .cpp modules
#pragma message("__cplusplus has been seen")
#endif

#if !defined(__cplusplus) && !defined(__ASSEMBLER__)
// Defines kept private to .c modules
#endif

#if defined(__ASSEMBLER__)
// Defines kept private to assembler modules
#endif

#endif
```