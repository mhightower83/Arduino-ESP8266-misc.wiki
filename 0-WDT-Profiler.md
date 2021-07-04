# WIP - Staging Document for PR
# WDT and GCC Profiler
### An Overview
The problem that exists with both Hardware WDT and Soft WDT resets, there is no indication of where the processor is stuck.

This solution uses the GCC Profiler "instrument-functions" option to capture the most recent functions called. Specifically, it stores separately the last caller, callee, and Stack Pointer at each function entry and exit. GCC documentation for the "-finstrument-functions" option can be found at https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html.

~The GCC option "-finstrument-functions" can allow us to track what our sketch was last doing before a crash with Hard or Soft WDT. To do this we define functions that get called for each function entry and exit.~

The overhead is very high with this option. At the core of tracking a function being executed are the functions
`__cyg_profile_func_enter` and `__cyg_profile_func_exit`. Every function entry and exit is instrumented by the compiler with a call to the respective tracking function. This increases code size and execution time. To reduce overhead there are three ways to specify the code to exclude from the instrumentation: build options `-finstrument-functions-exclude-function-list=...` and `-finstrument-functions-exclude-file-list=...`; and function attribute `__attribute__((no_instrument_function))`

Example contents for `build_opt.h`. To set build options to use the profiler.
```
finstrument-functions
-finstrument-functions-exclude-function-list=app_entry,app_entry_custom,app_entry_redefinable,get_noextra4k_g_pcont,stack_thunk_get_refcnt,stack_thunk_get_stack_top,stack_thunk_get_stack_bot,ets_intr_unlock,ets_intr_lock,ets_post
-finstrument-functions-exclude-file-list=umm_malloc,hwdt_app_entry,core_esp8266_postmortem
```

Additional exclusions will need to be added when using functions that have critical code timing loops like I<sup>2</sup>C or high-priority interrupt routines, etc.

Various efforts are under development for specifying build options for a sketch. For now to use your `build_opt.h` file, create a `platform.local.txt` file with these lines:
```
compiler.c.extra_flags=@{build.path}/sketch/build_opt.h
recipe.hooks.prebuild.1.pattern=mkdir -p "{build.path}/sketch"
recipe.hooks.prebuild.2.pattern=bash -c "if [ ! -f {build.source.path}/build_opt.h ]; then touch {build.path}/sketch/build_opt.h; fi;"
```
### Dig A Little Deeper
The challenge with this approach is the overhead and tuning the excludes, to reduce overhead.

Reporting, we have two times that we can report a WDT reset error occurred. 
1) Hardware WDT - this must be enabled via Tools->Debug level and results are printed from `hwdt_pre_sdk_init` being called. 
2) Soft WDT - this occurs during postmortem report when `custom_crash_callback` is called`.

Both of these functions are predefined as _weak_ so that replacements can be supplied.