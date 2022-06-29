## Acessos sequenciais

#### Execuções
```bash
$ make mmap-perf-aleatory MEMSIZE=18
perf stat -B -e LLC-store-misses,LLC-load-misses ./test_mmap 18 1  2> mmap-perf-aleatory-18mb.out
[INFO] sum: 1272425222
      MODE               MEMORY (MB)       TIME SPENT READ (s)      TIME SPENT WRITE (s)                     LOCAL
  Aleatory                        18                      0.51                      0.07                    Memory

$ make mmap-perf-aleatory MEMSIZE=180
perf stat -B -e LLC-store-misses,LLC-load-misses ./test_mmap 180 1  2> mmap-perf-aleatory-180mb.out
[INFO] sum: 12724049408
      MODE               MEMORY (MB)       TIME SPENT READ (s)      TIME SPENT WRITE (s)                     LOCAL
  Aleatory                       180                      6.01                      0.65                    Memory

$ make mmap-perf-aleatory MEMSIZE=1800
perf stat -B -e LLC-store-misses,LLC-load-misses ./test_mmap 1800 1  2> mmap-perf-aleatory-1800mb.out
[INFO] sum: 127246468132
      MODE               MEMORY (MB)       TIME SPENT READ (s)      TIME SPENT WRITE (s)                     LOCAL
  Aleatory                      1800                     69.87                      5.42                    Memory

# TODO: Este teste encerra sem aviso
$ make mmap-perf-aleatory MEMSIZE=18000
perf stat -B -e LLC-store-misses,LLC-load-misses ./test_mmap 18000 1  2> mmap-perf-aleatory-18000mb.out
```