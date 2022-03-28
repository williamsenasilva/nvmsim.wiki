## Dados do Host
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

## Tests

#### SSD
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

#### Pendrive (Fat)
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

#### Pendrive (xfs)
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
