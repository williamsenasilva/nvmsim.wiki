**nota 1**: Alguns programas demoraram tiveram finalização forçada. Todos os demais geraram o erro **Internal exception: Segmentation fault. Access Address = 0x10**.

#### saída
```
root@nvmsim-debian-9:/nvmsim/shared# . run-sniper-memory-tests.sh 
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
[SNIPER] Elapsed time: 364.85 seconds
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
[SNIPER] Elapsed time: 388.63 seconds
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
^C[SIFT_RECORDER] sift_writer.cc:578: Sift::Mode Sift::Writer::Sync(): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SNIPER] End
[SNIPER] Elapsed time: 1642.47 seconds
finished  02-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SIFT_RECORDER] sift_writer.cc:578: Sift::Mode Sift::Writer::Sync(): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.1/record-trace", line 262, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SNIPER] End
[SNIPER] Elapsed time: 1398.67 seconds
finished  02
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
[SNIPER] Elapsed time: 443.23 seconds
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
[SNIPER] Elapsed time: 1032.53 seconds
finished  03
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
[SNIPER] Elapsed time: 3.43 seconds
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
[SNIPER] Elapsed time: 3.45 seconds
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

[SNIPER] Internal exception: Segmentation fault. Access Address = 0x10

[SNIPER] End
[SNIPER] Elapsed time: 11.09 seconds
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
finished  05-a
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
[SNIPER] Elapsed time: 7.85 seconds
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
finished  05
root@nvmsim-debian-9:/nvmsim/shared# 
```