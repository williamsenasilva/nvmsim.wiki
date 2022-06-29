#### CPU
```bash
$ lscpu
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
CPU MHz:                         800.812
CPU max MHz:                     3600.0000
CPU min MHz:                     800.0000
BogoMIPS:                        6000.00
Virtualization:                  VT-x
L1d cache:                       576 KiB
L1i cache:                       384 KiB
L2 cache:                        15 MiB
L3 cache:                        18 MiB
NUMA node0 CPU(s):               0-23
```

#### MEMORY
```bash
$ free -h
              total        used        free      shared  buff/cache   available
Mem:          125Gi       550Mi       123Gi       1.0Mi       1.4Gi       123Gi
Swap:          57Gi          0B        57Gi
```

#### DISK
```bash
$ df -h
Filesystem                      Size  Used Avail Use% Mounted on
udev                             63G     0   63G   0% /dev
tmpfs                            13G  1.9M   13G   1% /run
/dev/sda2                        98G   13G   81G  14% /
tmpfs                            63G     0   63G   0% /dev/shm
tmpfs                           5.0M     0  5.0M   0% /run/lock
tmpfs                            63G     0   63G   0% /sys/fs/cgroup
/dev/loop0                       56M   56M     0 100% /snap/core18/2253
/dev/sda3                       976M  208M  702M  23% /boot
/dev/sda4                       731G  600M  693G   1% /home-ext
/dev/sda1                       511M  5.3M  506M   2% /boot/efi
/dev/loop1                       56M   56M     0 100% /snap/core18/2284
/dev/loop2                       62M   62M     0 100% /snap/core20/1361
/dev/loop3                       68M   68M     0 100% /snap/lxd/22526
/dev/loop4                       44M   44M     0 100% /snap/snapd/14978
/dev/loop5                       68M   68M     0 100% /snap/lxd/21835
/dev/loop6                       62M   62M     0 100% /snap/core20/1328

$ fdisk -l
fdisk: cannot open /dev/loop0: Permission denied
fdisk: cannot open /dev/loop1: Permission denied
fdisk: cannot open /dev/loop2: Permission denied
fdisk: cannot open /dev/loop3: Permission denied
fdisk: cannot open /dev/loop4: Permission denied
fdisk: cannot open /dev/loop5: Permission denied
fdisk: cannot open /dev/loop6: Permission denied
fdisk: cannot open /dev/sda: Permission denied
fdisk: cannot open /dev/pmem0: Permission denied

sudo fdisk -l
[sudo] password for williamsena: 
williamsena is not in the sudoers file.  This incident will be reported.
```
