**nota 1:** Nenhum programa terminou sem finalização forçada em um intervalo de 3 horas. 

#### Dockerfile
```bash
FROM debian:9.4

# Add i386 support for support for Pin
RUN dpkg --add-architecture i386
RUN apt-get update && apt-get install -y \
    python \
    screen \
    tmux \
    binutils \
    libc6:i386 \
    libncurses5:i386 \
    libstdc++6:i386 \
    && rm -rf /var/lib/apt/lists/*

# For building Sniper
RUN apt-get update && apt-get install -y \
    automake \
    build-essential \
    curl \
    wget \
    libboost-dev \
    libsqlite3-dev \
    zlib1g-dev \
    libbz2-dev \
    g++-6 \
    && rm -rf /var/lib/apt/lists/*

# For building RISC-V Tools
RUN apt-get update && apt-get install -y \
    autoconf \
    automake \
    autotools-dev \
    bc \
    bison \
    curl \
    device-tree-compiler \
    flex \
    gawk \
    gperf \
    libexpat1-dev \
    libgmp-dev \
    libmpc-dev \
    libmpfr-dev \
    libtool \
    libusb-1.0-0-dev \
    patchutils \
    pkg-config \
    texinfo \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# Helper utilities
RUN apt-get update && apt-get install -y \
    gdb \
    git \
    procps \
    vim \
    emacs \
    && rm -rf /var/lib/apt/lists/*

ADD vendor/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux.tar.bz2 /opt
ADD vendor/sniper-7.2.tgz /opt

ENV PIN_HOME=/opt/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux
ENV SNIPER_HOME=/opt/sniper-7.2

RUN echo 'installing sniper...'
RUN cd /opt/sniper-7.2/; make
RUN echo 'installing sniper... done'

RUN echo "alias run-sniper='/opt/sniper-7.2/run-sniper'" >> ~/.bashrc
RUN echo "alias test-sniper='cd /opt/sniper-7.2/test/fft; make run'" >> ~/.bashrc

WORKDIR /nvmsim

ENTRYPOINT ["/bin/bash"]
```

#### saída
```bash
root@b261a0f4ee00:/nvmsim# . run-sniper-memory-tests.sh 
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
[SNIPER] Elapsed time: 4511.87 seconds
finished  01-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SNIPER] End
[SNIPER] Elapsed time: 487.54 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
^C[SNIPER] End
[SNIPER] Elapsed time: 154.50 seconds
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!res    ppid, rc, usage = os.wait4(subproc.pid, 0)
onse->fail()'KeyboardInterrupt faile[SNIPER] End
d.
[SNIPER] Elapsed time: 3072.06 seconds

finished  02
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[SI[SNIPER] End
FT_R[SNIPER] Elapsed time: 1538.53 seconds
ECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
finished  03-a
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
^C[Traceback (most recent call last):
SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
[SNIPER] End
[SNIPER] Elapsed time: 308.80 seconds
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
[SNIPER] End
[SNIPER] Elapsed time: 298.47 seconds
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
[SNIPER] End
[SNIPER] Elapsed time: 374.05 seconds
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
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
^CTraceback (most recent call last):
[SNIPER] End
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
[SNIPER] Elapsed time: 1852.47 seconds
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
[SNIPER] Elapsed time: 1333.59 seconds
[SIFT_RECORDER] sift_writer.cc:538: uint64_t Sift::Writer::Syscall(uint16_t, const char*, uint32_t): Assertion `!response->fail()' failed.
Traceback (most recent call last):
  File "/opt/sniper-7.2/record-trace", line 265, in <module>
    pid, rc, usage = os.wait4(subproc.pid, 0)
KeyboardInterrupt
finished  05
root@b261a0f4ee00:/nvmsim# 
```