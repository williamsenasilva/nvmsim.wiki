**nota 1:** Os mesmos programas.c foram testados na máquina host e no container. Ambos terminaram sua execução em menos de 15 minutos.

**nota 2:** No período de 1h30 os programas 01 e 01-a foram finalizados e geraram o mesmo erro **Internal exception: Segmentation fault. Access Address = 0x10**. Nenhum outro programa foi finalizado neste período e foram finalizados forçadamente.

#### run-sniper-memory-tests.sh
```bash
#!/bin/bash

DATE=`date '+%Y-%m-%d-%Hh%Mm%Ss'`

for filepath in ./c_programs/memory_issues/*.c ; do
    filename=$(basename $filepath)
    pathname="${filename%.c}"
    mkdir -p ./logs/sniper/memory_issues/$DATE/$pathname 
    mkdir -p ./logs/sniper/memory_issues/$DATE/$pathname/logs
done

gcc -Wall -O0 c_programs/memory_issues/01.c -o ./logs/sniper/memory_issues/$DATE/01/01
gcc -Wall -O0 c_programs/memory_issues/01-a.c -o ./logs/sniper/memory_issues/$DATE/01-a/01-a
gcc -Wall -O0 c_programs/memory_issues/02.c -o ./logs/sniper/memory_issues/$DATE/02/02
gcc -Wall -O0 c_programs/memory_issues/02-a.c -o ./logs/sniper/memory_issues/$DATE/02-a/02-a
gcc -Wall -O0 c_programs/memory_issues/03.c -o ./logs/sniper/memory_issues/$DATE/03/03 -lpthread
gcc -Wall -O0 c_programs/memory_issues/03-a.c -o ./logs/sniper/memory_issues/$DATE/03-a/03-a -lpthread
gcc -Wall -O3 c_programs/memory_issues/04.c -o ./logs/sniper/memory_issues/$DATE/04/04
gcc -Wall -O3 c_programs/memory_issues/04-a.c -o ./logs/sniper/memory_issues/$DATE/04-a/04-a
gcc -Wall -O3 -fno-tree-vectorize c_programs/memory_issues/05.c -o ./logs/sniper/memory_issues/$DATE/05/05
gcc -Wall -O3 -fno-tree-vectorize c_programs/memory_issues/05-a.c -o ./logs/sniper/memory_issues/$DATE/05-a/05-a

for filepath in ./c_programs/memory_issues/*.c ; do
    filename=$(basename $filepath)
    pathname="${filename%.c}"
    run-sniper -d ./logs/sniper/memory_issues/$DATE/$pathname/logs -- ./logs/sniper/memory_issues/$DATE/$pathname/$pathname
    echo "finished " $pathname
done
```

#### saída
```
[william@odysseuss nvmsim]$ docker run -it --rm --privileged -v $NVMSIMPATH/shared:/nvmsim/ nvmsim/debian-9.4-sniper-7.1:1.0.0
root@e2aff56a7a78:/nvmsim# . run-sniper-memory-tests.sh 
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
[SNIPER] Elapsed time: 413.69 seconds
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
finished  01-a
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
[SNIPER] Elapsed time: 443.02 seconds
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
finished  01
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^CTraceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:578: Sift::Mode Sift::Writer::Sync(): Assertion `!response->fail()' failed.
[SNIPER] End
[SNIPER] Elapsed time: 4868.44 seconds
^CTraceback (most recent call last):
  File "/opt/sniper-7.1/run-sniper", line 919, in <module>
    gen_simout.generate_simout(resultsdir = outputdir, output = open(os.path.join(outputdir, 'sim.out'), 'w'), silent = True)
  File "/opt/sniper-7.1/tools/gen_simout.py", line 9, in generate_simout
    res = sniper_lib.get_results(jobid = jobid, resultsdir = resultsdir, partial = partial)
  File "/opt/sniper-7.1/tools/sniper_lib.py", line 47, in get_results
    results = parse_results_from_dir(resultsdir, partial = partial, metrics = metrics)
  File "/opt/sniper-7.1/tools/sniper_lib.py", line 178, in parse_results_from_dir
    stats = sniper_stats.SniperStats(resultsdir)
  File "/opt/sniper-7.1/tools/sniper_stats.py", line 56, in SniperStats
    import sniper_stats_sqlite
  File "/opt/sniper-7.1/tools/sniper_stats_sqlite.py", line 1, in <module>
    import collections, sqlite3, sniper_stats
  File "/usr/lib/python2.7/sqlite3/__init__.py", line 24, in <module>
    from dbapi2 import *
  File "/usr/lib/python2.7/sqlite3/dbapi2.py", line 25, in <module>
    import datetime
KeyboardInterrupt
finished  02-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
^C[SNIPER] End
[SNIPER] Elapsed time: 0.87 seconds
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
[SIFT_RECORDER:0:0] Error: Unable to open the output file /tmp/tmpaPM4_3/run_benchmarks.app0.th0.sift
finished  02
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SNIPER] End
[SNIPER] Elapsed time: 1.19 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:493: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  03-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SIFT_RECORDER] sift_writer.cc:493: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SNIPER] End
[SNIPER] Elapsed time: 3.75 seconds
finished  03
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SNIPER] End
Traceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
[SNIPER] Elapsed time: 2.00 seconds
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:493: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  04-a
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
[SNIPER] Elapsed time: 3.70 seconds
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
finished  04
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^CTraceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
[SNIPER] End
[SNIPER] Elapsed time: 4.29 seconds
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:578: Sift::Mode Sift::Writer::Sync(): Assertion `!response->fail()' failed.
finished  05-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SIFT_RECORDER] sift_writer.cc:578: Sift::Mode Sift::Writer::Sync(): Assertion `!response->fail()' failed.
[SNIPER] End
Traceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
[SNIPER] Elapsed time: 5.28 seconds
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
finished  05
root@e2aff56a7a78:/nvmsim# 
```