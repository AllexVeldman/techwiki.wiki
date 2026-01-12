# `perf` performance measurements
Includes the C calls.
[ref](https://docs.python.org/3/howto/perf_profiling.html)

- Make sure Python is installed with frame-pointers, the JIT way is too slow.  
  `CFLAGS="-fno-omit-frame-pointer -mno-omit-leaf-frame-pointer" pyenv install <version>`
- Run your program with perf.  
  `perf record -g python -X perf <python command>`
- Show the profile data.  
  `perf report`

# PyO3
When compiling PyO3, it looks for which `libpython` to link to.
When building your package using `maturin`, linking is disabled, breaking binaries, tests, and examples.
[ref](https://pyo3.rs/main/building-and-distribution#the-pyo3_build_extension_module-environment-variable)

To inspect the location where PyO3 is looking, run `PYO3_PRINT_CONFIG=1 cargo b` and check the `lib_dir` value.

To inspect the lib_dir of a specific python executable:  
`python -c 'import sysconfig; print(sysconfig.get_config_var("LIBDIR"))'`

If these don't match, something is wrong.
