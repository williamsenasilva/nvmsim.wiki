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
running  01-a  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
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
[SNIPER] End
[SNIPER] Elapsed time: 410.45 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 399.15 seconds
running  01  ... done
running  03-a  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[TRACE:2] -- DONE --
[TRACE:1] -- DONE --
Soma y: 100000000
Soma x: 987459712
Tempo: 0.000000
[TRACE:0] -- DONE --
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
[SNIPER] Disabling performance models
[SNIPER] Leaving ROI after 2479.19 seconds
[SNIPER] Simulated 1400.2M instructions, 1800.5M cycles, 0.78 IPC
[SNIPER] Simulation speed 564.8 KIPS (564.8 KIPS / target core - 1770.6ns/instr)
[SNIPER] Setting instrumentation mode to FAST_FORWARD
[SNIPER] End
[SNIPER] Elapsed time: 2478.40 seconds
running  03-a  ... done
running  03  ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[TRACE:2] -- DONE --
[TRACE:1] -- DONE --
Soma y: 100000000
Soma x: 987459712
Tempo: 0.000000
[TRACE:0] -- DONE --
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
[SNIPER] Disabling performance models
[SNIPER] Leaving ROI after 2507.98 seconds
[SNIPER] Simulated 1400.2M instructions, 1800.5M cycles, 0.78 IPC
[SNIPER] Simulation speed 558.3 KIPS (558.3 KIPS / target core - 1791.1ns/instr)
[SNIPER] Setting instrumentation mode to FAST_FORWARD
[SNIPER] End
[SNIPER] Elapsed time: 2507.19 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 3.20 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 3.18 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 10.74 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 7.23 seconds
running  05  ... done
```

#### Sniper logs: [server-debian-9.4-sniper-7.1-pinplay-3.5.zip](uploads/a4e3eacf52c3fd37535051573f73a701/server-debian-9.4-sniper-7.1-pinplay-3.5.zip)