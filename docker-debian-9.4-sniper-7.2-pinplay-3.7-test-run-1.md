**nota 1:** Todos os programas foram encerrados forçadamente.

#### run-sniper-memory-tests.sh
```bash
#!/bin/bash

DATE=`date '+%Y-%m-%d-%Hh%Mm%Ss'`

for filepath in ./c_programs/memory_issues/*.c ; do
    filename=$(basename $filepath)
    pathname="${filename%.c}"
    mkdir -p ./logs/sniper/memory_issues/$IMAGE/$DATE/$pathname 
    mkdir -p ./logs/sniper/memory_issues/$IMAGE/$DATE/$pathname/logs
done

gcc -Wall -O0 c_programs/memory_issues/01.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/01/01
gcc -Wall -O0 c_programs/memory_issues/01-a.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/01-a/01-a
# gcc -Wall -O0 c_programs/memory_issues/02.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/02/02
# gcc -Wall -O0 c_programs/memory_issues/02-a.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/02-a/02-a
gcc -Wall -O0 c_programs/memory_issues/03.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/03/03 -lpthread
gcc -Wall -O0 c_programs/memory_issues/03-a.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/03-a/03-a -lpthread
gcc -Wall -O3 c_programs/memory_issues/04.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/04/04
gcc -Wall -O3 c_programs/memory_issues/04-a.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/04-a/04-a
gcc -Wall -O3 -fno-tree-vectorize c_programs/memory_issues/05.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/05/05
gcc -Wall -O3 -fno-tree-vectorize c_programs/memory_issues/05-a.c -o ./logs/sniper/memory_issues/$IMAGE/$DATE/05-a/05-a

for filepath in ./c_programs/memory_issues/*.c ; do
    filename=$(basename $filepath)
    pathname="${filename%.c}"
    echo "running " $pathname " ..."
    run-sniper -d ./logs/sniper/memory_issues/$IMAGE/$DATE/$pathname/logs -- ./logs/sniper/memory_issues/$IMAGE/$DATE/$pathname/$pathname
    echo "running " $pathname " ... done"
done
```

#### saída
```bash
[william@odysseuss nvmsim]$ docker run -it --rm --privileged -e IMAGE=debian-9.4-sniper-7.2-pinplay-3.7 -v $NVMSIMPATH/shared:/nvmsim/ nvmsim/debian-9.4-sniper-7.2-pinplay-3.7:1.0.0
root@4e283f08ad20:/nvmsim# ls 
Dockerfile-ubuntu-18.04  c_programs  logs  run-docker-memory-tests.sh  run-server-memory-tests.sh  run-sniper-memory-tests.sh
root@4e283f08ad20:/nvmsim# . run-sniper-memory-tests.sh 
running  01-a  ...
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
[SNIPER] Elapsed time: 737.11 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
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
^C[SNIPER] End
[SNIPER] Elapsed time: 1367.59 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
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
^CTraceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
[SNIPER] End
[SNIPER] Elapsed time: 1166.25 seconds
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
^C[SNIPER] End
[SNIPER] Elapsed time: 349.90 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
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
^C[SNIPER] End
[SNIPER] Elapsed time: 656.88 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
^C[SNIPER] End
[SNIPER] Elapsed time: 773.43 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
^C[SNIPER] End
[SNIPER] Elapsed time: 102.67 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
^C[SNIPER] End
[SNIPER] Elapsed time: 2.40 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
running  05  ... done
root@4e283f08ad20:/nvmsim# 
```

#### Sniper logs [debian-9.4-sniper-7.2-pinplay-3.7.zip](uploads/736b3a2d2a91f0ca944046fdce15a100/debian-9.4-sniper-7.2-pinplay-3.7.zip)