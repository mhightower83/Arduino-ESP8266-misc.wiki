# WIP - Staging Document for PR
# WDT and GCC Profiler
### An Overview
The problem that exists with both Hardware WDT and Soft WDT resets, there is no indication of where the processor is stuck.

This solution uses the GCC Profiler "instrument-functions" option to capture the most recent functions called. Specifically, it stores separately the last caller, callee, and Stack Pointer at each function entry and exit. GCC documentation for the "-finstrument-functions" option can be found at https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html.

The overhead is very high with this option. At the core of tracking a function being executed are the functions
`__cyg_profile_func_enter` and `__cyg_profile_func_exit`. Every function entry and exit is instrumented by the compiler with a call to the respective tracking function. This increases code size and execution time. To reduce overhead there are three ways to specify the code to exclude from the instrumentation: build options `-finstrument-functions-exclude-function-list=...` and `-finstrument-functions-exclude-file-list=...`; and function attribute `__attribute__((no_instrument_function))`

Example contents for `build_opt.txt`. To set build options to use the profiler.
```
finstrument-functions
-finstrument-functions-exclude-function-list=app_entry,app_entry_custom,app_entry_redefinable,get_noextra4k_g_pcont,stack_thunk_get_refcnt,stack_thunk_get_stack_top,stack_thunk_get_stack_bot,ets_intr_unlock,ets_intr_lock,ets_post
-finstrument-functions-exclude-file-list=umm_malloc,hwdt_app_entry,core_esp8266_postmortem
```

Additional exclusions will need to be added when using functions that have critical code timing loops like I<sup>2</sup>C or high-priority interrupt routines, etc.

Various efforts are under development for specifying build options for a sketch. For now to use your `build_opt.txt` file, create a `platform.local.txt` file with these lines:
```
custom.flags_txt.name=build_opt.txt
custom.source.path.linux={build.source.path}/
custom.flags_txt.source.pathname={custom.source.path}{custom.flags_txt.name}
custom.flags_txt.build.pathname={custom.build.path}{custom.flags_txt.name}
compiler.c.extra_flags=-include "{custom.flags_txt.build.pathname}.h" @{custom.flags_txt.build.pathname}

recipe.hooks.prebuild.11.pattern=mkdir -p "{custom.build.path}"
recipe.hooks.prebuild.14.pattern=bash -c "if [   -f {custom.flags_txt.source.pathname}  ]; then if [ {custom.flags_txt.source.pathname} -nt {custom.flags_txt.build.pathname} ]; then cp -u {custom.flags_txt.source.pathname} {custom.flags_txt.build.pathname}; touch {custom.flags_txt.build.pathname}.h; fi; fi;"
recipe.hooks.prebuild.17.pattern=bash -c "if [ ! -f {custom.flags_txt.source.pathname}  ]; then if [ -s {custom.flags_txt.build.pathname} ]; then rm {custom.flags_txt.build.pathname}; touch {custom.flags_txt.build.pathname} {custom.flags_txt.build.pathname}.h; fi; fi;"
recipe.hooks.prebuild.20.pattern=bash -c "if [ ! -f {custom.flags_txt.build.pathname}   ]; then touch -t 170001010000 {custom.flags_txt.build.pathname}; fi;"
recipe.hooks.prebuild.21.pattern=bash -c "if [ ! -f {custom.flags_txt.build.pathname}.h ]; then touch -t 170001010000 {custom.flags_txt.build.pathname}.h; fi;"
```
### Dig A Little Deeper
The challenge with this approach is the overhead and tuning the excludes, to reduce overhead.

Reporting, we have two times that we can report a WDT reset error occurred. 
1) Hardware WDT - this must be enabled from the Arduino IDE Tools->Debug Level and results are printed from `hwdt_pre_sdk_init` being called. This call is made early during the startup process before any substantial initialization occurs that would overwrite interesting information.
2) Soft WDT - this occurs during postmortem report when `custom_crash_callback` is called`. If you already have a `custom_crash_callback` you will need to disable it for this debugging session.

Both of these functions are predefined as _weak_ so that replacements can be supplied.