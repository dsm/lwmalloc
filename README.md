# LWMalloc: A Lightweight Dynamic Memory Allocator for Resource-Constrained Environments

LWMalloc is a dynamic memory allocator for resource-constrained systems. It can be injected at runtime to replace malloc/calloc/realloc/free via LD_PRELOAD.

## CITATION
----------------------------------------------------------------------
If you use LWMalloc in your research, please cite the following paper:

Kim, Taehyeon, and Hwajung Kim. "LWMalloc: A Lightweight Dynamic Memory Allocator for Resource-Constrained Environments." *IEEE Internet of Things Journal*, 2025.  
DOI: https://doi.org/10.1109/JIOT.2025.3541247

BibTeX:
```bibtex
@article{kim2025lwmalloc,
  author  = {Kim, Taehyeon and Kim, Hwajung},
  title   = {LWMalloc: A Lightweight Dynamic Memory Allocator for Resource-Constrained Environments},
  journal = {IEEE Internet of Things Journal},
  year    = {2025},
  doi     = {10.1109/JIOT.2025.3541247}
}
```

## FILES
----------------------------------------------------------------------
- lwmalloc.c : allocator implementation
- Makefile   : build script (produces a shared object)

## BUILD
----------------------------------------------------------------------
```bash
make
# Output: lwmalloc.so
```

## USE AT RUNTIME (LD_PRELOAD)
----------------------------------------------------------------------
Per-process:
```bash
LD_PRELOAD=/absolute/or/relative/path/to/lwmalloc.so your_program [args]
```

Session-wide:
```bash
export LD_PRELOAD=/absolute/path/to/lwmalloc.so
your_program [args]
unset LD_PRELOAD
```

Tip: Prefer an absolute path for LD_PRELOAD.

## QUICK TEST
----------------------------------------------------------------------
A simple test program (test.c) is included in this repository.

1) Build the test:
```bash
gcc -O2 -o test test.c
```

2) Run the test with LWMalloc preloaded:
```bash
LD_PRELOAD=./lwmalloc.so ./test
```

## NOTES & LIMITATIONS
----------------------------------------------------------------------
- Static binaries and some setuid programs may ignore LD_PRELOAD due to loader/security policies.
- Do not preload multiple user-space allocators at the same time.
- If behavior is unexpected, unset LD_PRELOAD and re-run to compare against the system allocator.
