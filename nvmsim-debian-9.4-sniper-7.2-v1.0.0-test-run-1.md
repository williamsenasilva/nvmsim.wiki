**nota 1:** Os mesmos programas.c foram testados na máquina host e no container. Ambos terminaram sua execução em menos de 15 minutos. 

**nota 2:** No período de 1h30 nenhum programa foi finalizado, sendo todos finalizados forçadamente após 1h30.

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
```bash
[william@odysseuss nvmsim]$ docker run -it --rm --privileged -v $NVMSIMPATH/shared:/nvmsim/ nvmsim/debian-9.4-sniper-7.2:1.0.0
root@1e988429c7a8:/nvmsim# . run-sniper-memory-tests.sh 
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[Traceback (most recent call last):
SIFT  File "/opt/sniper-7.2/record-trace", line 265, in <module>
_RECORDER] sift_writer.cc:5    38: uint6pid, rc, usage = os.wait4(subproc.pid, 0)
4KeyboardInterrupt_t Sift::Writer::Syscall(uint
16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
[SNIPER] End
[SNIPER] Elapsed time: 5772.39 seconds
finished  01-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^CTraceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SNIPER] End
[SNIPER] Elapsed time: 5.07 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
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
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SNIPER] End
[SNIPER] Elapsed time: 2.57 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  02-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^CTraceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SNIPER] End
[SNIPER] Elapsed time: 3.23 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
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
[SNIPER] Elapsed time: 2.29 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  03-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^CTraceback (most recent call last):
[SNIPER] End
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
[SNIPER] Elapsed time: 3.02 seconds
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  03
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^CTraceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
[SNIPER] End
[SNIPER] Elapsed time: 5.67 seconds
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  04-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^CTraceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SNIPER] End
[SNIPER] Elapsed time: 2.89 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  04
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SNIPER] End
[SNIPER] Elapsed time: 2.70 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
finished  05-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SNIPER] End
[SNIPER] Elapsed time: 3.57 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
[S    IFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, copid, rc, usage = os.wait4(subproc.pid, 0)
nst char*, uint32_t): Assertion `!response->fail()' failed.
KeyboardInterrupt
finished  05
root@1e988429c7a8:/nvmsim# 
```