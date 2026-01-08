# `perf` performance measurements
Includes the C calls.
[ref](https://docs.python.org/3/howto/perf_profiling.html)

- Make sure Python is installed with frame-pointers, the JIT way is too slow.  
  `CFLAGS="-fno-omit-frame-pointer -mno-omit-leaf-frame-pointer" pyenv install <version>`
- Run your program with perf.  
  `perf record -g python -X perf <python command>`
- Show the profile data.  
  `perf report`