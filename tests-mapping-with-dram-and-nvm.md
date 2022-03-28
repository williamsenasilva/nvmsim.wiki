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

#### Teste no disco
```bash
williamsena@node05:~/workspace/c_programs/real_persistent_memory$ time ./test 90
...
94371820/94371840 - pos[32918567] = (
94371821/94371840 - pos[51741722] = !
94371822/94371840 - pos[52515445] = 8
94371823/94371840 - pos[11812498] = e
94371824/94371840 - pos[27621703] = \
94371825/94371840 - pos[60448183] = x
94371826/94371840 - pos[81023169] = Z
94371827/94371840 - pos[19529541] = t
94371828/94371840 - pos[72137105] = Y
94371829/94371840 - pos[40693569] = f
94371830/94371840 - pos[38434135] = }
94371831/94371840 - pos[68253219] = u
94371832/94371840 - pos[78951787] = N
94371833/94371840 - pos[29139600] = U
94371834/94371840 - pos[88651323] = t
94371835/94371840 - pos[66375199] = .
94371836/94371840 - pos[22379488] = 8
94371837/94371840 - pos[28379767] = ]
94371838/94371840 - pos[14937235] = !
94371839/94371840 - pos[40710419] = =
94371840/94371840 - pos[77341134] = '
[INFO ] time spent: 296.900993s

real	6m14.416s
user	0m43.568s
sys	4m13.667s
```

#### Testes na NVM
```bash
williamsena@node05:/mnt/nvram0/william/real_persistent_memory$ pwd
/mnt/nvram0/william/real_persistent_memory
williamsena@node05:/mnt/nvram0/william/real_persistent_memory$ time ./test 90
...
94371820/94371840 - pos[85534009] = !
94371821/94371840 - pos[65834371] = o
94371822/94371840 - pos[62858541] = !
94371823/94371840 - pos[88387636] = Q
94371824/94371840 - pos[49491174] = $
94371825/94371840 - pos[80567649] = w
94371826/94371840 - pos[31661687] = O
94371827/94371840 - pos[55328950] = !
94371828/94371840 - pos[92431565] = L
94371829/94371840 - pos[80943831] = !
94371830/94371840 - pos[18371500] = =
94371831/94371840 - pos[28553071] = *
94371832/94371840 - pos[73426027] = X
94371833/94371840 - pos[19238616] = !
94371834/94371840 - pos[9637725] = L
94371835/94371840 - pos[34034551] = K
94371836/94371840 - pos[32363529] = w
94371837/94371840 - pos[52159944] = !
94371838/94371840 - pos[44941995] = |
94371839/94371840 - pos[57480475] = !
94371840/94371840 - pos[66625341] = }
[INFO ] time spent: 332.375155s

real	6m9.768s
user	0m45.213s
sys	4m47.502s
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

#### Testes no disco (SSD)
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

#### Testes no pendrive (Fat)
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

#### Testes no pendrive (xfs)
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
