## Testes - host remoto

#### Hardware
```bash
williamsena@node05:~/workspace/c_programs/real_persistent_memory$ lscpu
Architecture:                    x86_64
CPU op-mode(s):                  32-bit, 64-bit
Byte Order:                      Little Endian
Address sizes:                   46 bits physical, 57 bits virtual
CPU(s):                          24
On-line CPU(s) list:             0-23
Thread(s) per core:              2
Core(s) per socket:              12
Socket(s):                       1
NUMA node(s):                    1
Vendor ID:                       GenuineIntel
CPU family:                      6
Model:                           106
Model name:                      Intel(R) Xeon(R) Gold 5317 CPU @ 3.00GHz
Stepping:                        6
Frequency boost:                 enabled
CPU MHz:                         801.213
CPU max MHz:                     3600.0000
CPU min MHz:                     800.0000
BogoMIPS:                        6000.00
Virtualization:                  VT-x
L1d cache:                       576 KiB
L1i cache:                       384 KiB
L2 cache:                        15 MiB
L3 cache:                        18 MiB
NUMA node0 CPU(s):               0-23
Vulnerability Itlb multihit:     Not affected
Vulnerability L1tf:              Not affected
Vulnerability Mds:               Not affected
Vulnerability Meltdown:          Not affected
Vulnerability Spec store bypass: Mitigation; Speculative Store Bypass disabled via prctl and seccomp
Vulnerability Spectre v1:        Mitigation; usercopy/swapgs barriers and __user pointer sanitization
Vulnerability Spectre v2:        Mitigation; Enhanced IBRS, IBPB conditional, RSB filling
Vulnerability Srbds:             Not affected
Vulnerability Tsx async abort:   Not affected
Flags:                           fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant
                                 _tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 x
                                 tpr pdcm pcid dca sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb cat_l3 invpcid_sin
                                 gle ssbd mba ibrs ibpb stibp ibrs_enhanced tpr_shadow vnmi flexpriority ept vpid ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid cqm rdt_a avx512
                                 f avx512dq rdseed adx smap avx512ifma clflushopt clwb intel_pt avx512cd sha_ni avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves cqm_llc cqm_occup_llc cqm_mbm
                                 _total cqm_mbm_local wbnoinvd dtherm ida arat pln pts avx512vbmi umip pku ospke avx512_vbmi2 gfni vaes vpclmulqdq avx512_vnni avx512_bitalg tme avx512_vpopcn
                                 tdq rdpid md_clear pconfig flush_l1d arch_capabilities
``` 

## Testes com escritas

#### Teste 1 - Mapeamento na memória DRAM
```bash
$ ./test 18000 
 Size Memory       Time Spent (R)       Time Spent (W)                  Sum
      1616MB               58.31s                4.85s         114238876260
```

#### Teste 2 - Mapeamento no disco
```bash
$ ./test 18000 /home/williamsena/workspace/c_programs/real_persistent_memory/pagefile_william
 Size Memory       Time Spent (R)       Time Spent (W)                  Sum
      1616MB               60.13s                9.62s         114239294808
```

#### Teste 3 - Mapeamento na memória NVM
```bash
$ ./test 18000 /mnt/nvram0/pagefile_william
 Size Memory       Time Spent (R)       Time Spent (W)                  Sum
      1616MB              181.63s                5.14s         114238264893
```

## New
Realizei algumas modificações para poder testar:
teste 1 - mapeamento na memória
teste 2 - mapeamento no  disco 
teste 3 - mapeamento na memória persistente

Eu esperava que:
teste 1 - fosse o mais rápido de todos (Sim, foi mesmo)
teste 2 - fosse mais lento que teste 3 (Não, foi 3x menor)

Os cálculos de tempo só levam em consideração as leituras aleatórias

**Teste 1**
```bash
# mmap 180MB na memória
$ ./test 180
[INFO ] size memory: 180M | time spent: 5.73s | sum: 12724680557

# mmap 180MB no disco
$ ./test 180 /home/williamsena/pagefile_william
[INFO ] size memory: 180M | time spent: 6.35s | sum: 12724370962

# mmap 180MB na memória persistente
$ ./test 180 /mnt/nvram0/pagefile_william
[INFO ] size memory: 180M | time spent: 18.67s | sum: 12725329680
```

**Teste 2**
```bash
# mmap 1.6GB na memória
$ ./test 18000 
[INFO ] size memory: 1616M | time spent: 59.81s | sum: 114237848274

# mmap 1.6GB no disco
$ ./test 18000 /home/williamsena/pagefile_william
[INFO ] size memory: 1616M | time spent: 60.05s | sum: 114238335946

# mmap 1.6GB na memória persistente
$ ./test 18000 /mnt/nvram0/pagefile_william 
[INFO ] size memory: 1616M | time spent: 181.83s | sum: 114237328674
```

## Old

####
```bash
williamsena@node05:dd if=/dev/zero of=/mnt/nvram0/william/real_persistent_memory/page bs=1048576 count=100
```

#### Teste no disco
```bash
williamsena@node05:~/workspace/c_programs/real_persistent_memory$  make
gcc test-mmap.c -g -O0 -o test
williamsena@node05:~/workspace/c_programs/real_persistent_memory$ time ./test 180
[INFO ] time spent: 5.857342s | sum: 12724937240

real	0m6.497s
user	0m6.431s
sys	0m0.060s

williamsena@node05:~/workspace/c_programs/real_persistent_memory$ time ./test 360
[INFO ] time spent: 12.594929s | sum: 25448972047

real	0m13.780s
user	0m13.686s
sys	0m0.088s
```

#### Testes na NVM
```bash
williamsena@node05:/mnt/nvram0/william/real_persistent_memory$ make
gcc test-mmap.c -g -O0 -o test
williamsena@node05:/mnt/nvram0/william/real_persistent_memory$ time ./test 180
[INFO ] time spent: 5.886666s | sum: 12724981762

real	0m6.545s
user	0m6.480s
sys	0m0.064s

williamsena@node05:/mnt/nvram0/william/real_persistent_memory$ time ./test 360
[INFO ] time spent: 12.584353s | sum: 25449469722

real	0m13.796s
user	0m13.714s
sys	0m0.080s
```

## Testes no host local

#### Hardware
```bash
[william@blackpanther c]$ lscpu
Arquitetura:                  x86_64
  Modo(s) operacional da CPU: 32-bit, 64-bit
  Tamanhos de endereço:       36 bits physical, 48 bits virtual
  Ordem dos bytes:            Little Endian
CPU(s):                       8
  Lista de CPU(s) on-line:    0-7
ID de fornecedor:             GenuineIntel
  Nome do modelo:             Intel(R) Core(TM) i7-2670QM CPU @ 2.20GHz
    Família da CPU:           6
    Modelo:                   42
    Thread(s) per núcleo:     2
    Núcleo(s) por soquete:    4
    Soquete(s):               1
    Step:                     7
    CPU MHz máx.:             3100,0000
    CPU MHz mín.:             800,0000
    BogoMIPS:                 4390.21
    Opções:                   fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ht tm pbe syscall nx rdtscp lm constant_tsc arch_perf
                              mon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic
                               popcnt tsc_deadline_timer aes xsave avx lahf_lm epb pti ssbd ibrs ibpb stibp tpr_shadow vnmi flexpriority ept vpid xsaveopt dtherm ida arat pln pts md_clear fl
                              ush_l1d
Recursos de virtualização:    
  Virtualização:              VT-x
Caches (soma de todos):       
  L1d:                        128 KiB (4 instâncias)
  L1i:                        128 KiB (4 instâncias)
  L2:                         1 MiB (4 instâncias)
  L3:                         6 MiB (1 instância)
NUMA:                         
  Nó(s) de NUMA:              1
  CPU(s) de nó0 NUMA:         0-7
Vulnerabilidades:             
  Itlb multihit:              KVM: Mitigation: VMX disabled
  L1tf:                       Mitigation; PTE Inversion; VMX conditional cache flushes, SMT vulnerable
  Mds:                        Mitigation; Clear CPU buffers; SMT vulnerable
  Meltdown:                   Mitigation; PTI
  Spec store bypass:          Mitigation; Speculative Store Bypass disabled via prctl
  Spectre v1:                 Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  Spectre v2:                 Mitigation; Retpolines, IBPB conditional, IBRS_FW, STIBP conditional, RSB filling
  Srbds:                      Not affected
  Tsx async abort:            Not affected
```

#### Testes no disco (SSD) - TODO: refazer
```bash
william@blackpanther c]$ pwd
/home/william/workspace/knowledge/src/c
william@blackpanther c]$ time ./test 30
...
31457272/31457280 - pos[6617852] = !
31457273/31457280 - pos[13985905] = !
31457274/31457280 - pos[9091493] = G
31457275/31457280 - pos[29079707] = !
31457276/31457280 - pos[10574884] = f
31457277/31457280 - pos[29871495] = O
31457278/31457280 - pos[1524533] = !
31457279/31457280 - pos[30314016] = !
31457280/31457280 - pos[4811180] = '
[INFO ] time spent: 146.274382s

real	4m37,205s
user	0m50,239s
sys	1m36,222s
```

#### Testes no pendrive (Fat) - TODO: refazer
```bash
[william@blackpanther c]$ sudo mount /dev/sdb /mnt/pendrive/ -o umask=000
[william@blackpanther c]$ cp my-example-mmap.c /mnt/pendrive/
[william@blackpanther c]$ cd /mnt/pendrive/
[william@blackpanther pendrive]$ gcc my-example-mmap.c -o test
[william@blackpanther pendrive]$ time ./test 30
...
31457270/31457280 - pos[22538223] = )
31457271/31457280 - pos[25132718] = 5
31457272/31457280 - pos[306168] = b
31457273/31457280 - pos[3498334] = w
31457274/31457280 - pos[12356339] = !
31457275/31457280 - pos[19258502] = _
31457276/31457280 - pos[23985435] = X
31457277/31457280 - pos[2076341] = !
31457278/31457280 - pos[13310642] = !
31457279/31457280 - pos[3805329] = !
31457280/31457280 - pos[9561718] = !
[INFO ] time spent: 143.874058s

real	4m25,798s
user	0m49,463s
sys	1m34,583s
```

#### Testes no pendrive (xfs) - TODO: concluir
```bash
[william@blackpanther c]$ sudo umount /mnt/pendrive/
[william@blackpanther c]$ sudo mkfs -t xfs -f /dev/sdb 
meta-data=/dev/sdb               isize=512    agcount=4, agsize=245760 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=0 inobtcount=0
data     =                       bsize=4096   blocks=983040, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=2560, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0

[william@blackpanther c]$ sudo mount -t xfs -o dax /dev/sdb /mnt/pendrive/ -o umask=000
mount: /mnt/pendrive: tipo de sistema de arquivos incorreto, opção inválida, superbloco inválido em /dev/sdb, página de código ou programa auxiliar faltando ou outro erro.

[william@blackpanther mnt]$ sudo fdisk -l
Disco /dev/sdb: 3,75 GiB, 4026531840 bytes, 7864320 setores
Modelo de disco: UDisk           
Unidades: setor de 1 * 512 = 512 bytes
Tamanho de setor (lógico/físico): 512 bytes / 512 bytes
Tamanho E/S (mínimo/ótimo): 512 bytes / 512 bytes
```
