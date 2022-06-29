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

# TODO: Este teste deu Segmentation fault
$ make mmap-perf-aleatory MEMSIZE=18000
perf stat -B -e LLC-store-misses,LLC-load-misses ./test_mmap 18000 1  2> mmap-perf-aleatory-18000mb.out
```

#### mmap-perf-aleatory-18mb.out
```bash
Performance counter stats for './test_mmap 18 1':

            80,798      LLC-store-misses                                            
         2,271,093      LLC-load-misses                                             

       0.589460557 seconds time elapsed

       0.576686000 seconds user
       0.008009000 seconds sys
```

#### mmap-perf-aleatory-180mb.out
```bash
Performance counter stats for './test_mmap 180 1':

           862,710      LLC-store-misses                                            
       169,369,348      LLC-load-misses                                             

       6.664311322 seconds time elapsed

       6.606899000 seconds user
       0.055990000 seconds sys
```

#### mmap-perf-aleatory-1800mb.out
```bash
Performance counter stats for './test_mmap 1800 1':

         7,958,838      LLC-store-misses                                            
     1,870,443,547      LLC-load-misses                                             

      75.323664505 seconds time elapsed

      74.884682000 seconds user
       0.423935000 seconds sys
```

#### mmap-perf-aleatory-18000mb.out
```bash
# TODO: Este teste deu Segmentation fault
./test_mmap: Segmentation fault

 Performance counter stats for './test_mmap 18000 1':

         8,606,791      LLC-store-misses                                            
            91,940      LLC-load-misses                                             

       6.343462782 seconds time elapsed

       5.653521000 seconds user
       0.531766000 seconds sys
```

