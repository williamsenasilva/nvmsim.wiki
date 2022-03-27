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