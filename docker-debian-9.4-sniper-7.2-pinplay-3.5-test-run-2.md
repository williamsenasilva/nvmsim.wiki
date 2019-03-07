#### run-sniper-memory-tests.sh
```bash
#!/bin/bash

DATE=`date '+%Y-%m-%d-%Hh%Mm%Ss'`

for filepath in ./c_programs/memory_issues/*.c ; do
    filename=$(basename $filepath)
    pathname="${filename%.c}"
    mkdir -p ./logs/sniper/memory_issues/$1/$DATE/$pathname 
    mkdir -p ./logs/sniper/memory_issues/$1/$DATE/$pathname/logs
done

gcc -Wall -O0 c_programs/memory_issues/01.c -o ./logs/sniper/memory_issues/$1/$DATE/01/01
gcc -Wall -O0 c_programs/memory_issues/01-a.c -o ./logs/sniper/memory_issues/$1/$DATE/01-a/01-a
# gcc -Wall -O0 c_programs/memory_issues/02.c -o ./logs/sniper/memory_issues/$1/$DATE/02/02
# gcc -Wall -O0 c_programs/memory_issues/02-a.c -o ./logs/sniper/memory_issues/$1/$DATE/02-a/02-a
gcc -Wall -O0 c_programs/memory_issues/03.c -o ./logs/sniper/memory_issues/$1/$DATE/03/03 -lpthread
gcc -Wall -O0 c_programs/memory_issues/03-a.c -o ./logs/sniper/memory_issues/$1/$DATE/03-a/03-a -lpthread
gcc -Wall -O3 c_programs/memory_issues/04.c -o ./logs/sniper/memory_issues/$1/$DATE/04/04
gcc -Wall -O3 c_programs/memory_issues/04-a.c -o ./logs/sniper/memory_issues/$1/$DATE/04-a/04-a
gcc -Wall -O3 -fno-tree-vectorize c_programs/memory_issues/05.c -o ./logs/sniper/memory_issues/$1/$DATE/05/05
gcc -Wall -O3 -fno-tree-vectorize c_programs/memory_issues/05-a.c -o ./logs/sniper/memory_issues/$1/$DATE/05-a/05-a

for filepath in ./c_programs/memory_issues/*.c ; do
    filename=$(basename $filepath)
    pathname="${filename%.c}"
    echo "running " $pathname " ..."
    run-sniper -d ./logs/sniper/memory_issues/$1/$DATE/$pathname/logs -- ./logs/sniper/memory_issues/$1/$DATE/$pathname/$pathname
    echo "running " $pathname " ... done"
done
```

#### saída
```bash
[william@odysseuss ~]$ docker run -it --rm --privileged -v $NVMSIMPATH/shared:/nvmsim/ nvmsim/debian-9.4-sniper-7.2-pinplay-3.5:1.0.0 
root@f02341053405:/nvmsim# . run-sniper-memory-tests.sh debian-9.4-sniper-7.2-pinplay-3.5
running  01-a  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)

[SNIPER] Internal exception: Segmentation fault. Access Address = 0x10

[SNIPER] End
[SNIPER] Elapsed time: 1255.06 seconds
------------------------------------------------------------
Segmentation fault. Access Address = 0x10

Backtrace:
    subsecond_time.h:operator<:267
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::sendMsg:550 (discriminator 2)
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::insertCacheBlock:1505
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::handleMsgFromDramDirectory:1772
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::handleMsgFromNetwork:470
    memory_manager_base.cc:MemoryManagerNetworkCallback:55
    network.cc:Network::netPullFromTransport:120
    sim_thread.cc:SimThread::run:40
    pthread_thread.cc:PthreadThread::spawnedThreadFunc:21
    ??:??:0
    ??:??:0
------------------------------------------------------------
running  01-a  ... done
running  01  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)

[SNIPER] Internal exception: Segmentation fault. Access Address = 0x10

[SNIPER] End
[SNIPER] Elapsed time: 968.34 seconds
------------------------------------------------------------
Segmentation fault. Access Address = 0x10

Backtrace:
    subsecond_time.h:operator<:267
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::sendMsg:550 (discriminator 2)
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::insertCacheBlock:1505
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::handleMsgFromDramDirectory:1772
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::handleMsgFromNetwork:470
    memory_manager_base.cc:MemoryManagerNetworkCallback:55
    network.cc:Network::netPullFromTransport:120
    sim_thread.cc:SimThread::run:40
    pthread_thread.cc:PthreadThread::spawnedThreadFunc:21
    ??:??:0
    ??:??:0
------------------------------------------------------------
running  01  ... done
running  03-a  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
Soma y: 100000000
[TRACE:2] -- DONE --
Soma x: 987459712
[TRACE:1] -- DONE --
Tempo: 0.000000
[TRACE:0] -- DONE --
[SNIPER] Disabling performance models
[SNIPER] Leaving ROI after 7232.81 seconds
[SNIPER] Simulated 1400.2M instructions, 1800.5M cycles, 0.78 IPC
[SNIPER] Simulation speed 193.6 KIPS (193.6 KIPS / target core - 5165.5ns/instr)
[SNIPER] Setting instrumentation mode to FAST_FORWARD
[SNIPER] End
[SNIPER] Elapsed time: 7230.26 seconds
running  03-a  ... done
running  03  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
Soma y: 100000000
[TRACE:2] -- DONE --
Soma x: 987459712
[TRACE:1] -- DONE --
Tempo: 0.000000
[TRACE:0] -- DONE --
[SNIPER] Disabling performance models
[SNIPER] Leaving ROI after 7103.87 seconds
[SNIPER] Simulated 1400.2M instructions, 1800.5M cycles, 0.78 IPC
[SNIPER] Simulation speed 197.1 KIPS (197.1 KIPS / target core - 5073.4ns/instr)
[SNIPER] Setting instrumentation mode to FAST_FORWARD
[SNIPER] End
[SNIPER] Elapsed time: 7101.36 seconds
running  03  ... done
running  04-a  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)

[SNIPER] Internal exception: Segmentation fault. Access Address = 0x10

[SNIPER] End
[SNIPER] Elapsed time: 6.79 seconds
------------------------------------------------------------
Segmentation fault. Access Address = 0x10

Backtrace:
    subsecond_time.h:operator<:267
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::sendMsg:550 (discriminator 2)
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::insertCacheBlock:1505
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::handleMsgFromDramDirectory:1772
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::handleMsgFromNetwork:470
    memory_manager_base.cc:MemoryManagerNetworkCallback:55
    network.cc:Network::netPullFromTransport:120
    sim_thread.cc:SimThread::run:40
    pthread_thread.cc:PthreadThread::spawnedThreadFunc:21
    ??:??:0
    ??:??:0
------------------------------------------------------------
running  04-a  ... done
running  04  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)

[SNIPER] Internal exception: Segmentation fault. Access Address = 0x10

[SNIPER] End
[SNIPER] Elapsed time: 5.54 seconds
------------------------------------------------------------
Segmentation fault. Access Address = 0x10

Backtrace:
    subsecond_time.h:operator<:267
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::sendMsg:550 (discriminator 2)
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::insertCacheBlock:1505
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::handleMsgFromDramDirectory:1772
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::handleMsgFromNetwork:470
    memory_manager_base.cc:MemoryManagerNetworkCallback:55
    network.cc:Network::netPullFromTransport:120
    sim_thread.cc:SimThread::run:40
    pthread_thread.cc:PthreadThread::spawnedThreadFunc:21
    ??:??:0
    ??:??:0
------------------------------------------------------------
running  04  ... done
running  05-a  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)

[SNIPER] Internal exception: Segmentation fault. Access Address = 0x10

[SNIPER] End
[SNIPER] Elapsed time: 20.33 seconds
------------------------------------------------------------
Segmentation fault. Access Address = 0x10

Backtrace:
    subsecond_time.h:operator<:267
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::sendMsg:550 (discriminator 2)
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::insertCacheBlock:1519
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::handleMsgFromDramDirectory:1772
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::handleMsgFromNetwork:470
    memory_manager_base.cc:MemoryManagerNetworkCallback:55
    network.cc:Network::netPullFromTransport:120
    sim_thread.cc:SimThread::run:40
    pthread_thread.cc:PthreadThread::spawnedThreadFunc:21
    ??:??:0
    ??:??:0
------------------------------------------------------------
running  05-a  ... done
running  05  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)

[SNIPER] Internal exception: Segmentation fault. Access Address = 0x10

[SNIPER] End
[SNIPER] Elapsed time: 15.50 seconds
------------------------------------------------------------
Segmentation fault. Access Address = 0x10

Backtrace:
    subsecond_time.h:operator<:267
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::sendMsg:550 (discriminator 2)
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::insertCacheBlock:1505
    cache_cntlr.cc:ParametricDramDirectoryMSI::CacheCntlr::handleMsgFromDramDirectory:1772
    memory_manager.cc:ParametricDramDirectoryMSI::MemoryManager::handleMsgFromNetwork:470
    memory_manager_base.cc:MemoryManagerNetworkCallback:55
    network.cc:Network::netPullFromTransport:120
    sim_thread.cc:SimThread::run:40
    pthread_thread.cc:PthreadThread::spawnedThreadFunc:21
    ??:??:0
    ??:??:0
------------------------------------------------------------
running  05  ... done
root@f02341053405:/nvmsim# 
```

#### Sniper logs: [debian-9.4-sniper-7.2-pinplay-3.5.zip](uploads/780e65a6bf119c18d37ffb8ed54b7ee2/debian-9.4-sniper-7.2-pinplay-3.5.zip)