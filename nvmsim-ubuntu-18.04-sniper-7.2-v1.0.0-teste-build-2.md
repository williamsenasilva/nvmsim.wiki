Este teste é similar ao teste 1, mas ao invés de tentar instalar o Sniper durante o docker build, tentou-se instalar de dentro do container.

#### Dockerfile
```bash
FROM ubuntu:18.04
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
    g++-4.8 \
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
    libexpat-dev \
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
 && rm -rf /var/lib/apt/lists/*

ADD vendor/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux.tar.bz2 /opt
ADD vendor/sniper-7.2.tgz /opt

ENV PIN_HOME=/opt/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux
ENV SNIPER_HOME=/opt/sniper-7.2

# RUN echo 'installing sniper...'
# RUN cd /opt/sniper-7.2/; make
# RUN echo 'installing sniper... done'

RUN echo "alias run-sniper='/opt/sniper-7.2/run-sniper'" >> ~/.bashrc
RUN echo "alias test-sniper='cd /opt/sniper-7.2/test/fft; make run'" >> ~/.bashrc

WORKDIR /nvmsim

ENTRYPOINT ["/bin/bash"]
```

#### saída
```bash
[william@odysseuss nvmsim]$ docker build . -t nvmsim/ubuntu-18.04-sniper-7.2:1.0.0 -f Dockerfile-ubuntu-18.04-sniper-7.2
Sending build context to Docker daemon    178MB
Step 1/14 : FROM ubuntu:18.04
 ---> 47b19964fb50
Step 2/14 : RUN dpkg --add-architecture i386
 ---> Using cache
 ---> 88b81d70cde4
Step 3/14 : RUN apt-get update && apt-get install -y     python     screen     tmux     binutils     libc6:i386     libncurses5:i386     libstdc++6:i386  && rm -rf /var/lib/apt/lists/*
 ---> Running in 89742fb89953
Get:1 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
Get:2 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
Get:3 http://security.ubuntu.com/ubuntu bionic-security/universe i386 Packages [153 kB]
Get:4 http://security.ubuntu.com/ubuntu bionic-security/main i386 Packages [257 kB]
Get:5 http://security.ubuntu.com/ubuntu bionic-security/multiverse i386 Packages [3626 B]
Get:6 http://security.ubuntu.com/ubuntu bionic-security/main amd64 Packages [345 kB]
Get:7 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:8 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Get:9 http://security.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [3440 B]
Get:10 http://security.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [156 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic/multiverse i386 Packages [177 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic/multiverse amd64 Packages [186 kB]
Get:13 http://archive.ubuntu.com/ubuntu bionic/universe amd64 Packages [11.3 MB]
Get:14 http://archive.ubuntu.com/ubuntu bionic/universe i386 Packages [11.3 MB]
Get:15 http://archive.ubuntu.com/ubuntu bionic/main amd64 Packages [1344 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/restricted i386 Packages [13.5 kB]
Get:17 http://archive.ubuntu.com/ubuntu bionic/main i386 Packages [1328 kB]
Get:18 http://archive.ubuntu.com/ubuntu bionic/restricted amd64 Packages [13.5 kB]
Get:19 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse amd64 Packages [6963 B]
Get:20 http://archive.ubuntu.com/ubuntu bionic-updates/universe i386 Packages [930 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic-updates/restricted i386 Packages [10.7 kB]
Get:22 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [943 kB]
Get:23 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [691 kB]
Get:24 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 Packages [593 kB]
Get:25 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse i386 Packages [7131 B]
Get:26 http://archive.ubuntu.com/ubuntu bionic-updates/restricted amd64 Packages [10.8 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic-backports/universe i386 Packages [3646 B]
Get:28 http://archive.ubuntu.com/ubuntu bionic-backports/universe amd64 Packages [3650 B]
Fetched 30.3 MB in 22s (1379 kB/s)
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
  binutils-common binutils-x86-64-linux-gnu file gcc-8-base:i386 libbinutils
  libevent-2.1-6 libexpat1 libgcc1:i386 libgpm2:i386 libmagic-mgc libmagic1
  libpython-stdlib libpython2.7-minimal libpython2.7-stdlib libreadline7
  libsqlite3-0 libssl1.1 libtinfo5:i386 libutempter0 mime-support
  python-minimal python2.7 python2.7-minimal readline-common xz-utils
Suggested packages:
  binutils-doc glibc-doc:i386 locales:i386 gpm:i386 python-doc python-tk
  python2.7-doc binfmt-support readline-doc byobu | screenie | iselect
  ncurses-term
The following NEW packages will be installed:
  binutils binutils-common binutils-x86-64-linux-gnu file gcc-8-base:i386
  libbinutils libc6:i386 libevent-2.1-6 libexpat1 libgcc1:i386 libgpm2:i386
  libmagic-mgc libmagic1 libncurses5:i386 libpython-stdlib
  libpython2.7-minimal libpython2.7-stdlib libreadline7 libsqlite3-0 libssl1.1
  libstdc++6:i386 libtinfo5:i386 libutempter0 mime-support python
  python-minimal python2.7 python2.7-minimal readline-common screen tmux
  xz-utils
0 upgraded, 32 newly installed, 0 to remove and 3 not upgraded.
Need to get 13.0 MB of archives.
After this operation, 60.0 MB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython2.7-minimal amd64 2.7.15~rc1-1ubuntu0.1 [334 kB]
Get:2 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 python2.7-minimal amd64 2.7.15~rc1-1ubuntu0.1 [1304 kB]
Get:3 http://archive.ubuntu.com/ubuntu bionic/main amd64 python-minimal amd64 2.7.15~rc1-1 [28.1 kB]
Get:4 http://archive.ubuntu.com/ubuntu bionic/main amd64 mime-support all 3.60ubuntu1 [30.1 kB]
Get:5 http://archive.ubuntu.com/ubuntu bionic/main amd64 libexpat1 amd64 2.2.5-3 [80.2 kB]
Get:6 http://archive.ubuntu.com/ubuntu bionic/main amd64 readline-common all 7.0-3 [52.9 kB]
Get:7 http://archive.ubuntu.com/ubuntu bionic/main amd64 libreadline7 amd64 7.0-3 [124 kB]
Get:8 http://archive.ubuntu.com/ubuntu bionic/main amd64 libsqlite3-0 amd64 3.22.0-1 [496 kB]
Get:9 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libssl1.1 amd64 1.1.0g-2ubuntu4.3 [1130 kB]
Get:10 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython2.7-stdlib amd64 2.7.15~rc1-1ubuntu0.1 [1912 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 python2.7 amd64 2.7.15~rc1-1ubuntu0.1 [238 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic/main amd64 libpython-stdlib amd64 2.7.15~rc1-1 [7620 B]
Get:13 http://archive.ubuntu.com/ubuntu bionic/main amd64 python amd64 2.7.15~rc1-1 [140 kB]
Get:14 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 gcc-8-base i386 8.2.0-1ubuntu2~18.04 [18.3 kB]
Get:15 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 libgcc1 i386 1:8.2.0-1ubuntu2~18.04 [48.1 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/main i386 libc6 i386 2.27-3ubuntu1 [2551 kB]
Get:17 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 libtinfo5 i386 6.1-1ubuntu1.18.04 [80.4 kB]
Get:18 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 libncurses5 i386 6.1-1ubuntu1.18.04 [101 kB]
Get:19 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libmagic-mgc amd64 1:5.32-2ubuntu0.1 [184 kB]
Get:20 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libmagic1 amd64 1:5.32-2ubuntu0.1 [68.4 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 file amd64 1:5.32-2ubuntu0.1 [22.1 kB]
Get:22 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 libstdc++6 i386 8.2.0-1ubuntu2~18.04 [430 kB]
Get:23 http://archive.ubuntu.com/ubuntu bionic/main amd64 xz-utils amd64 5.2.2-1.3 [83.8 kB]
Get:24 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 binutils-common amd64 2.30-21ubuntu1~18.04 [193 kB]
Get:25 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libbinutils amd64 2.30-21ubuntu1~18.04 [502 kB]
Get:26 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 binutils-x86-64-linux-gnu amd64 2.30-21ubuntu1~18.04 [1855 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 binutils amd64 2.30-21ubuntu1~18.04 [3392 B]
Get:28 http://archive.ubuntu.com/ubuntu bionic/main amd64 libevent-2.1-6 amd64 2.1.8-stable-4build1 [133 kB]
Get:29 http://archive.ubuntu.com/ubuntu bionic/main i386 libgpm2 i386 1.20.7-5 [15.8 kB]
Get:30 http://archive.ubuntu.com/ubuntu bionic/main amd64 libutempter0 amd64 1.1.6-3 [7898 B]
Get:31 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 screen amd64 4.6.2-1ubuntu1 [564 kB]
Get:32 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 tmux amd64 2.6-3ubuntu0.1 [248 kB]
debconf: delaying package configuration, since apt-utils is not installed
Fetched 13.0 MB in 14s (960 kB/s)
Selecting previously unselected package libpython2.7-minimal:amd64.
(Reading database ... 4039 files and directories currently installed.)
Preparing to unpack .../00-libpython2.7-minimal_2.7.15~rc1-1ubuntu0.1_amd64.deb ...
Unpacking libpython2.7-minimal:amd64 (2.7.15~rc1-1ubuntu0.1) ...
Selecting previously unselected package python2.7-minimal.
Preparing to unpack .../01-python2.7-minimal_2.7.15~rc1-1ubuntu0.1_amd64.deb ...
Unpacking python2.7-minimal (2.7.15~rc1-1ubuntu0.1) ...
Selecting previously unselected package python-minimal.
Preparing to unpack .../02-python-minimal_2.7.15~rc1-1_amd64.deb ...
Unpacking python-minimal (2.7.15~rc1-1) ...
Selecting previously unselected package mime-support.
Preparing to unpack .../03-mime-support_3.60ubuntu1_all.deb ...
Unpacking mime-support (3.60ubuntu1) ...
Selecting previously unselected package libexpat1:amd64.
Preparing to unpack .../04-libexpat1_2.2.5-3_amd64.deb ...
Unpacking libexpat1:amd64 (2.2.5-3) ...
Selecting previously unselected package readline-common.
Preparing to unpack .../05-readline-common_7.0-3_all.deb ...
Unpacking readline-common (7.0-3) ...
Selecting previously unselected package libreadline7:amd64.
Preparing to unpack .../06-libreadline7_7.0-3_amd64.deb ...
Unpacking libreadline7:amd64 (7.0-3) ...
Selecting previously unselected package libsqlite3-0:amd64.
Preparing to unpack .../07-libsqlite3-0_3.22.0-1_amd64.deb ...
Unpacking libsqlite3-0:amd64 (3.22.0-1) ...
Selecting previously unselected package libssl1.1:amd64.
Preparing to unpack .../08-libssl1.1_1.1.0g-2ubuntu4.3_amd64.deb ...
Unpacking libssl1.1:amd64 (1.1.0g-2ubuntu4.3) ...
Selecting previously unselected package libpython2.7-stdlib:amd64.
Preparing to unpack .../09-libpython2.7-stdlib_2.7.15~rc1-1ubuntu0.1_amd64.deb ...
Unpacking libpython2.7-stdlib:amd64 (2.7.15~rc1-1ubuntu0.1) ...
Selecting previously unselected package python2.7.
Preparing to unpack .../10-python2.7_2.7.15~rc1-1ubuntu0.1_amd64.deb ...
Unpacking python2.7 (2.7.15~rc1-1ubuntu0.1) ...
Selecting previously unselected package libpython-stdlib:amd64.
Preparing to unpack .../11-libpython-stdlib_2.7.15~rc1-1_amd64.deb ...
Unpacking libpython-stdlib:amd64 (2.7.15~rc1-1) ...
Setting up libpython2.7-minimal:amd64 (2.7.15~rc1-1ubuntu0.1) ...
Setting up python2.7-minimal (2.7.15~rc1-1ubuntu0.1) ...
Linking and byte-compiling packages for runtime python2.7...
Setting up python-minimal (2.7.15~rc1-1) ...
Selecting previously unselected package python.
(Reading database ... 4861 files and directories currently installed.)
Preparing to unpack .../00-python_2.7.15~rc1-1_amd64.deb ...
Unpacking python (2.7.15~rc1-1) ...
Selecting previously unselected package gcc-8-base:i386.
Preparing to unpack .../01-gcc-8-base_8.2.0-1ubuntu2~18.04_i386.deb ...
Unpacking gcc-8-base:i386 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libgcc1:i386.
Preparing to unpack .../02-libgcc1_1%3a8.2.0-1ubuntu2~18.04_i386.deb ...
Unpacking libgcc1:i386 (1:8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libc6:i386.
Preparing to unpack .../03-libc6_2.27-3ubuntu1_i386.deb ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
debconf: unable to initialize frontend: Readline
debconf: (Can't locate Term/ReadLine.pm in @INC (you may need to install the Term::ReadLine module) (@INC contains: /etc/perl /usr/local/lib/x86_64-linux-gnu/perl/5.26.1 /usr/local/share/perl/5.26.1 /usr/lib/x86_64-linux-gnu/perl5/5.26 /usr/share/perl5 /usr/lib/x86_64-linux-gnu/perl/5.26 /usr/share/perl/5.26 /usr/local/lib/site_perl /usr/lib/x86_64-linux-gnu/perl-base) at /usr/share/perl5/Debconf/FrontEnd/Readline.pm line 7.)
debconf: falling back to frontend: Teletype
Unpacking libc6:i386 (2.27-3ubuntu1) ...
Selecting previously unselected package libtinfo5:i386.
Preparing to unpack .../04-libtinfo5_6.1-1ubuntu1.18.04_i386.deb ...
Unpacking libtinfo5:i386 (6.1-1ubuntu1.18.04) ...
Selecting previously unselected package libncurses5:i386.
Preparing to unpack .../05-libncurses5_6.1-1ubuntu1.18.04_i386.deb ...
Unpacking libncurses5:i386 (6.1-1ubuntu1.18.04) ...
Selecting previously unselected package libmagic-mgc.
Preparing to unpack .../06-libmagic-mgc_1%3a5.32-2ubuntu0.1_amd64.deb ...
Unpacking libmagic-mgc (1:5.32-2ubuntu0.1) ...
Selecting previously unselected package libmagic1:amd64.
Preparing to unpack .../07-libmagic1_1%3a5.32-2ubuntu0.1_amd64.deb ...
Unpacking libmagic1:amd64 (1:5.32-2ubuntu0.1) ...
Selecting previously unselected package file.
Preparing to unpack .../08-file_1%3a5.32-2ubuntu0.1_amd64.deb ...
Unpacking file (1:5.32-2ubuntu0.1) ...
Selecting previously unselected package libstdc++6:i386.
Preparing to unpack .../09-libstdc++6_8.2.0-1ubuntu2~18.04_i386.deb ...
Unpacking libstdc++6:i386 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package xz-utils.
Preparing to unpack .../10-xz-utils_5.2.2-1.3_amd64.deb ...
Unpacking xz-utils (5.2.2-1.3) ...
Selecting previously unselected package binutils-common:amd64.
Preparing to unpack .../11-binutils-common_2.30-21ubuntu1~18.04_amd64.deb ...
Unpacking binutils-common:amd64 (2.30-21ubuntu1~18.04) ...
Selecting previously unselected package libbinutils:amd64.
Preparing to unpack .../12-libbinutils_2.30-21ubuntu1~18.04_amd64.deb ...
Unpacking libbinutils:amd64 (2.30-21ubuntu1~18.04) ...
Selecting previously unselected package binutils-x86-64-linux-gnu.
Preparing to unpack .../13-binutils-x86-64-linux-gnu_2.30-21ubuntu1~18.04_amd64.deb ...
Unpacking binutils-x86-64-linux-gnu (2.30-21ubuntu1~18.04) ...
Selecting previously unselected package binutils.
Preparing to unpack .../14-binutils_2.30-21ubuntu1~18.04_amd64.deb ...
Unpacking binutils (2.30-21ubuntu1~18.04) ...
Selecting previously unselected package libevent-2.1-6:amd64.
Preparing to unpack .../15-libevent-2.1-6_2.1.8-stable-4build1_amd64.deb ...
Unpacking libevent-2.1-6:amd64 (2.1.8-stable-4build1) ...
Selecting previously unselected package libgpm2:i386.
Preparing to unpack .../16-libgpm2_1.20.7-5_i386.deb ...
Unpacking libgpm2:i386 (1.20.7-5) ...
Selecting previously unselected package libutempter0:amd64.
Preparing to unpack .../17-libutempter0_1.1.6-3_amd64.deb ...
Unpacking libutempter0:amd64 (1.1.6-3) ...
Selecting previously unselected package screen.
Preparing to unpack .../18-screen_4.6.2-1ubuntu1_amd64.deb ...
Unpacking screen (4.6.2-1ubuntu1) ...
Selecting previously unselected package tmux.
Preparing to unpack .../19-tmux_2.6-3ubuntu0.1_amd64.deb ...
Unpacking tmux (2.6-3ubuntu0.1) ...
Setting up readline-common (7.0-3) ...
Setting up libexpat1:amd64 (2.2.5-3) ...
Setting up libevent-2.1-6:amd64 (2.1.8-stable-4build1) ...
Setting up mime-support (3.60ubuntu1) ...
Setting up libreadline7:amd64 (7.0-3) ...
Setting up libutempter0:amd64 (1.1.6-3) ...
Setting up libmagic-mgc (1:5.32-2ubuntu0.1) ...
Setting up libmagic1:amd64 (1:5.32-2ubuntu0.1) ...
Setting up binutils-common:amd64 (2.30-21ubuntu1~18.04) ...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Setting up libssl1.1:amd64 (1.1.0g-2ubuntu4.3) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
debconf: unable to initialize frontend: Readline
debconf: (Can't locate Term/ReadLine.pm in @INC (you may need to install the Term::ReadLine module) (@INC contains: /etc/perl /usr/local/lib/x86_64-linux-gnu/perl/5.26.1 /usr/local/share/perl/5.26.1 /usr/lib/x86_64-linux-gnu/perl5/5.26 /usr/share/perl5 /usr/lib/x86_64-linux-gnu/perl/5.26 /usr/share/perl/5.26 /usr/local/lib/site_perl /usr/lib/x86_64-linux-gnu/perl-base) at /usr/share/perl5/Debconf/FrontEnd/Readline.pm line 7.)
debconf: falling back to frontend: Teletype
Setting up xz-utils (5.2.2-1.3) ...
update-alternatives: using /usr/bin/xz to provide /usr/bin/lzma (lzma) in auto mode
update-alternatives: warning: skip creation of /usr/share/man/man1/lzma.1.gz because associated file /usr/share/man/man1/xz.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/unlzma.1.gz because associated file /usr/share/man/man1/unxz.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzcat.1.gz because associated file /usr/share/man/man1/xzcat.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzmore.1.gz because associated file /usr/share/man/man1/xzmore.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzless.1.gz because associated file /usr/share/man/man1/xzless.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzdiff.1.gz because associated file /usr/share/man/man1/xzdiff.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzcmp.1.gz because associated file /usr/share/man/man1/xzcmp.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzgrep.1.gz because associated file /usr/share/man/man1/xzgrep.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzegrep.1.gz because associated file /usr/share/man/man1/xzegrep.1.gz (of link group lzma) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/lzfgrep.1.gz because associated file /usr/share/man/man1/xzfgrep.1.gz (of link group lzma) doesn't exist
Setting up gcc-8-base:i386 (8.2.0-1ubuntu2~18.04) ...
Setting up libsqlite3-0:amd64 (3.22.0-1) ...
Setting up tmux (2.6-3ubuntu0.1) ...
Setting up screen (4.6.2-1ubuntu1) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
debconf: unable to initialize frontend: Readline
debconf: (Can't locate Term/ReadLine.pm in @INC (you may need to install the Term::ReadLine module) (@INC contains: /etc/perl /usr/local/lib/x86_64-linux-gnu/perl/5.26.1 /usr/local/share/perl/5.26.1 /usr/lib/x86_64-linux-gnu/perl5/5.26 /usr/share/perl5 /usr/lib/x86_64-linux-gnu/perl/5.26 /usr/share/perl/5.26 /usr/local/lib/site_perl /usr/lib/x86_64-linux-gnu/perl-base) at /usr/share/perl5/Debconf/FrontEnd/Readline.pm line 7.)
debconf: falling back to frontend: Teletype
Setting up libpython2.7-stdlib:amd64 (2.7.15~rc1-1ubuntu0.1) ...
Setting up libbinutils:amd64 (2.30-21ubuntu1~18.04) ...
Setting up python2.7 (2.7.15~rc1-1ubuntu0.1) ...
Setting up file (1:5.32-2ubuntu0.1) ...
Setting up libpython-stdlib:amd64 (2.7.15~rc1-1) ...
Setting up python (2.7.15~rc1-1) ...
Setting up binutils-x86-64-linux-gnu (2.30-21ubuntu1~18.04) ...
Setting up binutils (2.30-21ubuntu1~18.04) ...
Setting up libgcc1:i386 (1:8.2.0-1ubuntu2~18.04) ...
Setting up libc6:i386 (2.27-3ubuntu1) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
debconf: unable to initialize frontend: Readline
debconf: (Can't locate Term/ReadLine.pm in @INC (you may need to install the Term::ReadLine module) (@INC contains: /etc/perl /usr/local/lib/x86_64-linux-gnu/perl/5.26.1 /usr/local/share/perl/5.26.1 /usr/lib/x86_64-linux-gnu/perl5/5.26 /usr/share/perl5 /usr/lib/x86_64-linux-gnu/perl/5.26 /usr/share/perl/5.26 /usr/local/lib/site_perl /usr/lib/x86_64-linux-gnu/perl-base) at /usr/share/perl5/Debconf/FrontEnd/Readline.pm line 7.)
debconf: falling back to frontend: Teletype
Setting up libstdc++6:i386 (8.2.0-1ubuntu2~18.04) ...
Setting up libtinfo5:i386 (6.1-1ubuntu1.18.04) ...
Setting up libgpm2:i386 (1.20.7-5) ...
Setting up libncurses5:i386 (6.1-1ubuntu1.18.04) ...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Removing intermediate container 89742fb89953
 ---> 7c6471ba64ee
Step 4/14 : RUN apt-get update && apt-get install -y     automake     build-essential     curl     wget     libboost-dev     libsqlite3-dev     zlib1g-dev     libbz2-dev     g++-4.8  && rm -rf /var/lib/apt/lists/*
 ---> Running in 512e7b1984df
Get:1 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
Get:2 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
Get:3 http://security.ubuntu.com/ubuntu bionic-security/multiverse i386 Packages [3626 B]
Get:4 http://security.ubuntu.com/ubuntu bionic-security/main i386 Packages [257 kB]
Get:5 http://security.ubuntu.com/ubuntu bionic-security/main amd64 Packages [345 kB]
Get:6 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:7 http://security.ubuntu.com/ubuntu bionic-security/universe i386 Packages [153 kB]
Get:8 http://security.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [156 kB]
Get:9 http://security.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [3440 B]
Get:10 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic/multiverse i386 Packages [177 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic/main i386 Packages [1328 kB]
Get:13 http://archive.ubuntu.com/ubuntu bionic/multiverse amd64 Packages [186 kB]
Get:14 http://archive.ubuntu.com/ubuntu bionic/universe i386 Packages [11.3 MB]
Get:15 http://archive.ubuntu.com/ubuntu bionic/main amd64 Packages [1344 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/restricted amd64 Packages [13.5 kB]
Get:17 http://archive.ubuntu.com/ubuntu bionic/universe amd64 Packages [11.3 MB]
Get:18 http://archive.ubuntu.com/ubuntu bionic/restricted i386 Packages [13.5 kB]
Get:19 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse i386 Packages [7131 B]
Get:20 http://archive.ubuntu.com/ubuntu bionic-updates/restricted amd64 Packages [10.8 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [691 kB]
Get:22 http://archive.ubuntu.com/ubuntu bionic-updates/universe i386 Packages [930 kB]
Get:23 http://archive.ubuntu.com/ubuntu bionic-updates/restricted i386 Packages [10.7 kB]
Get:24 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse amd64 Packages [6963 B]
Get:25 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 Packages [593 kB]
Get:26 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [943 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic-backports/universe i386 Packages [3646 B]
Get:28 http://archive.ubuntu.com/ubuntu bionic-backports/universe amd64 Packages [3650 B]
Fetched 30.3 MB in 30s (1022 kB/s)
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
  autoconf autotools-dev bzip2-doc ca-certificates cpp cpp-4.8 cpp-7 dirmngr
  dpkg-dev fakeroot g++ g++-7 gcc gcc-4.8 gcc-4.8-base gcc-7 gcc-7-base gnupg
  gnupg-l10n gnupg-utils gpg gpg-agent gpg-wks-client gpg-wks-server gpgconf
  gpgsm krb5-locales libalgorithm-diff-perl libalgorithm-diff-xs-perl
  libalgorithm-merge-perl libasan0 libasan4 libasn1-8-heimdal libassuan0
  libatomic1 libboost1.65-dev libc-dev-bin libc6-dev libcc1-0 libcilkrts5
  libcurl4 libdpkg-perl libfakeroot libfile-fcntllock-perl libgcc-4.8-dev
  libgcc-7-dev libgdbm-compat4 libgdbm5 libgomp1 libgssapi-krb5-2
  libgssapi3-heimdal libhcrypto4-heimdal libheimbase1-heimdal
  libheimntlm0-heimdal libhx509-5-heimdal libisl19 libitm1 libk5crypto3
  libkeyutils1 libkrb5-26-heimdal libkrb5-3 libkrb5support0 libksba8
  libldap-2.4-2 libldap-common liblocale-gettext-perl liblsan0 libmpc3
  libmpfr6 libmpx2 libnghttp2-14 libnpth0 libperl5.26 libpsl5 libquadmath0
  libroken18-heimdal librtmp1 libsasl2-2 libsasl2-modules libsasl2-modules-db
  libsigsegv2 libstdc++-4.8-dev libstdc++-7-dev libtsan0 libubsan0
  libwind0-heimdal linux-libc-dev m4 make manpages manpages-dev netbase
  openssl patch perl perl-modules-5.26 pinentry-curses publicsuffix
Suggested packages:
  autoconf-archive gnu-standards autoconf-doc libtool gettext cpp-doc
  gcc-4.8-locales gcc-7-locales dbus-user-session libpam-systemd
  pinentry-gnome3 tor debian-keyring g++-multilib g++-4.8-multilib gcc-4.8-doc
  libstdc++6-4.8-dbg g++-7-multilib gcc-7-doc libstdc++6-7-dbg gcc-multilib
  flex bison gdb gcc-doc gcc-4.8-multilib libgcc1-dbg libgomp1-dbg libitm1-dbg
  libatomic1-dbg libasan0-dbg libtsan0-dbg libquadmath0-dbg gcc-7-multilib
  libasan4-dbg liblsan0-dbg libubsan0-dbg libcilkrts5-dbg libmpx2-dbg
  parcimonie xloadimage scdaemon libboost-doc libboost1.65-doc
  libboost-atomic1.65-dev libboost-chrono1.65-dev libboost-container1.65-dev
  libboost-context1.65-dev libboost-coroutine1.65-dev
  libboost-date-time1.65-dev libboost-exception1.65-dev libboost-fiber1.65-dev
  libboost-filesystem1.65-dev libboost-graph1.65-dev
  libboost-graph-parallel1.65-dev libboost-iostreams1.65-dev
  libboost-locale1.65-dev libboost-log1.65-dev libboost-math1.65-dev
  libboost-mpi1.65-dev libboost-mpi-python1.65-dev libboost-numpy1.65-dev
  libboost-program-options1.65-dev libboost-python1.65-dev
  libboost-random1.65-dev libboost-regex1.65-dev
  libboost-serialization1.65-dev libboost-signals1.65-dev
  libboost-stacktrace1.65-dev libboost-system1.65-dev libboost-test1.65-dev
  libboost-thread1.65-dev libboost-timer1.65-dev libboost-type-erasure1.65-dev
  libboost-wave1.65-dev libboost1.65-tools-dev libmpfrc++-dev libntl-dev
  glibc-doc git bzr gdbm-l10n krb5-doc krb5-user libsasl2-modules-gssapi-mit
  | libsasl2-modules-gssapi-heimdal libsasl2-modules-ldap libsasl2-modules-otp
  libsasl2-modules-sql sqlite3-doc libstdc++-4.8-doc libstdc++-7-doc m4-doc
  make-doc man-browser ed diffutils-doc perl-doc libterm-readline-gnu-perl
  | libterm-readline-perl-perl pinentry-doc
The following NEW packages will be installed:
  autoconf automake autotools-dev build-essential bzip2-doc ca-certificates
  cpp cpp-4.8 cpp-7 curl dirmngr dpkg-dev fakeroot g++ g++-4.8 g++-7 gcc
  gcc-4.8 gcc-4.8-base gcc-7 gcc-7-base gnupg gnupg-l10n gnupg-utils gpg
  gpg-agent gpg-wks-client gpg-wks-server gpgconf gpgsm krb5-locales
  libalgorithm-diff-perl libalgorithm-diff-xs-perl libalgorithm-merge-perl
  libasan0 libasan4 libasn1-8-heimdal libassuan0 libatomic1 libboost-dev
  libboost1.65-dev libbz2-dev libc-dev-bin libc6-dev libcc1-0 libcilkrts5
  libcurl4 libdpkg-perl libfakeroot libfile-fcntllock-perl libgcc-4.8-dev
  libgcc-7-dev libgdbm-compat4 libgdbm5 libgomp1 libgssapi-krb5-2
  libgssapi3-heimdal libhcrypto4-heimdal libheimbase1-heimdal
  libheimntlm0-heimdal libhx509-5-heimdal libisl19 libitm1 libk5crypto3
  libkeyutils1 libkrb5-26-heimdal libkrb5-3 libkrb5support0 libksba8
  libldap-2.4-2 libldap-common liblocale-gettext-perl liblsan0 libmpc3
  libmpfr6 libmpx2 libnghttp2-14 libnpth0 libperl5.26 libpsl5 libquadmath0
  libroken18-heimdal librtmp1 libsasl2-2 libsasl2-modules libsasl2-modules-db
  libsigsegv2 libsqlite3-dev libstdc++-4.8-dev libstdc++-7-dev libtsan0
  libubsan0 libwind0-heimdal linux-libc-dev m4 make manpages manpages-dev
  netbase openssl patch perl perl-modules-5.26 pinentry-curses publicsuffix
  wget zlib1g-dev
0 upgraded, 107 newly installed, 0 to remove and 3 not upgraded.
Need to get 86.8 MB of archives.
After this operation, 405 MB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu bionic/main amd64 liblocale-gettext-perl amd64 1.07-3build2 [16.6 kB]
Get:2 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 perl-modules-5.26 all 5.26.1-6ubuntu0.3 [2763 kB]
Get:3 http://archive.ubuntu.com/ubuntu bionic/main amd64 libgdbm5 amd64 1.14.1-6 [26.0 kB]
Get:4 http://archive.ubuntu.com/ubuntu bionic/main amd64 libgdbm-compat4 amd64 1.14.1-6 [6084 B]
Get:5 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libperl5.26 amd64 5.26.1-6ubuntu0.3 [3527 kB]
Get:6 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 perl amd64 5.26.1-6ubuntu0.3 [201 kB]
Get:7 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 openssl amd64 1.1.0g-2ubuntu4.3 [532 kB]
Get:8 http://archive.ubuntu.com/ubuntu bionic/main amd64 ca-certificates all 20180409 [151 kB]
Get:9 http://archive.ubuntu.com/ubuntu bionic/main amd64 netbase all 5.4 [12.7 kB]
Get:10 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 krb5-locales all 1.16-2ubuntu0.1 [13.5 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libkrb5support0 amd64 1.16-2ubuntu0.1 [30.9 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libk5crypto3 amd64 1.16-2ubuntu0.1 [85.6 kB]
Get:13 http://archive.ubuntu.com/ubuntu bionic/main amd64 libkeyutils1 amd64 1.5.9-9.2ubuntu2 [8720 B]
Get:14 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libkrb5-3 amd64 1.16-2ubuntu0.1 [279 kB]
Get:15 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libgssapi-krb5-2 amd64 1.16-2ubuntu0.1 [122 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/main amd64 libpsl5 amd64 0.19.1-5build1 [41.8 kB]
Get:17 http://archive.ubuntu.com/ubuntu bionic/main amd64 manpages all 4.15-1 [1234 kB]
Get:18 http://archive.ubuntu.com/ubuntu bionic/main amd64 publicsuffix all 20180223.1310-1 [97.6 kB]
Get:19 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 wget amd64 1.19.4-1ubuntu2.1 [316 kB]
Get:20 http://archive.ubuntu.com/ubuntu bionic/main amd64 libsigsegv2 amd64 2.12-1 [14.7 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic/main amd64 m4 amd64 1.4.18-1 [197 kB]
Get:22 http://archive.ubuntu.com/ubuntu bionic/main amd64 autoconf all 2.69-11 [322 kB]
Get:23 http://archive.ubuntu.com/ubuntu bionic/main amd64 autotools-dev all 20180224.1 [39.6 kB]
Get:24 http://archive.ubuntu.com/ubuntu bionic/main amd64 automake all 1:1.15.1-3ubuntu2 [509 kB]
Get:25 http://archive.ubuntu.com/ubuntu bionic/main amd64 libc-dev-bin amd64 2.27-3ubuntu1 [71.8 kB]
Get:26 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 linux-libc-dev amd64 4.15.0-45.48 [1001 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic/main amd64 libc6-dev amd64 2.27-3ubuntu1 [2587 kB]
Get:28 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gcc-7-base amd64 7.3.0-27ubuntu1~18.04 [18.9 kB]
Get:29 http://archive.ubuntu.com/ubuntu bionic/main amd64 libisl19 amd64 0.19-1 [551 kB]
Get:30 http://archive.ubuntu.com/ubuntu bionic/main amd64 libmpfr6 amd64 4.0.1-1 [243 kB]
Get:31 http://archive.ubuntu.com/ubuntu bionic/main amd64 libmpc3 amd64 1.1.0-1 [40.8 kB]
Get:32 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 cpp-7 amd64 7.3.0-27ubuntu1~18.04 [6738 kB]
Get:33 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 cpp amd64 4:7.3.0-3ubuntu2.1 [27.6 kB]
Get:34 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libcc1-0 amd64 8.2.0-1ubuntu2~18.04 [39.5 kB]
Get:35 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libgomp1 amd64 8.2.0-1ubuntu2~18.04 [76.4 kB]
Get:36 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libitm1 amd64 8.2.0-1ubuntu2~18.04 [28.1 kB]
Get:37 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libatomic1 amd64 8.2.0-1ubuntu2~18.04 [9064 B]
Get:38 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libasan4 amd64 7.3.0-27ubuntu1~18.04 [358 kB]
Get:39 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 liblsan0 amd64 8.2.0-1ubuntu2~18.04 [132 kB]
Get:40 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libtsan0 amd64 8.2.0-1ubuntu2~18.04 [288 kB]
Get:41 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libubsan0 amd64 7.3.0-27ubuntu1~18.04 [126 kB]
Get:42 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libcilkrts5 amd64 7.3.0-27ubuntu1~18.04 [42.5 kB]
Get:43 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libmpx2 amd64 8.2.0-1ubuntu2~18.04 [11.7 kB]
Get:44 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libquadmath0 amd64 8.2.0-1ubuntu2~18.04 [133 kB]
Get:45 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libgcc-7-dev amd64 7.3.0-27ubuntu1~18.04 [2380 kB]
Get:46 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gcc-7 amd64 7.3.0-27ubuntu1~18.04 [7455 kB]
Get:47 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gcc amd64 4:7.3.0-3ubuntu2.1 [5184 B]
Get:48 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libstdc++-7-dev amd64 7.3.0-27ubuntu1~18.04 [1463 kB]
Get:49 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 g++-7 amd64 7.3.0-27ubuntu1~18.04 [7570 kB]
Get:50 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 g++ amd64 4:7.3.0-3ubuntu2.1 [1572 B]
Get:51 http://archive.ubuntu.com/ubuntu bionic/main amd64 make amd64 4.1-9.1ubuntu1 [154 kB]
Get:52 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libdpkg-perl all 1.19.0.5ubuntu2.1 [211 kB]
Get:53 http://archive.ubuntu.com/ubuntu bionic/main amd64 patch amd64 2.7.6-2ubuntu1 [102 kB]
Get:54 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 dpkg-dev all 1.19.0.5ubuntu2.1 [608 kB]
Get:55 http://archive.ubuntu.com/ubuntu bionic/main amd64 build-essential amd64 12.4ubuntu1 [4758 B]
Get:56 http://archive.ubuntu.com/ubuntu bionic/main amd64 bzip2-doc all 1.0.6-8.1 [294 kB]
Get:57 http://archive.ubuntu.com/ubuntu bionic/universe amd64 gcc-4.8-base amd64 4.8.5-4ubuntu8 [15.8 kB]
Get:58 http://archive.ubuntu.com/ubuntu bionic/universe amd64 cpp-4.8 amd64 4.8.5-4ubuntu8 [4368 kB]
Get:59 http://archive.ubuntu.com/ubuntu bionic/main amd64 libroken18-heimdal amd64 7.5.0+dfsg-1 [41.3 kB]
Get:60 http://archive.ubuntu.com/ubuntu bionic/main amd64 libasn1-8-heimdal amd64 7.5.0+dfsg-1 [175 kB]
Get:61 http://archive.ubuntu.com/ubuntu bionic/main amd64 libheimbase1-heimdal amd64 7.5.0+dfsg-1 [29.3 kB]
Get:62 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhcrypto4-heimdal amd64 7.5.0+dfsg-1 [85.9 kB]
Get:63 http://archive.ubuntu.com/ubuntu bionic/main amd64 libwind0-heimdal amd64 7.5.0+dfsg-1 [47.8 kB]
Get:64 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhx509-5-heimdal amd64 7.5.0+dfsg-1 [107 kB]
Get:65 http://archive.ubuntu.com/ubuntu bionic/main amd64 libkrb5-26-heimdal amd64 7.5.0+dfsg-1 [206 kB]
Get:66 http://archive.ubuntu.com/ubuntu bionic/main amd64 libheimntlm0-heimdal amd64 7.5.0+dfsg-1 [14.8 kB]
Get:67 http://archive.ubuntu.com/ubuntu bionic/main amd64 libgssapi3-heimdal amd64 7.5.0+dfsg-1 [96.5 kB]
Get:68 http://archive.ubuntu.com/ubuntu bionic/main amd64 libsasl2-modules-db amd64 2.1.27~101-g0780600+dfsg-3ubuntu2 [14.8 kB]
Get:69 http://archive.ubuntu.com/ubuntu bionic/main amd64 libsasl2-2 amd64 2.1.27~101-g0780600+dfsg-3ubuntu2 [49.2 kB]
Get:70 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libldap-common all 2.4.45+dfsg-1ubuntu1.1 [16.6 kB]
Get:71 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libldap-2.4-2 amd64 2.4.45+dfsg-1ubuntu1.1 [155 kB]
Get:72 http://archive.ubuntu.com/ubuntu bionic/main amd64 libnghttp2-14 amd64 1.30.0-1ubuntu1 [77.8 kB]
Get:73 http://archive.ubuntu.com/ubuntu bionic/main amd64 librtmp1 amd64 2.4+20151223.gitfa8646d.1-1 [54.2 kB]
Get:74 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libcurl4 amd64 7.58.0-2ubuntu3.6 [214 kB]
Get:75 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 curl amd64 7.58.0-2ubuntu3.6 [159 kB]
Get:76 http://archive.ubuntu.com/ubuntu bionic/main amd64 libassuan0 amd64 2.5.1-2 [35.0 kB]
Get:77 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gpgconf amd64 2.2.4-1ubuntu1.2 [123 kB]
Get:78 http://archive.ubuntu.com/ubuntu bionic/main amd64 libksba8 amd64 1.3.5-2 [92.6 kB]
Get:79 http://archive.ubuntu.com/ubuntu bionic/main amd64 libnpth0 amd64 1.5-3 [7668 B]
Get:80 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 dirmngr amd64 2.2.4-1ubuntu1.2 [316 kB]
Get:81 http://archive.ubuntu.com/ubuntu bionic/main amd64 libfakeroot amd64 1.22-2ubuntu1 [25.9 kB]
Get:82 http://archive.ubuntu.com/ubuntu bionic/main amd64 fakeroot amd64 1.22-2ubuntu1 [62.3 kB]
Get:83 http://archive.ubuntu.com/ubuntu bionic/universe amd64 libasan0 amd64 4.8.5-4ubuntu8 [63.0 kB]
Get:84 http://archive.ubuntu.com/ubuntu bionic/universe amd64 libgcc-4.8-dev amd64 4.8.5-4ubuntu8 [1691 kB]
Get:85 http://archive.ubuntu.com/ubuntu bionic/universe amd64 gcc-4.8 amd64 4.8.5-4ubuntu8 [4510 kB]
Get:86 http://archive.ubuntu.com/ubuntu bionic/universe amd64 libstdc++-4.8-dev amd64 4.8.5-4ubuntu8 [1043 kB]
Get:87 http://archive.ubuntu.com/ubuntu bionic/universe amd64 g++-4.8 amd64 4.8.5-4ubuntu8 [17.6 MB]
Get:88 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gnupg-l10n all 2.2.4-1ubuntu1.2 [49.6 kB]
Get:89 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gnupg-utils amd64 2.2.4-1ubuntu1.2 [127 kB]
Get:90 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gpg amd64 2.2.4-1ubuntu1.2 [467 kB]
Get:91 http://archive.ubuntu.com/ubuntu bionic/main amd64 pinentry-curses amd64 1.1.0-1 [35.8 kB]
Get:92 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gpg-agent amd64 2.2.4-1ubuntu1.2 [227 kB]
Get:93 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gpg-wks-client amd64 2.2.4-1ubuntu1.2 [91.9 kB]
Get:94 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gpg-wks-server amd64 2.2.4-1ubuntu1.2 [84.9 kB]
Get:95 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gpgsm amd64 2.2.4-1ubuntu1.2 [215 kB]
Get:96 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 gnupg amd64 2.2.4-1ubuntu1.2 [249 kB]
Get:97 http://archive.ubuntu.com/ubuntu bionic/main amd64 libalgorithm-diff-perl all 1.19.03-1 [47.6 kB]
Get:98 http://archive.ubuntu.com/ubuntu bionic/main amd64 libalgorithm-diff-xs-perl amd64 0.04-5 [11.1 kB]
Get:99 http://archive.ubuntu.com/ubuntu bionic/main amd64 libalgorithm-merge-perl all 0.08-3 [12.0 kB]
Get:100 http://archive.ubuntu.com/ubuntu bionic/main amd64 libboost1.65-dev amd64 1.65.1+dfsg-0ubuntu5 [7218 kB]
Get:101 http://archive.ubuntu.com/ubuntu bionic/main amd64 libboost-dev amd64 1.65.1.0ubuntu1 [3128 B]
Get:102 http://archive.ubuntu.com/ubuntu bionic/main amd64 libbz2-dev amd64 1.0.6-8.1 [29.5 kB]
Get:103 http://archive.ubuntu.com/ubuntu bionic/main amd64 libfile-fcntllock-perl amd64 0.22-3build2 [33.2 kB]
Get:104 http://archive.ubuntu.com/ubuntu bionic/main amd64 libsasl2-modules amd64 2.1.27~101-g0780600+dfsg-3ubuntu2 [48.7 kB]
Get:105 http://archive.ubuntu.com/ubuntu bionic/main amd64 libsqlite3-dev amd64 3.22.0-1 [632 kB]
Get:106 http://archive.ubuntu.com/ubuntu bionic/main amd64 manpages-dev all 4.15-1 [2217 kB]
Get:107 http://archive.ubuntu.com/ubuntu bionic/main amd64 zlib1g-dev amd64 1:1.2.11.dfsg-0ubuntu2 [176 kB]
debconf: delaying package configuration, since apt-utils is not installed
Fetched 86.8 MB in 1min 2s (1393 kB/s)
Selecting previously unselected package liblocale-gettext-perl.
(Reading database ... 5665 files and directories currently installed.)
Preparing to unpack .../000-liblocale-gettext-perl_1.07-3build2_amd64.deb ...
Unpacking liblocale-gettext-perl (1.07-3build2) ...
Selecting previously unselected package perl-modules-5.26.
Preparing to unpack .../001-perl-modules-5.26_5.26.1-6ubuntu0.3_all.deb ...
Unpacking perl-modules-5.26 (5.26.1-6ubuntu0.3) ...
Selecting previously unselected package libgdbm5:amd64.
Preparing to unpack .../002-libgdbm5_1.14.1-6_amd64.deb ...
Unpacking libgdbm5:amd64 (1.14.1-6) ...
Selecting previously unselected package libgdbm-compat4:amd64.
Preparing to unpack .../003-libgdbm-compat4_1.14.1-6_amd64.deb ...
Unpacking libgdbm-compat4:amd64 (1.14.1-6) ...
Selecting previously unselected package libperl5.26:amd64.
Preparing to unpack .../004-libperl5.26_5.26.1-6ubuntu0.3_amd64.deb ...
Unpacking libperl5.26:amd64 (5.26.1-6ubuntu0.3) ...
Selecting previously unselected package perl.
Preparing to unpack .../005-perl_5.26.1-6ubuntu0.3_amd64.deb ...
Unpacking perl (5.26.1-6ubuntu0.3) ...
Selecting previously unselected package openssl.
Preparing to unpack .../006-openssl_1.1.0g-2ubuntu4.3_amd64.deb ...
Unpacking openssl (1.1.0g-2ubuntu4.3) ...
Selecting previously unselected package ca-certificates.
Preparing to unpack .../007-ca-certificates_20180409_all.deb ...
Unpacking ca-certificates (20180409) ...
Selecting previously unselected package netbase.
Preparing to unpack .../008-netbase_5.4_all.deb ...
Unpacking netbase (5.4) ...
Selecting previously unselected package krb5-locales.
Preparing to unpack .../009-krb5-locales_1.16-2ubuntu0.1_all.deb ...
Unpacking krb5-locales (1.16-2ubuntu0.1) ...
Selecting previously unselected package libkrb5support0:amd64.
Preparing to unpack .../010-libkrb5support0_1.16-2ubuntu0.1_amd64.deb ...
Unpacking libkrb5support0:amd64 (1.16-2ubuntu0.1) ...
Selecting previously unselected package libk5crypto3:amd64.
Preparing to unpack .../011-libk5crypto3_1.16-2ubuntu0.1_amd64.deb ...
Unpacking libk5crypto3:amd64 (1.16-2ubuntu0.1) ...
Selecting previously unselected package libkeyutils1:amd64.
Preparing to unpack .../012-libkeyutils1_1.5.9-9.2ubuntu2_amd64.deb ...
Unpacking libkeyutils1:amd64 (1.5.9-9.2ubuntu2) ...
Selecting previously unselected package libkrb5-3:amd64.
Preparing to unpack .../013-libkrb5-3_1.16-2ubuntu0.1_amd64.deb ...
Unpacking libkrb5-3:amd64 (1.16-2ubuntu0.1) ...
Selecting previously unselected package libgssapi-krb5-2:amd64.
Preparing to unpack .../014-libgssapi-krb5-2_1.16-2ubuntu0.1_amd64.deb ...
Unpacking libgssapi-krb5-2:amd64 (1.16-2ubuntu0.1) ...
Selecting previously unselected package libpsl5:amd64.
Preparing to unpack .../015-libpsl5_0.19.1-5build1_amd64.deb ...
Unpacking libpsl5:amd64 (0.19.1-5build1) ...
Selecting previously unselected package manpages.
Preparing to unpack .../016-manpages_4.15-1_all.deb ...
Unpacking manpages (4.15-1) ...
Selecting previously unselected package publicsuffix.
Preparing to unpack .../017-publicsuffix_20180223.1310-1_all.deb ...
Unpacking publicsuffix (20180223.1310-1) ...
Selecting previously unselected package wget.
Preparing to unpack .../018-wget_1.19.4-1ubuntu2.1_amd64.deb ...
Unpacking wget (1.19.4-1ubuntu2.1) ...
Selecting previously unselected package libsigsegv2:amd64.
Preparing to unpack .../019-libsigsegv2_2.12-1_amd64.deb ...
Unpacking libsigsegv2:amd64 (2.12-1) ...
Selecting previously unselected package m4.
Preparing to unpack .../020-m4_1.4.18-1_amd64.deb ...
Unpacking m4 (1.4.18-1) ...
Selecting previously unselected package autoconf.
Preparing to unpack .../021-autoconf_2.69-11_all.deb ...
Unpacking autoconf (2.69-11) ...
Selecting previously unselected package autotools-dev.
Preparing to unpack .../022-autotools-dev_20180224.1_all.deb ...
Unpacking autotools-dev (20180224.1) ...
Selecting previously unselected package automake.
Preparing to unpack .../023-automake_1%3a1.15.1-3ubuntu2_all.deb ...
Unpacking automake (1:1.15.1-3ubuntu2) ...
Selecting previously unselected package libc-dev-bin.
Preparing to unpack .../024-libc-dev-bin_2.27-3ubuntu1_amd64.deb ...
Unpacking libc-dev-bin (2.27-3ubuntu1) ...
Selecting previously unselected package linux-libc-dev:amd64.
Preparing to unpack .../025-linux-libc-dev_4.15.0-45.48_amd64.deb ...
Unpacking linux-libc-dev:amd64 (4.15.0-45.48) ...
Selecting previously unselected package libc6-dev:amd64.
Preparing to unpack .../026-libc6-dev_2.27-3ubuntu1_amd64.deb ...
Unpacking libc6-dev:amd64 (2.27-3ubuntu1) ...
Selecting previously unselected package gcc-7-base:amd64.
Preparing to unpack .../027-gcc-7-base_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking gcc-7-base:amd64 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package libisl19:amd64.
Preparing to unpack .../028-libisl19_0.19-1_amd64.deb ...
Unpacking libisl19:amd64 (0.19-1) ...
Selecting previously unselected package libmpfr6:amd64.
Preparing to unpack .../029-libmpfr6_4.0.1-1_amd64.deb ...
Unpacking libmpfr6:amd64 (4.0.1-1) ...
Selecting previously unselected package libmpc3:amd64.
Preparing to unpack .../030-libmpc3_1.1.0-1_amd64.deb ...
Unpacking libmpc3:amd64 (1.1.0-1) ...
Selecting previously unselected package cpp-7.
Preparing to unpack .../031-cpp-7_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking cpp-7 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package cpp.
Preparing to unpack .../032-cpp_4%3a7.3.0-3ubuntu2.1_amd64.deb ...
Unpacking cpp (4:7.3.0-3ubuntu2.1) ...
Selecting previously unselected package libcc1-0:amd64.
Preparing to unpack .../033-libcc1-0_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking libcc1-0:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libgomp1:amd64.
Preparing to unpack .../034-libgomp1_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking libgomp1:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libitm1:amd64.
Preparing to unpack .../035-libitm1_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking libitm1:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libatomic1:amd64.
Preparing to unpack .../036-libatomic1_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking libatomic1:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libasan4:amd64.
Preparing to unpack .../037-libasan4_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking libasan4:amd64 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package liblsan0:amd64.
Preparing to unpack .../038-liblsan0_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking liblsan0:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libtsan0:amd64.
Preparing to unpack .../039-libtsan0_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking libtsan0:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libubsan0:amd64.
Preparing to unpack .../040-libubsan0_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking libubsan0:amd64 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package libcilkrts5:amd64.
Preparing to unpack .../041-libcilkrts5_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking libcilkrts5:amd64 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package libmpx2:amd64.
Preparing to unpack .../042-libmpx2_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking libmpx2:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libquadmath0:amd64.
Preparing to unpack .../043-libquadmath0_8.2.0-1ubuntu2~18.04_amd64.deb ...
Unpacking libquadmath0:amd64 (8.2.0-1ubuntu2~18.04) ...
Selecting previously unselected package libgcc-7-dev:amd64.
Preparing to unpack .../044-libgcc-7-dev_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking libgcc-7-dev:amd64 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package gcc-7.
Preparing to unpack .../045-gcc-7_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking gcc-7 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package gcc.
Preparing to unpack .../046-gcc_4%3a7.3.0-3ubuntu2.1_amd64.deb ...
Unpacking gcc (4:7.3.0-3ubuntu2.1) ...
Selecting previously unselected package libstdc++-7-dev:amd64.
Preparing to unpack .../047-libstdc++-7-dev_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking libstdc++-7-dev:amd64 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package g++-7.
Preparing to unpack .../048-g++-7_7.3.0-27ubuntu1~18.04_amd64.deb ...
Unpacking g++-7 (7.3.0-27ubuntu1~18.04) ...
Selecting previously unselected package g++.
Preparing to unpack .../049-g++_4%3a7.3.0-3ubuntu2.1_amd64.deb ...
Unpacking g++ (4:7.3.0-3ubuntu2.1) ...
Selecting previously unselected package make.
Preparing to unpack .../050-make_4.1-9.1ubuntu1_amd64.deb ...
Unpacking make (4.1-9.1ubuntu1) ...
Selecting previously unselected package libdpkg-perl.
Preparing to unpack .../051-libdpkg-perl_1.19.0.5ubuntu2.1_all.deb ...
Unpacking libdpkg-perl (1.19.0.5ubuntu2.1) ...
Selecting previously unselected package patch.
Preparing to unpack .../052-patch_2.7.6-2ubuntu1_amd64.deb ...
Unpacking patch (2.7.6-2ubuntu1) ...
Selecting previously unselected package dpkg-dev.
Preparing to unpack .../053-dpkg-dev_1.19.0.5ubuntu2.1_all.deb ...
Unpacking dpkg-dev (1.19.0.5ubuntu2.1) ...
Selecting previously unselected package build-essential.
Preparing to unpack .../054-build-essential_12.4ubuntu1_amd64.deb ...
Unpacking build-essential (12.4ubuntu1) ...
Selecting previously unselected package bzip2-doc.
Preparing to unpack .../055-bzip2-doc_1.0.6-8.1_all.deb ...
Unpacking bzip2-doc (1.0.6-8.1) ...
Selecting previously unselected package gcc-4.8-base:amd64.
Preparing to unpack .../056-gcc-4.8-base_4.8.5-4ubuntu8_amd64.deb ...
Unpacking gcc-4.8-base:amd64 (4.8.5-4ubuntu8) ...
Selecting previously unselected package cpp-4.8.
Preparing to unpack .../057-cpp-4.8_4.8.5-4ubuntu8_amd64.deb ...
Unpacking cpp-4.8 (4.8.5-4ubuntu8) ...
Selecting previously unselected package libroken18-heimdal:amd64.
Preparing to unpack .../058-libroken18-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libroken18-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libasn1-8-heimdal:amd64.
Preparing to unpack .../059-libasn1-8-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libasn1-8-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libheimbase1-heimdal:amd64.
Preparing to unpack .../060-libheimbase1-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libheimbase1-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libhcrypto4-heimdal:amd64.
Preparing to unpack .../061-libhcrypto4-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libhcrypto4-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libwind0-heimdal:amd64.
Preparing to unpack .../062-libwind0-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libwind0-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libhx509-5-heimdal:amd64.
Preparing to unpack .../063-libhx509-5-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libhx509-5-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libkrb5-26-heimdal:amd64.
Preparing to unpack .../064-libkrb5-26-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libkrb5-26-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libheimntlm0-heimdal:amd64.
Preparing to unpack .../065-libheimntlm0-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libheimntlm0-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libgssapi3-heimdal:amd64.
Preparing to unpack .../066-libgssapi3-heimdal_7.5.0+dfsg-1_amd64.deb ...
Unpacking libgssapi3-heimdal:amd64 (7.5.0+dfsg-1) ...
Selecting previously unselected package libsasl2-modules-db:amd64.
Preparing to unpack .../067-libsasl2-modules-db_2.1.27~101-g0780600+dfsg-3ubuntu2_amd64.deb ...
Unpacking libsasl2-modules-db:amd64 (2.1.27~101-g0780600+dfsg-3ubuntu2) ...
Selecting previously unselected package libsasl2-2:amd64.
Preparing to unpack .../068-libsasl2-2_2.1.27~101-g0780600+dfsg-3ubuntu2_amd64.deb ...
Unpacking libsasl2-2:amd64 (2.1.27~101-g0780600+dfsg-3ubuntu2) ...
Selecting previously unselected package libldap-common.
Preparing to unpack .../069-libldap-common_2.4.45+dfsg-1ubuntu1.1_all.deb ...
Unpacking libldap-common (2.4.45+dfsg-1ubuntu1.1) ...
Selecting previously unselected package libldap-2.4-2:amd64.
Preparing to unpack .../070-libldap-2.4-2_2.4.45+dfsg-1ubuntu1.1_amd64.deb ...
Unpacking libldap-2.4-2:amd64 (2.4.45+dfsg-1ubuntu1.1) ...
Selecting previously unselected package libnghttp2-14:amd64.
Preparing to unpack .../071-libnghttp2-14_1.30.0-1ubuntu1_amd64.deb ...
Unpacking libnghttp2-14:amd64 (1.30.0-1ubuntu1) ...
Selecting previously unselected package librtmp1:amd64.
Preparing to unpack .../072-librtmp1_2.4+20151223.gitfa8646d.1-1_amd64.deb ...
Unpacking librtmp1:amd64 (2.4+20151223.gitfa8646d.1-1) ...
Selecting previously unselected package libcurl4:amd64.
Preparing to unpack .../073-libcurl4_7.58.0-2ubuntu3.6_amd64.deb ...
Unpacking libcurl4:amd64 (7.58.0-2ubuntu3.6) ...
Selecting previously unselected package curl.
Preparing to unpack .../074-curl_7.58.0-2ubuntu3.6_amd64.deb ...
Unpacking curl (7.58.0-2ubuntu3.6) ...
Selecting previously unselected package libassuan0:amd64.
Preparing to unpack .../075-libassuan0_2.5.1-2_amd64.deb ...
Unpacking libassuan0:amd64 (2.5.1-2) ...
Selecting previously unselected package gpgconf.
Preparing to unpack .../076-gpgconf_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gpgconf (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package libksba8:amd64.
Preparing to unpack .../077-libksba8_1.3.5-2_amd64.deb ...
Unpacking libksba8:amd64 (1.3.5-2) ...
Selecting previously unselected package libnpth0:amd64.
Preparing to unpack .../078-libnpth0_1.5-3_amd64.deb ...
Unpacking libnpth0:amd64 (1.5-3) ...
Selecting previously unselected package dirmngr.
Preparing to unpack .../079-dirmngr_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking dirmngr (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package libfakeroot:amd64.
Preparing to unpack .../080-libfakeroot_1.22-2ubuntu1_amd64.deb ...
Unpacking libfakeroot:amd64 (1.22-2ubuntu1) ...
Selecting previously unselected package fakeroot.
Preparing to unpack .../081-fakeroot_1.22-2ubuntu1_amd64.deb ...
Unpacking fakeroot (1.22-2ubuntu1) ...
Selecting previously unselected package libasan0:amd64.
Preparing to unpack .../082-libasan0_4.8.5-4ubuntu8_amd64.deb ...
Unpacking libasan0:amd64 (4.8.5-4ubuntu8) ...
Selecting previously unselected package libgcc-4.8-dev:amd64.
Preparing to unpack .../083-libgcc-4.8-dev_4.8.5-4ubuntu8_amd64.deb ...
Unpacking libgcc-4.8-dev:amd64 (4.8.5-4ubuntu8) ...
Selecting previously unselected package gcc-4.8.
Preparing to unpack .../084-gcc-4.8_4.8.5-4ubuntu8_amd64.deb ...
Unpacking gcc-4.8 (4.8.5-4ubuntu8) ...
Selecting previously unselected package libstdc++-4.8-dev:amd64.
Preparing to unpack .../085-libstdc++-4.8-dev_4.8.5-4ubuntu8_amd64.deb ...
Unpacking libstdc++-4.8-dev:amd64 (4.8.5-4ubuntu8) ...
Selecting previously unselected package g++-4.8.
Preparing to unpack .../086-g++-4.8_4.8.5-4ubuntu8_amd64.deb ...
Unpacking g++-4.8 (4.8.5-4ubuntu8) ...
Selecting previously unselected package gnupg-l10n.
Preparing to unpack .../087-gnupg-l10n_2.2.4-1ubuntu1.2_all.deb ...
Unpacking gnupg-l10n (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package gnupg-utils.
Preparing to unpack .../088-gnupg-utils_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gnupg-utils (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package gpg.
Preparing to unpack .../089-gpg_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gpg (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package pinentry-curses.
Preparing to unpack .../090-pinentry-curses_1.1.0-1_amd64.deb ...
Unpacking pinentry-curses (1.1.0-1) ...
Selecting previously unselected package gpg-agent.
Preparing to unpack .../091-gpg-agent_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gpg-agent (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package gpg-wks-client.
Preparing to unpack .../092-gpg-wks-client_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gpg-wks-client (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package gpg-wks-server.
Preparing to unpack .../093-gpg-wks-server_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gpg-wks-server (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package gpgsm.
Preparing to unpack .../094-gpgsm_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gpgsm (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package gnupg.
Preparing to unpack .../095-gnupg_2.2.4-1ubuntu1.2_amd64.deb ...
Unpacking gnupg (2.2.4-1ubuntu1.2) ...
Selecting previously unselected package libalgorithm-diff-perl.
Preparing to unpack .../096-libalgorithm-diff-perl_1.19.03-1_all.deb ...
Unpacking libalgorithm-diff-perl (1.19.03-1) ...
Selecting previously unselected package libalgorithm-diff-xs-perl.
Preparing to unpack .../097-libalgorithm-diff-xs-perl_0.04-5_amd64.deb ...
Unpacking libalgorithm-diff-xs-perl (0.04-5) ...
Selecting previously unselected package libalgorithm-merge-perl.
Preparing to unpack .../098-libalgorithm-merge-perl_0.08-3_all.deb ...
Unpacking libalgorithm-merge-perl (0.08-3) ...
Selecting previously unselected package libboost1.65-dev:amd64.
Preparing to unpack .../099-libboost1.65-dev_1.65.1+dfsg-0ubuntu5_amd64.deb ...
Unpacking libboost1.65-dev:amd64 (1.65.1+dfsg-0ubuntu5) ...
Selecting previously unselected package libboost-dev:amd64.
Preparing to unpack .../100-libboost-dev_1.65.1.0ubuntu1_amd64.deb ...
Unpacking libboost-dev:amd64 (1.65.1.0ubuntu1) ...
Selecting previously unselected package libbz2-dev:amd64.
Preparing to unpack .../101-libbz2-dev_1.0.6-8.1_amd64.deb ...
Unpacking libbz2-dev:amd64 (1.0.6-8.1) ...
Selecting previously unselected package libfile-fcntllock-perl.
Preparing to unpack .../102-libfile-fcntllock-perl_0.22-3build2_amd64.deb ...
Unpacking libfile-fcntllock-perl (0.22-3build2) ...
Selecting previously unselected package libsasl2-modules:amd64.
Preparing to unpack .../103-libsasl2-modules_2.1.27~101-g0780600+dfsg-3ubuntu2_amd64.deb ...
Unpacking libsasl2-modules:amd64 (2.1.27~101-g0780600+dfsg-3ubuntu2) ...
Selecting previously unselected package libsqlite3-dev:amd64.
Preparing to unpack .../104-libsqlite3-dev_3.22.0-1_amd64.deb ...
Unpacking libsqlite3-dev:amd64 (3.22.0-1) ...
Selecting previously unselected package manpages-dev.
Preparing to unpack .../105-manpages-dev_4.15-1_all.deb ...
Unpacking manpages-dev (4.15-1) ...
Selecting previously unselected package zlib1g-dev:amd64.
Preparing to unpack .../106-zlib1g-dev_1%3a1.2.11.dfsg-0ubuntu2_amd64.deb ...
Unpacking zlib1g-dev:amd64 (1:1.2.11.dfsg-0ubuntu2) ...
Setting up libquadmath0:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up libnpth0:amd64 (1.5-3) ...
Setting up libgomp1:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up libatomic1:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up manpages (4.15-1) ...
Setting up libcc1-0:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up make (4.1-9.1ubuntu1) ...
Setting up gcc-4.8-base:amd64 (4.8.5-4ubuntu8) ...
Setting up libnghttp2-14:amd64 (1.30.0-1ubuntu1) ...
Setting up libsigsegv2:amd64 (2.12-1) ...
Setting up libldap-common (2.4.45+dfsg-1ubuntu1.1) ...
Setting up libpsl5:amd64 (0.19.1-5build1) ...
Setting up libtsan0:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up libsasl2-modules-db:amd64 (2.1.27~101-g0780600+dfsg-3ubuntu2) ...
Setting up linux-libc-dev:amd64 (4.15.0-45.48) ...
Setting up libmpfr6:amd64 (4.0.1-1) ...
Setting up libsasl2-2:amd64 (2.1.27~101-g0780600+dfsg-3ubuntu2) ...
Setting up libroken18-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up libksba8:amd64 (1.3.5-2) ...
Setting up librtmp1:amd64 (2.4+20151223.gitfa8646d.1-1) ...
Setting up perl-modules-5.26 (5.26.1-6ubuntu0.3) ...
Setting up m4 (1.4.18-1) ...
Setting up libgdbm5:amd64 (1.14.1-6) ...
Setting up libkrb5support0:amd64 (1.16-2ubuntu0.1) ...
Setting up gnupg-l10n (2.2.4-1ubuntu1.2) ...
Setting up liblsan0:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up gcc-7-base:amd64 (7.3.0-27ubuntu1~18.04) ...
Setting up libmpx2:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up patch (2.7.6-2ubuntu1) ...
Setting up krb5-locales (1.16-2ubuntu0.1) ...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Setting up publicsuffix (20180223.1310-1) ...
Setting up autotools-dev (20180224.1) ...
Setting up bzip2-doc (1.0.6-8.1) ...
Setting up libheimbase1-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up libfakeroot:amd64 (1.22-2ubuntu1) ...
Setting up openssl (1.1.0g-2ubuntu4.3) ...
Setting up wget (1.19.4-1ubuntu2.1) ...
Setting up liblocale-gettext-perl (1.07-3build2) ...
Setting up libmpc3:amd64 (1.1.0-1) ...
Setting up libc-dev-bin (2.27-3ubuntu1) ...
Setting up libgdbm-compat4:amd64 (1.14.1-6) ...
Setting up libkeyutils1:amd64 (1.5.9-9.2ubuntu2) ...
Setting up libsasl2-modules:amd64 (2.1.27~101-g0780600+dfsg-3ubuntu2) ...
Setting up ca-certificates (20180409) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
Updating certificates in /etc/ssl/certs...
133 added, 0 removed; done.
Setting up manpages-dev (4.15-1) ...
Setting up libc6-dev:amd64 (2.27-3ubuntu1) ...
Setting up libassuan0:amd64 (2.5.1-2) ...
Setting up libitm1:amd64 (8.2.0-1ubuntu2~18.04) ...
Setting up netbase (5.4) ...
Setting up zlib1g-dev:amd64 (1:1.2.11.dfsg-0ubuntu2) ...
Setting up libisl19:amd64 (0.19-1) ...
Setting up libasan0:amd64 (4.8.5-4ubuntu8) ...
Setting up libk5crypto3:amd64 (1.16-2ubuntu0.1) ...
Setting up libbz2-dev:amd64 (1.0.6-8.1) ...
Setting up libwind0-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up libasan4:amd64 (7.3.0-27ubuntu1~18.04) ...
Setting up libsqlite3-dev:amd64 (3.22.0-1) ...
Setting up libgcc-4.8-dev:amd64 (4.8.5-4ubuntu8) ...
Setting up libcilkrts5:amd64 (7.3.0-27ubuntu1~18.04) ...
Setting up libasn1-8-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up libubsan0:amd64 (7.3.0-27ubuntu1~18.04) ...
Setting up gpgconf (2.2.4-1ubuntu1.2) ...
Setting up libhcrypto4-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up fakeroot (1.22-2ubuntu1) ...
update-alternatives: using /usr/bin/fakeroot-sysv to provide /usr/bin/fakeroot (fakeroot) in auto mode
update-alternatives: warning: skip creation of /usr/share/man/man1/fakeroot.1.gz because associated file /usr/share/man/man1/fakeroot-sysv.1.gz (of link group fakeroot) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/faked.1.gz because associated file /usr/share/man/man1/faked-sysv.1.gz (of link group fakeroot) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/es/man1/fakeroot.1.gz because associated file /usr/share/man/es/man1/fakeroot-sysv.1.gz (of link group fakeroot) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/es/man1/faked.1.gz because associated file /usr/share/man/es/man1/faked-sysv.1.gz (of link group fakeroot) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/fr/man1/fakeroot.1.gz because associated file /usr/share/man/fr/man1/fakeroot-sysv.1.gz (of link group fakeroot) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/fr/man1/faked.1.gz because associated file /usr/share/man/fr/man1/faked-sysv.1.gz (of link group fakeroot) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/sv/man1/fakeroot.1.gz because associated file /usr/share/man/sv/man1/fakeroot-sysv.1.gz (of link group fakeroot) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/sv/man1/faked.1.gz because associated file /usr/share/man/sv/man1/faked-sysv.1.gz (of link group fakeroot) doesn't exist
Setting up libhx509-5-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up libgcc-7-dev:amd64 (7.3.0-27ubuntu1~18.04) ...
Setting up cpp-7 (7.3.0-27ubuntu1~18.04) ...
Setting up libstdc++-7-dev:amd64 (7.3.0-27ubuntu1~18.04) ...
Setting up libperl5.26:amd64 (5.26.1-6ubuntu0.3) ...
Setting up gpgsm (2.2.4-1ubuntu1.2) ...
Setting up libstdc++-4.8-dev:amd64 (4.8.5-4ubuntu8) ...
Setting up gnupg-utils (2.2.4-1ubuntu1.2) ...
Setting up cpp-4.8 (4.8.5-4ubuntu8) ...
Setting up pinentry-curses (1.1.0-1) ...
Setting up libkrb5-3:amd64 (1.16-2ubuntu0.1) ...
Setting up libkrb5-26-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up libboost1.65-dev:amd64 (1.65.1+dfsg-0ubuntu5) ...
Setting up libheimntlm0-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up gpg (2.2.4-1ubuntu1.2) ...
Setting up cpp (4:7.3.0-3ubuntu2.1) ...
Setting up gcc-7 (7.3.0-27ubuntu1~18.04) ...
Setting up g++-7 (7.3.0-27ubuntu1~18.04) ...
Setting up gpg-agent (2.2.4-1ubuntu1.2) ...
Setting up gcc (4:7.3.0-3ubuntu2.1) ...
Setting up gpg-wks-server (2.2.4-1ubuntu1.2) ...
Setting up gcc-4.8 (4.8.5-4ubuntu8) ...
Setting up libgssapi-krb5-2:amd64 (1.16-2ubuntu0.1) ...
Setting up perl (5.26.1-6ubuntu0.3) ...
Setting up libfile-fcntllock-perl (0.22-3build2) ...
Setting up libalgorithm-diff-perl (1.19.03-1) ...
Setting up g++ (4:7.3.0-3ubuntu2.1) ...
update-alternatives: using /usr/bin/g++ to provide /usr/bin/c++ (c++) in auto mode
update-alternatives: warning: skip creation of /usr/share/man/man1/c++.1.gz because associated file /usr/share/man/man1/g++.1.gz (of link group c++) doesn't exist
Setting up libboost-dev:amd64 (1.65.1.0ubuntu1) ...
Setting up libgssapi3-heimdal:amd64 (7.5.0+dfsg-1) ...
Setting up g++-4.8 (4.8.5-4ubuntu8) ...
Setting up libdpkg-perl (1.19.0.5ubuntu2.1) ...
Setting up autoconf (2.69-11) ...
Setting up libalgorithm-merge-perl (0.08-3) ...
Setting up dpkg-dev (1.19.0.5ubuntu2.1) ...
Setting up libalgorithm-diff-xs-perl (0.04-5) ...
Setting up libldap-2.4-2:amd64 (2.4.45+dfsg-1ubuntu1.1) ...
Setting up automake (1:1.15.1-3ubuntu2) ...
update-alternatives: using /usr/bin/automake-1.15 to provide /usr/bin/automake (automake) in auto mode
update-alternatives: warning: skip creation of /usr/share/man/man1/automake.1.gz because associated file /usr/share/man/man1/automake-1.15.1.gz (of link group automake) doesn't exist
update-alternatives: warning: skip creation of /usr/share/man/man1/aclocal.1.gz because associated file /usr/share/man/man1/aclocal-1.15.1.gz (of link group automake) doesn't exist
Setting up dirmngr (2.2.4-1ubuntu1.2) ...
Setting up build-essential (12.4ubuntu1) ...
Setting up libcurl4:amd64 (7.58.0-2ubuntu3.6) ...
Setting up gpg-wks-client (2.2.4-1ubuntu1.2) ...
Setting up curl (7.58.0-2ubuntu3.6) ...
Setting up gnupg (2.2.4-1ubuntu1.2) ...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Processing triggers for ca-certificates (20180409) ...
Updating certificates in /etc/ssl/certs...
0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
Removing intermediate container 512e7b1984df
 ---> 05f43752ab8f
Step 5/14 : RUN apt-get update && apt-get install -y     autoconf     automake     autotools-dev     bc     bison     curl     device-tree-compiler     flex     gawk     gperf     libexpat-dev     libgmp-dev     libmpc-dev     libmpfr-dev     libtool     libusb-1.0-0-dev     patchutils     pkg-config     texinfo     zlib1g-dev  && rm -rf /var/lib/apt/lists/*
 ---> Running in 7f779bd470f4
Get:1 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
Get:2 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
Get:3 http://security.ubuntu.com/ubuntu bionic-security/multiverse i386 Packages [3626 B]
Get:4 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:5 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Get:6 http://security.ubuntu.com/ubuntu bionic-security/universe i386 Packages [153 kB]
Get:7 http://security.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [156 kB]
Get:8 http://security.ubuntu.com/ubuntu bionic-security/main amd64 Packages [345 kB]
Get:9 http://security.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [3440 B]
Get:10 http://security.ubuntu.com/ubuntu bionic-security/main i386 Packages [257 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic/restricted i386 Packages [13.5 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic/universe i386 Packages [11.3 MB]
Get:13 http://archive.ubuntu.com/ubuntu bionic/multiverse i386 Packages [177 kB]
Get:14 http://archive.ubuntu.com/ubuntu bionic/multiverse amd64 Packages [186 kB]
Get:15 http://archive.ubuntu.com/ubuntu bionic/main i386 Packages [1328 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/universe amd64 Packages [11.3 MB]
Get:17 http://archive.ubuntu.com/ubuntu bionic/restricted amd64 Packages [13.5 kB]
Get:18 http://archive.ubuntu.com/ubuntu bionic/main amd64 Packages [1344 kB]
Get:19 http://archive.ubuntu.com/ubuntu bionic-updates/restricted i386 Packages [10.7 kB]
Get:20 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [943 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic-updates/universe i386 Packages [930 kB]
Get:22 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse amd64 Packages [6963 B]
Get:23 http://archive.ubuntu.com/ubuntu bionic-updates/restricted amd64 Packages [10.8 kB]
Get:24 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [691 kB]
Get:25 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse i386 Packages [7131 B]
Get:26 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 Packages [593 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic-backports/universe amd64 Packages [3650 B]
Get:28 http://archive.ubuntu.com/ubuntu bionic-backports/universe i386 Packages [3646 B]
Fetched 30.3 MB in 16s (1857 kB/s)
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
autoconf is already the newest version (2.69-11).
autoconf set to manually installed.
automake is already the newest version (1:1.15.1-3ubuntu2).
autotools-dev is already the newest version (20180224.1).
autotools-dev set to manually installed.
zlib1g-dev is already the newest version (1:1.2.11.dfsg-0ubuntu2).
curl is already the newest version (7.58.0-2ubuntu3.6).
The following additional packages will be installed:
  libauthen-sasl-perl libbison-dev libdata-dump-perl libencode-locale-perl
  libfile-listing-perl libfl-dev libfl2 libfont-afm-perl libglib2.0-0
  libglib2.0-data libgmpxx4ldbl libhtml-form-perl libhtml-format-perl
  libhtml-parser-perl libhtml-tagset-perl libhtml-tree-perl
  libhttp-cookies-perl libhttp-daemon-perl libhttp-date-perl
  libhttp-message-perl libhttp-negotiate-perl libicu60 libio-html-perl
  libio-socket-ssl-perl libltdl-dev libltdl7 liblwp-mediatypes-perl
  liblwp-protocol-https-perl libmailtools-perl libnet-http-perl
  libnet-smtp-ssl-perl libnet-ssleay-perl libtext-unidecode-perl
  libtimedate-perl libtry-tiny-perl liburi-perl libusb-1.0-0 libusb-1.0-doc
  libwww-perl libwww-robotrules-perl libxml-libxml-perl
  libxml-namespacesupport-perl libxml-parser-perl libxml-sax-base-perl
  libxml-sax-expat-perl libxml-sax-perl libxml2 perl-openssl-defaults
  shared-mime-info tex-common ucf xdg-user-dirs
Suggested packages:
  bison-doc flex-doc gawk-doc libdigest-hmac-perl libgssapi-perl gmp-doc
  libgmp10-doc libtool-doc libcrypt-ssleay-perl libmpfr-doc gfortran
  | fortran95-compiler gcj-jdk libauthen-ntlm-perl debhelper texlive-base
  texlive-latex-base texlive-generic-recommended texinfo-doc-nonfree
  texlive-fonts-recommended
The following NEW packages will be installed:
  bc bison device-tree-compiler flex gawk gperf libauthen-sasl-perl
  libbison-dev libdata-dump-perl libencode-locale-perl libexpat1-dev
  libfile-listing-perl libfl-dev libfl2 libfont-afm-perl libglib2.0-0
  libglib2.0-data libgmp-dev libgmpxx4ldbl libhtml-form-perl
  libhtml-format-perl libhtml-parser-perl libhtml-tagset-perl
  libhtml-tree-perl libhttp-cookies-perl libhttp-daemon-perl libhttp-date-perl
  libhttp-message-perl libhttp-negotiate-perl libicu60 libio-html-perl
  libio-socket-ssl-perl libltdl-dev libltdl7 liblwp-mediatypes-perl
  liblwp-protocol-https-perl libmailtools-perl libmpc-dev libmpfr-dev
  libnet-http-perl libnet-smtp-ssl-perl libnet-ssleay-perl
  libtext-unidecode-perl libtimedate-perl libtool libtry-tiny-perl liburi-perl
  libusb-1.0-0 libusb-1.0-0-dev libusb-1.0-doc libwww-perl
  libwww-robotrules-perl libxml-libxml-perl libxml-namespacesupport-perl
  libxml-parser-perl libxml-sax-base-perl libxml-sax-expat-perl
  libxml-sax-perl libxml2 patchutils perl-openssl-defaults pkg-config
  shared-mime-info tex-common texinfo ucf xdg-user-dirs
0 upgraded, 67 newly installed, 0 to remove and 3 not upgraded.
Need to get 16.7 MB of archives.
After this operation, 70.7 MB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu bionic/main amd64 flex amd64 2.6.4-6 [316 kB]
Get:2 http://archive.ubuntu.com/ubuntu bionic/main amd64 gawk amd64 1:4.1.4+dfsg-1build1 [401 kB]
Get:3 http://archive.ubuntu.com/ubuntu bionic/main amd64 ucf all 3.0038 [50.5 kB]
Get:4 http://archive.ubuntu.com/ubuntu bionic/main amd64 tex-common all 6.09 [33.0 kB]
Get:5 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libglib2.0-0 amd64 2.56.3-0ubuntu0.18.04.1 [1168 kB]
Get:6 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libglib2.0-data all 2.56.3-0ubuntu0.18.04.1 [4696 B]
Get:7 http://archive.ubuntu.com/ubuntu bionic/main amd64 libicu60 amd64 60.2-3ubuntu3 [8054 kB]
Get:8 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libxml2 amd64 2.9.4+dfsg1-6.1ubuntu1.2 [663 kB]
Get:9 http://archive.ubuntu.com/ubuntu bionic/main amd64 shared-mime-info amd64 1.9-2 [426 kB]
Get:10 http://archive.ubuntu.com/ubuntu bionic/main amd64 xdg-user-dirs amd64 0.17-1ubuntu1 [48.0 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic/main amd64 libusb-1.0-0 amd64 2:1.0.21-2 [43.3 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic/main amd64 bc amd64 1.07.1-2 [86.2 kB]
Get:13 http://archive.ubuntu.com/ubuntu bionic/main amd64 libbison-dev amd64 2:3.0.4.dfsg-1build1 [339 kB]
Get:14 http://archive.ubuntu.com/ubuntu bionic/main amd64 bison amd64 2:3.0.4.dfsg-1build1 [266 kB]
Get:15 http://archive.ubuntu.com/ubuntu bionic/universe amd64 gperf amd64 3.1-1 [103 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/main amd64 libdata-dump-perl all 1.23-1 [27.0 kB]
Get:17 http://archive.ubuntu.com/ubuntu bionic/main amd64 libencode-locale-perl all 1.05-1 [12.3 kB]
Get:18 http://archive.ubuntu.com/ubuntu bionic/main amd64 libexpat1-dev amd64 2.2.5-3 [122 kB]
Get:19 http://archive.ubuntu.com/ubuntu bionic/main amd64 libtimedate-perl all 2.3000-2 [37.5 kB]
Get:20 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhttp-date-perl all 6.02-1 [10.4 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic/main amd64 libfile-listing-perl all 6.04-1 [9774 B]
Get:22 http://archive.ubuntu.com/ubuntu bionic/main amd64 libfl2 amd64 2.6.4-6 [11.4 kB]
Get:23 http://archive.ubuntu.com/ubuntu bionic/main amd64 libfl-dev amd64 2.6.4-6 [6320 B]
Get:24 http://archive.ubuntu.com/ubuntu bionic/main amd64 libfont-afm-perl all 1.20-2 [13.2 kB]
Get:25 http://archive.ubuntu.com/ubuntu bionic/main amd64 libgmpxx4ldbl amd64 2:6.1.2+dfsg-2 [8964 B]
Get:26 http://archive.ubuntu.com/ubuntu bionic/main amd64 libgmp-dev amd64 2:6.1.2+dfsg-2 [316 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhtml-tagset-perl all 3.20-3 [12.1 kB]
Get:28 http://archive.ubuntu.com/ubuntu bionic/main amd64 liburi-perl all 1.73-1 [77.2 kB]
Get:29 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhtml-parser-perl amd64 3.72-3build1 [85.9 kB]
Get:30 http://archive.ubuntu.com/ubuntu bionic/main amd64 libio-html-perl all 1.001-1 [14.9 kB]
Get:31 http://archive.ubuntu.com/ubuntu bionic/main amd64 liblwp-mediatypes-perl all 6.02-1 [21.7 kB]
Get:32 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhttp-message-perl all 6.14-1 [72.1 kB]
Get:33 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhtml-form-perl all 6.03-1 [23.5 kB]
Get:34 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhtml-tree-perl all 5.07-1 [200 kB]
Get:35 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhtml-format-perl all 2.12-1 [41.3 kB]
Get:36 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhttp-cookies-perl all 6.04-1 [17.2 kB]
Get:37 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhttp-daemon-perl all 6.01-1 [17.0 kB]
Get:38 http://archive.ubuntu.com/ubuntu bionic/main amd64 libhttp-negotiate-perl all 6.00-2 [13.4 kB]
Get:39 http://archive.ubuntu.com/ubuntu bionic/main amd64 perl-openssl-defaults amd64 3build1 [7012 B]
Get:40 http://archive.ubuntu.com/ubuntu bionic/main amd64 libnet-ssleay-perl amd64 1.84-1build1 [282 kB]
Get:41 http://archive.ubuntu.com/ubuntu bionic/main amd64 libio-socket-ssl-perl all 2.056-1 [172 kB]
Get:42 http://archive.ubuntu.com/ubuntu bionic/main amd64 libltdl7 amd64 2.4.6-2 [38.8 kB]
Get:43 http://archive.ubuntu.com/ubuntu bionic/main amd64 libltdl-dev amd64 2.4.6-2 [162 kB]
Get:44 http://archive.ubuntu.com/ubuntu bionic/main amd64 libnet-http-perl all 6.17-1 [22.7 kB]
Get:45 http://archive.ubuntu.com/ubuntu bionic/main amd64 libtry-tiny-perl all 0.30-1 [20.5 kB]
Get:46 http://archive.ubuntu.com/ubuntu bionic/main amd64 libwww-robotrules-perl all 6.01-1 [14.1 kB]
Get:47 http://archive.ubuntu.com/ubuntu bionic/main amd64 libwww-perl all 6.31-1 [137 kB]
Get:48 http://archive.ubuntu.com/ubuntu bionic/main amd64 liblwp-protocol-https-perl all 6.07-2 [8284 B]
Get:49 http://archive.ubuntu.com/ubuntu bionic/main amd64 libnet-smtp-ssl-perl all 1.04-1 [5948 B]
Get:50 http://archive.ubuntu.com/ubuntu bionic/main amd64 libmailtools-perl all 2.18-1 [74.0 kB]
Get:51 http://archive.ubuntu.com/ubuntu bionic/main amd64 libmpfr-dev amd64 4.0.1-1 [249 kB]
Get:52 http://archive.ubuntu.com/ubuntu bionic/universe amd64 libtext-unidecode-perl all 1.30-1 [99.0 kB]
Get:53 http://archive.ubuntu.com/ubuntu bionic/main amd64 libtool all 2.4.6-2 [194 kB]
Get:54 http://archive.ubuntu.com/ubuntu bionic/main amd64 libusb-1.0-0-dev amd64 2:1.0.21-2 [60.5 kB]
Get:55 http://archive.ubuntu.com/ubuntu bionic/main amd64 libusb-1.0-doc all 2:1.0.21-2 [170 kB]
Get:56 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxml-namespacesupport-perl all 1.12-1 [13.2 kB]
Get:57 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxml-sax-base-perl all 1.09-1 [18.8 kB]
Get:58 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxml-sax-perl all 0.99+dfsg-2ubuntu1 [64.6 kB]
Get:59 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxml-libxml-perl amd64 2.0128+dfsg-5 [316 kB]
Get:60 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxml-parser-perl amd64 2.44-2build3 [199 kB]
Get:61 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxml-sax-expat-perl all 0.40-2 [11.5 kB]
Get:62 http://archive.ubuntu.com/ubuntu bionic/main amd64 patchutils amd64 0.3.4-2 [71.1 kB]
Get:63 http://archive.ubuntu.com/ubuntu bionic/main amd64 pkg-config amd64 0.29.1-0ubuntu2 [45.0 kB]
Get:64 http://archive.ubuntu.com/ubuntu bionic/universe amd64 texinfo amd64 6.5.0.dfsg.1-2 [752 kB]
Get:65 http://archive.ubuntu.com/ubuntu bionic/main amd64 device-tree-compiler amd64 1.4.5-3 [239 kB]
Get:66 http://archive.ubuntu.com/ubuntu bionic/main amd64 libauthen-sasl-perl all 2.1600-1 [48.7 kB]
Get:67 http://archive.ubuntu.com/ubuntu bionic/main amd64 libmpc-dev amd64 1.1.0-1 [50.5 kB]
debconf: delaying package configuration, since apt-utils is not installed
Fetched 16.7 MB in 15s (1105 kB/s)
Selecting previously unselected package flex.
(Reading database ... 28627 files and directories currently installed.)
Preparing to unpack .../00-flex_2.6.4-6_amd64.deb ...
Unpacking flex (2.6.4-6) ...
Selecting previously unselected package gawk.
Preparing to unpack .../01-gawk_1%3a4.1.4+dfsg-1build1_amd64.deb ...
Unpacking gawk (1:4.1.4+dfsg-1build1) ...
Selecting previously unselected package ucf.
Preparing to unpack .../02-ucf_3.0038_all.deb ...
Moving old data out of the way
Unpacking ucf (3.0038) ...
Selecting previously unselected package tex-common.
Preparing to unpack .../03-tex-common_6.09_all.deb ...
Unpacking tex-common (6.09) ...
Selecting previously unselected package libglib2.0-0:amd64.
Preparing to unpack .../04-libglib2.0-0_2.56.3-0ubuntu0.18.04.1_amd64.deb ...
Unpacking libglib2.0-0:amd64 (2.56.3-0ubuntu0.18.04.1) ...
Selecting previously unselected package libglib2.0-data.
Preparing to unpack .../05-libglib2.0-data_2.56.3-0ubuntu0.18.04.1_all.deb ...
Unpacking libglib2.0-data (2.56.3-0ubuntu0.18.04.1) ...
Selecting previously unselected package libicu60:amd64.
Preparing to unpack .../06-libicu60_60.2-3ubuntu3_amd64.deb ...
Unpacking libicu60:amd64 (60.2-3ubuntu3) ...
Selecting previously unselected package libxml2:amd64.
Preparing to unpack .../07-libxml2_2.9.4+dfsg1-6.1ubuntu1.2_amd64.deb ...
Unpacking libxml2:amd64 (2.9.4+dfsg1-6.1ubuntu1.2) ...
Selecting previously unselected package shared-mime-info.
Preparing to unpack .../08-shared-mime-info_1.9-2_amd64.deb ...
Unpacking shared-mime-info (1.9-2) ...
Selecting previously unselected package xdg-user-dirs.
Preparing to unpack .../09-xdg-user-dirs_0.17-1ubuntu1_amd64.deb ...
Unpacking xdg-user-dirs (0.17-1ubuntu1) ...
Selecting previously unselected package libusb-1.0-0:amd64.
Preparing to unpack .../10-libusb-1.0-0_2%3a1.0.21-2_amd64.deb ...
Unpacking libusb-1.0-0:amd64 (2:1.0.21-2) ...
Selecting previously unselected package bc.
Preparing to unpack .../11-bc_1.07.1-2_amd64.deb ...
Unpacking bc (1.07.1-2) ...
Selecting previously unselected package libbison-dev:amd64.
Preparing to unpack .../12-libbison-dev_2%3a3.0.4.dfsg-1build1_amd64.deb ...
Unpacking libbison-dev:amd64 (2:3.0.4.dfsg-1build1) ...
Selecting previously unselected package bison.
Preparing to unpack .../13-bison_2%3a3.0.4.dfsg-1build1_amd64.deb ...
Unpacking bison (2:3.0.4.dfsg-1build1) ...
Selecting previously unselected package gperf.
Preparing to unpack .../14-gperf_3.1-1_amd64.deb ...
Unpacking gperf (3.1-1) ...
Selecting previously unselected package libdata-dump-perl.
Preparing to unpack .../15-libdata-dump-perl_1.23-1_all.deb ...
Unpacking libdata-dump-perl (1.23-1) ...
Selecting previously unselected package libencode-locale-perl.
Preparing to unpack .../16-libencode-locale-perl_1.05-1_all.deb ...
Unpacking libencode-locale-perl (1.05-1) ...
Selecting previously unselected package libexpat1-dev:amd64.
Preparing to unpack .../17-libexpat1-dev_2.2.5-3_amd64.deb ...
Unpacking libexpat1-dev:amd64 (2.2.5-3) ...
Selecting previously unselected package libtimedate-perl.
Preparing to unpack .../18-libtimedate-perl_2.3000-2_all.deb ...
Unpacking libtimedate-perl (2.3000-2) ...
Selecting previously unselected package libhttp-date-perl.
Preparing to unpack .../19-libhttp-date-perl_6.02-1_all.deb ...
Unpacking libhttp-date-perl (6.02-1) ...
Selecting previously unselected package libfile-listing-perl.
Preparing to unpack .../20-libfile-listing-perl_6.04-1_all.deb ...
Unpacking libfile-listing-perl (6.04-1) ...
Selecting previously unselected package libfl2:amd64.
Preparing to unpack .../21-libfl2_2.6.4-6_amd64.deb ...
Unpacking libfl2:amd64 (2.6.4-6) ...
Selecting previously unselected package libfl-dev:amd64.
Preparing to unpack .../22-libfl-dev_2.6.4-6_amd64.deb ...
Unpacking libfl-dev:amd64 (2.6.4-6) ...
Selecting previously unselected package libfont-afm-perl.
Preparing to unpack .../23-libfont-afm-perl_1.20-2_all.deb ...
Unpacking libfont-afm-perl (1.20-2) ...
Selecting previously unselected package libgmpxx4ldbl:amd64.
Preparing to unpack .../24-libgmpxx4ldbl_2%3a6.1.2+dfsg-2_amd64.deb ...
Unpacking libgmpxx4ldbl:amd64 (2:6.1.2+dfsg-2) ...
Selecting previously unselected package libgmp-dev:amd64.
Preparing to unpack .../25-libgmp-dev_2%3a6.1.2+dfsg-2_amd64.deb ...
Unpacking libgmp-dev:amd64 (2:6.1.2+dfsg-2) ...
Selecting previously unselected package libhtml-tagset-perl.
Preparing to unpack .../26-libhtml-tagset-perl_3.20-3_all.deb ...
Unpacking libhtml-tagset-perl (3.20-3) ...
Selecting previously unselected package liburi-perl.
Preparing to unpack .../27-liburi-perl_1.73-1_all.deb ...
Unpacking liburi-perl (1.73-1) ...
Selecting previously unselected package libhtml-parser-perl.
Preparing to unpack .../28-libhtml-parser-perl_3.72-3build1_amd64.deb ...
Unpacking libhtml-parser-perl (3.72-3build1) ...
Selecting previously unselected package libio-html-perl.
Preparing to unpack .../29-libio-html-perl_1.001-1_all.deb ...
Unpacking libio-html-perl (1.001-1) ...
Selecting previously unselected package liblwp-mediatypes-perl.
Preparing to unpack .../30-liblwp-mediatypes-perl_6.02-1_all.deb ...
Unpacking liblwp-mediatypes-perl (6.02-1) ...
Selecting previously unselected package libhttp-message-perl.
Preparing to unpack .../31-libhttp-message-perl_6.14-1_all.deb ...
Unpacking libhttp-message-perl (6.14-1) ...
Selecting previously unselected package libhtml-form-perl.
Preparing to unpack .../32-libhtml-form-perl_6.03-1_all.deb ...
Unpacking libhtml-form-perl (6.03-1) ...
Selecting previously unselected package libhtml-tree-perl.
Preparing to unpack .../33-libhtml-tree-perl_5.07-1_all.deb ...
Unpacking libhtml-tree-perl (5.07-1) ...
Selecting previously unselected package libhtml-format-perl.
Preparing to unpack .../34-libhtml-format-perl_2.12-1_all.deb ...
Unpacking libhtml-format-perl (2.12-1) ...
Selecting previously unselected package libhttp-cookies-perl.
Preparing to unpack .../35-libhttp-cookies-perl_6.04-1_all.deb ...
Unpacking libhttp-cookies-perl (6.04-1) ...
Selecting previously unselected package libhttp-daemon-perl.
Preparing to unpack .../36-libhttp-daemon-perl_6.01-1_all.deb ...
Unpacking libhttp-daemon-perl (6.01-1) ...
Selecting previously unselected package libhttp-negotiate-perl.
Preparing to unpack .../37-libhttp-negotiate-perl_6.00-2_all.deb ...
Unpacking libhttp-negotiate-perl (6.00-2) ...
Selecting previously unselected package perl-openssl-defaults:amd64.
Preparing to unpack .../38-perl-openssl-defaults_3build1_amd64.deb ...
Unpacking perl-openssl-defaults:amd64 (3build1) ...
Selecting previously unselected package libnet-ssleay-perl.
Preparing to unpack .../39-libnet-ssleay-perl_1.84-1build1_amd64.deb ...
Unpacking libnet-ssleay-perl (1.84-1build1) ...
Selecting previously unselected package libio-socket-ssl-perl.
Preparing to unpack .../40-libio-socket-ssl-perl_2.056-1_all.deb ...
Unpacking libio-socket-ssl-perl (2.056-1) ...
Selecting previously unselected package libltdl7:amd64.
Preparing to unpack .../41-libltdl7_2.4.6-2_amd64.deb ...
Unpacking libltdl7:amd64 (2.4.6-2) ...
Selecting previously unselected package libltdl-dev:amd64.
Preparing to unpack .../42-libltdl-dev_2.4.6-2_amd64.deb ...
Unpacking libltdl-dev:amd64 (2.4.6-2) ...
Selecting previously unselected package libnet-http-perl.
Preparing to unpack .../43-libnet-http-perl_6.17-1_all.deb ...
Unpacking libnet-http-perl (6.17-1) ...
Selecting previously unselected package libtry-tiny-perl.
Preparing to unpack .../44-libtry-tiny-perl_0.30-1_all.deb ...
Unpacking libtry-tiny-perl (0.30-1) ...
Selecting previously unselected package libwww-robotrules-perl.
Preparing to unpack .../45-libwww-robotrules-perl_6.01-1_all.deb ...
Unpacking libwww-robotrules-perl (6.01-1) ...
Selecting previously unselected package libwww-perl.
Preparing to unpack .../46-libwww-perl_6.31-1_all.deb ...
Unpacking libwww-perl (6.31-1) ...
Selecting previously unselected package liblwp-protocol-https-perl.
Preparing to unpack .../47-liblwp-protocol-https-perl_6.07-2_all.deb ...
Unpacking liblwp-protocol-https-perl (6.07-2) ...
Selecting previously unselected package libnet-smtp-ssl-perl.
Preparing to unpack .../48-libnet-smtp-ssl-perl_1.04-1_all.deb ...
Unpacking libnet-smtp-ssl-perl (1.04-1) ...
Selecting previously unselected package libmailtools-perl.
Preparing to unpack .../49-libmailtools-perl_2.18-1_all.deb ...
Unpacking libmailtools-perl (2.18-1) ...
Selecting previously unselected package libmpfr-dev:amd64.
Preparing to unpack .../50-libmpfr-dev_4.0.1-1_amd64.deb ...
Unpacking libmpfr-dev:amd64 (4.0.1-1) ...
Selecting previously unselected package libtext-unidecode-perl.
Preparing to unpack .../51-libtext-unidecode-perl_1.30-1_all.deb ...
Unpacking libtext-unidecode-perl (1.30-1) ...
Selecting previously unselected package libtool.
Preparing to unpack .../52-libtool_2.4.6-2_all.deb ...
Unpacking libtool (2.4.6-2) ...
Selecting previously unselected package libusb-1.0-0-dev:amd64.
Preparing to unpack .../53-libusb-1.0-0-dev_2%3a1.0.21-2_amd64.deb ...
Unpacking libusb-1.0-0-dev:amd64 (2:1.0.21-2) ...
Selecting previously unselected package libusb-1.0-doc.
Preparing to unpack .../54-libusb-1.0-doc_2%3a1.0.21-2_all.deb ...
Unpacking libusb-1.0-doc (2:1.0.21-2) ...
Selecting previously unselected package libxml-namespacesupport-perl.
Preparing to unpack .../55-libxml-namespacesupport-perl_1.12-1_all.deb ...
Unpacking libxml-namespacesupport-perl (1.12-1) ...
Selecting previously unselected package libxml-sax-base-perl.
Preparing to unpack .../56-libxml-sax-base-perl_1.09-1_all.deb ...
Unpacking libxml-sax-base-perl (1.09-1) ...
Selecting previously unselected package libxml-sax-perl.
Preparing to unpack .../57-libxml-sax-perl_0.99+dfsg-2ubuntu1_all.deb ...
Unpacking libxml-sax-perl (0.99+dfsg-2ubuntu1) ...
Selecting previously unselected package libxml-libxml-perl.
Preparing to unpack .../58-libxml-libxml-perl_2.0128+dfsg-5_amd64.deb ...
Unpacking libxml-libxml-perl (2.0128+dfsg-5) ...
Selecting previously unselected package libxml-parser-perl.
Preparing to unpack .../59-libxml-parser-perl_2.44-2build3_amd64.deb ...
Unpacking libxml-parser-perl (2.44-2build3) ...
Selecting previously unselected package libxml-sax-expat-perl.
Preparing to unpack .../60-libxml-sax-expat-perl_0.40-2_all.deb ...
Unpacking libxml-sax-expat-perl (0.40-2) ...
Selecting previously unselected package patchutils.
Preparing to unpack .../61-patchutils_0.3.4-2_amd64.deb ...
Unpacking patchutils (0.3.4-2) ...
Selecting previously unselected package pkg-config.
Preparing to unpack .../62-pkg-config_0.29.1-0ubuntu2_amd64.deb ...
Unpacking pkg-config (0.29.1-0ubuntu2) ...
Selecting previously unselected package texinfo.
Preparing to unpack .../63-texinfo_6.5.0.dfsg.1-2_amd64.deb ...
Unpacking texinfo (6.5.0.dfsg.1-2) ...
Selecting previously unselected package device-tree-compiler.
Preparing to unpack .../64-device-tree-compiler_1.4.5-3_amd64.deb ...
Unpacking device-tree-compiler (1.4.5-3) ...
Selecting previously unselected package libauthen-sasl-perl.
Preparing to unpack .../65-libauthen-sasl-perl_2.1600-1_all.deb ...
Unpacking libauthen-sasl-perl (2.1600-1) ...
Selecting previously unselected package libmpc-dev:amd64.
Preparing to unpack .../66-libmpc-dev_1.1.0-1_amd64.deb ...
Unpacking libmpc-dev:amd64 (1.1.0-1) ...
Setting up libhtml-tagset-perl (3.20-3) ...
Setting up libtool (2.4.6-2) ...
Setting up libtry-tiny-perl (0.30-1) ...
Setting up libicu60:amd64 (60.2-3ubuntu3) ...
Setting up libfont-afm-perl (1.20-2) ...
Setting up libxml-namespacesupport-perl (1.12-1) ...
Setting up libencode-locale-perl (1.05-1) ...
Setting up flex (2.6.4-6) ...
Setting up libusb-1.0-doc (2:1.0.21-2) ...
Setting up libtimedate-perl (2.3000-2) ...
Setting up perl-openssl-defaults:amd64 (3build1) ...
Setting up libglib2.0-0:amd64 (2.56.3-0ubuntu0.18.04.1) ...
No schema files found: doing nothing.
Setting up libio-html-perl (1.001-1) ...
Setting up libtext-unidecode-perl (1.30-1) ...
Setting up gperf (3.1-1) ...
Setting up gawk (1:4.1.4+dfsg-1build1) ...
Setting up ucf (3.0038) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
Setting up libxml2:amd64 (2.9.4+dfsg1-6.1ubuntu1.2) ...
Setting up libxml-sax-base-perl (1.09-1) ...
Setting up pkg-config (0.29.1-0ubuntu2) ...
Setting up libglib2.0-data (2.56.3-0ubuntu0.18.04.1) ...
Setting up libusb-1.0-0:amd64 (2:1.0.21-2) ...
Setting up liblwp-mediatypes-perl (6.02-1) ...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Setting up patchutils (0.3.4-2) ...
Setting up liburi-perl (1.73-1) ...
Setting up libdata-dump-perl (1.23-1) ...
Setting up libusb-1.0-0-dev:amd64 (2:1.0.21-2) ...
Setting up libltdl7:amd64 (2.4.6-2) ...
Setting up libhtml-parser-perl (3.72-3build1) ...
Setting up libbison-dev:amd64 (2:3.0.4.dfsg-1build1) ...
Setting up libfl2:amd64 (2.6.4-6) ...
Setting up libexpat1-dev:amd64 (2.2.5-3) ...
Setting up shared-mime-info (1.9-2) ...
Setting up libnet-http-perl (6.17-1) ...
Setting up device-tree-compiler (1.4.5-3) ...
Setting up bison (2:3.0.4.dfsg-1build1) ...
update-alternatives: using /usr/bin/bison.yacc to provide /usr/bin/yacc (yacc) in auto mode
update-alternatives: warning: skip creation of /usr/share/man/man1/yacc.1.gz because associated file /usr/share/man/man1/bison.yacc.1.gz (of link group yacc) doesn't exist
Setting up libgmpxx4ldbl:amd64 (2:6.1.2+dfsg-2) ...
Setting up bc (1.07.1-2) ...
Setting up xdg-user-dirs (0.17-1ubuntu1) ...
Setting up libwww-robotrules-perl (6.01-1) ...
Setting up libauthen-sasl-perl (2.1600-1) ...
Setting up libxml-sax-perl (0.99+dfsg-2ubuntu1) ...
update-perl-sax-parsers: Registering Perl SAX parser XML::SAX::PurePerl with priority 10...
update-perl-sax-parsers: Updating overall Perl SAX parser modules info file...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline

Creating config file /etc/perl/XML/SAX/ParserDetails.ini with new version
Setting up libgmp-dev:amd64 (2:6.1.2+dfsg-2) ...
Setting up libhttp-date-perl (6.02-1) ...
Setting up tex-common (6.09) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
update-language: texlive-base not installed and configured, doing nothing!
Setting up libltdl-dev:amd64 (2.4.6-2) ...
Setting up libnet-ssleay-perl (1.84-1build1) ...
Setting up libio-socket-ssl-perl (2.056-1) ...
Setting up libhtml-tree-perl (5.07-1) ...
Setting up libfl-dev:amd64 (2.6.4-6) ...
Setting up libfile-listing-perl (6.04-1) ...
Setting up libhttp-message-perl (6.14-1) ...
Setting up libxml-libxml-perl (2.0128+dfsg-5) ...
update-perl-sax-parsers: Registering Perl SAX parser XML::LibXML::SAX::Parser with priority 50...
update-perl-sax-parsers: Registering Perl SAX parser XML::LibXML::SAX with priority 50...
update-perl-sax-parsers: Updating overall Perl SAX parser modules info file...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
Replacing config file /etc/perl/XML/SAX/ParserDetails.ini with new version
Setting up libhttp-negotiate-perl (6.00-2) ...
Setting up libmpfr-dev:amd64 (4.0.1-1) ...
Setting up libnet-smtp-ssl-perl (1.04-1) ...
Setting up libhtml-format-perl (2.12-1) ...
Setting up libhttp-cookies-perl (6.04-1) ...
Setting up libhttp-daemon-perl (6.01-1) ...
Setting up libhtml-form-perl (6.03-1) ...
Setting up texinfo (6.5.0.dfsg.1-2) ...
Setting up libmpc-dev:amd64 (1.1.0-1) ...
Setting up libmailtools-perl (2.18-1) ...
Setting up liblwp-protocol-https-perl (6.07-2) ...
Setting up libwww-perl (6.31-1) ...
Setting up libxml-parser-perl (2.44-2build3) ...
Setting up libxml-sax-expat-perl (0.40-2) ...
update-perl-sax-parsers: Registering Perl SAX parser XML::SAX::Expat with priority 50...
update-perl-sax-parsers: Updating overall Perl SAX parser modules info file...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
Replacing config file /etc/perl/XML/SAX/ParserDetails.ini with new version
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Removing intermediate container 7f779bd470f4
 ---> 51aa923d90de
Step 6/14 : RUN apt-get update && apt-get install -y     gdb     git  && rm -rf /var/lib/apt/lists/*
 ---> Running in fd03dc8a2e7e
Get:1 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
Get:2 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
Get:3 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:4 http://security.ubuntu.com/ubuntu bionic-security/main i386 Packages [257 kB]
Get:5 http://security.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [3440 B]
Get:6 http://security.ubuntu.com/ubuntu bionic-security/universe i386 Packages [153 kB]
Get:7 http://security.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [156 kB]
Get:8 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Get:9 http://security.ubuntu.com/ubuntu bionic-security/multiverse i386 Packages [3626 B]
Get:10 http://security.ubuntu.com/ubuntu bionic-security/main amd64 Packages [345 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic/restricted i386 Packages [13.5 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic/universe i386 Packages [11.3 MB]
Get:13 http://archive.ubuntu.com/ubuntu bionic/main i386 Packages [1328 kB]
Get:14 http://archive.ubuntu.com/ubuntu bionic/multiverse amd64 Packages [186 kB]
Get:15 http://archive.ubuntu.com/ubuntu bionic/main amd64 Packages [1344 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/multiverse i386 Packages [177 kB]
Get:17 http://archive.ubuntu.com/ubuntu bionic/restricted amd64 Packages [13.5 kB]
Get:18 http://archive.ubuntu.com/ubuntu bionic/universe amd64 Packages [11.3 MB]
Get:19 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse i386 Packages [7131 B]
Get:20 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [691 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse amd64 Packages [6963 B]
Get:22 http://archive.ubuntu.com/ubuntu bionic-updates/universe i386 Packages [930 kB]
Get:23 http://archive.ubuntu.com/ubuntu bionic-updates/restricted amd64 Packages [10.8 kB]
Get:24 http://archive.ubuntu.com/ubuntu bionic-updates/main i386 Packages [593 kB]
Get:25 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [943 kB]
Get:26 http://archive.ubuntu.com/ubuntu bionic-updates/restricted i386 Packages [10.7 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic-backports/universe amd64 Packages [3650 B]
Get:28 http://archive.ubuntu.com/ubuntu bionic-backports/universe i386 Packages [3646 B]
Fetched 30.3 MB in 16s (1912 kB/s)
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
  gdbserver git-man less libbabeltrace1 libbsd0 libc6-dbg libcurl3-gnutls
  libdw1 libedit2 libelf1 liberror-perl libmpdec2 libpython3.6
  libpython3.6-minimal libpython3.6-stdlib libssl1.0.0 libx11-6 libx11-data
  libxau6 libxcb1 libxdmcp6 libxext6 libxmuu1 multiarch-support openssh-client
  xauth
Suggested packages:
  gdb-doc gettext-base git-daemon-run | git-daemon-sysvinit git-doc git-el
  git-email git-gui gitk gitweb git-cvs git-mediawiki git-svn keychain
  libpam-ssh monkeysphere ssh-askpass
The following NEW packages will be installed:
  gdb gdbserver git git-man less libbabeltrace1 libbsd0 libc6-dbg
  libcurl3-gnutls libdw1 libedit2 libelf1 liberror-perl libmpdec2 libpython3.6
  libpython3.6-minimal libpython3.6-stdlib libssl1.0.0 libx11-6 libx11-data
  libxau6 libxcb1 libxdmcp6 libxext6 libxmuu1 multiarch-support openssh-client
  xauth
0 upgraded, 28 newly installed, 0 to remove and 3 not upgraded.
Need to get 20.2 MB of archives.
After this operation, 115 MB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu bionic/main amd64 multiarch-support amd64 2.27-3ubuntu1 [6916 B]
Get:2 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxau6 amd64 1:1.0.8-1 [8376 B]
Get:3 http://archive.ubuntu.com/ubuntu bionic/main amd64 libbsd0 amd64 0.8.7-1 [41.5 kB]
Get:4 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxdmcp6 amd64 1:1.1.2-3 [10.7 kB]
Get:5 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxcb1 amd64 1.13-1 [45.6 kB]
Get:6 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libx11-data all 2:1.6.4-3ubuntu0.2 [113 kB]
Get:7 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libx11-6 amd64 2:1.6.4-3ubuntu0.2 [569 kB]
Get:8 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxext6 amd64 2:1.3.3-1 [29.4 kB]
Get:9 http://archive.ubuntu.com/ubuntu bionic/main amd64 less amd64 487-0.1 [112 kB]
Get:10 http://archive.ubuntu.com/ubuntu bionic/main amd64 libelf1 amd64 0.170-0.4 [44.1 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic/main amd64 libmpdec2 amd64 2.4.2-1ubuntu1 [84.1 kB]
Get:12 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6-minimal amd64 3.6.7-1~18.04 [531 kB]
Get:13 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6-stdlib amd64 3.6.7-1~18.04 [1711 kB]
Get:14 http://archive.ubuntu.com/ubuntu bionic/main amd64 libedit2 amd64 3.1-20170329-1 [76.9 kB]
Get:15 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libssl1.0.0 amd64 1.0.2n-1ubuntu5.3 [1088 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic/main amd64 libxmuu1 amd64 2:1.1.2-2 [9674 B]
Get:17 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 openssh-client amd64 1:7.6p1-4ubuntu0.2 [611 kB]
Get:18 http://archive.ubuntu.com/ubuntu bionic/main amd64 xauth amd64 1:1.0.10-1 [24.6 kB]
Get:19 http://archive.ubuntu.com/ubuntu bionic/main amd64 libdw1 amd64 0.170-0.4 [203 kB]
Get:20 http://archive.ubuntu.com/ubuntu bionic/main amd64 libbabeltrace1 amd64 1.5.5-1 [154 kB]
Get:21 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6 amd64 3.6.7-1~18.04 [1415 kB]
Get:22 http://archive.ubuntu.com/ubuntu bionic/main amd64 gdb amd64 8.1-0ubuntu3 [2937 kB]
Get:23 http://archive.ubuntu.com/ubuntu bionic/main amd64 gdbserver amd64 8.1-0ubuntu3 [282 kB]
Get:24 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 libcurl3-gnutls amd64 7.58.0-2ubuntu3.6 [212 kB]
Get:25 http://archive.ubuntu.com/ubuntu bionic/main amd64 liberror-perl all 0.17025-1 [22.8 kB]
Get:26 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 git-man all 1:2.17.1-1ubuntu0.4 [803 kB]
Get:27 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 git amd64 1:2.17.1-1ubuntu0.4 [3907 kB]
Get:28 http://archive.ubuntu.com/ubuntu bionic/main amd64 libc6-dbg amd64 2.27-3ubuntu1 [5161 kB]
debconf: delaying package configuration, since apt-utils is not installed
Fetched 20.2 MB in 10s (2052 kB/s)
Selecting previously unselected package multiarch-support.
(Reading database ... 31104 files and directories currently installed.)
Preparing to unpack .../multiarch-support_2.27-3ubuntu1_amd64.deb ...
Unpacking multiarch-support (2.27-3ubuntu1) ...
Setting up multiarch-support (2.27-3ubuntu1) ...
Selecting previously unselected package libxau6:amd64.
(Reading database ... 31107 files and directories currently installed.)
Preparing to unpack .../00-libxau6_1%3a1.0.8-1_amd64.deb ...
Unpacking libxau6:amd64 (1:1.0.8-1) ...
Selecting previously unselected package libbsd0:amd64.
Preparing to unpack .../01-libbsd0_0.8.7-1_amd64.deb ...
Unpacking libbsd0:amd64 (0.8.7-1) ...
Selecting previously unselected package libxdmcp6:amd64.
Preparing to unpack .../02-libxdmcp6_1%3a1.1.2-3_amd64.deb ...
Unpacking libxdmcp6:amd64 (1:1.1.2-3) ...
Selecting previously unselected package libxcb1:amd64.
Preparing to unpack .../03-libxcb1_1.13-1_amd64.deb ...
Unpacking libxcb1:amd64 (1.13-1) ...
Selecting previously unselected package libx11-data.
Preparing to unpack .../04-libx11-data_2%3a1.6.4-3ubuntu0.2_all.deb ...
Unpacking libx11-data (2:1.6.4-3ubuntu0.2) ...
Selecting previously unselected package libx11-6:amd64.
Preparing to unpack .../05-libx11-6_2%3a1.6.4-3ubuntu0.2_amd64.deb ...
Unpacking libx11-6:amd64 (2:1.6.4-3ubuntu0.2) ...
Selecting previously unselected package libxext6:amd64.
Preparing to unpack .../06-libxext6_2%3a1.3.3-1_amd64.deb ...
Unpacking libxext6:amd64 (2:1.3.3-1) ...
Selecting previously unselected package less.
Preparing to unpack .../07-less_487-0.1_amd64.deb ...
Unpacking less (487-0.1) ...
Selecting previously unselected package libelf1:amd64.
Preparing to unpack .../08-libelf1_0.170-0.4_amd64.deb ...
Unpacking libelf1:amd64 (0.170-0.4) ...
Selecting previously unselected package libmpdec2:amd64.
Preparing to unpack .../09-libmpdec2_2.4.2-1ubuntu1_amd64.deb ...
Unpacking libmpdec2:amd64 (2.4.2-1ubuntu1) ...
Selecting previously unselected package libpython3.6-minimal:amd64.
Preparing to unpack .../10-libpython3.6-minimal_3.6.7-1~18.04_amd64.deb ...
Unpacking libpython3.6-minimal:amd64 (3.6.7-1~18.04) ...
Selecting previously unselected package libpython3.6-stdlib:amd64.
Preparing to unpack .../11-libpython3.6-stdlib_3.6.7-1~18.04_amd64.deb ...
Unpacking libpython3.6-stdlib:amd64 (3.6.7-1~18.04) ...
Selecting previously unselected package libedit2:amd64.
Preparing to unpack .../12-libedit2_3.1-20170329-1_amd64.deb ...
Unpacking libedit2:amd64 (3.1-20170329-1) ...
Selecting previously unselected package libssl1.0.0:amd64.
Preparing to unpack .../13-libssl1.0.0_1.0.2n-1ubuntu5.3_amd64.deb ...
Unpacking libssl1.0.0:amd64 (1.0.2n-1ubuntu5.3) ...
Selecting previously unselected package libxmuu1:amd64.
Preparing to unpack .../14-libxmuu1_2%3a1.1.2-2_amd64.deb ...
Unpacking libxmuu1:amd64 (2:1.1.2-2) ...
Selecting previously unselected package openssh-client.
Preparing to unpack .../15-openssh-client_1%3a7.6p1-4ubuntu0.2_amd64.deb ...
Unpacking openssh-client (1:7.6p1-4ubuntu0.2) ...
Selecting previously unselected package xauth.
Preparing to unpack .../16-xauth_1%3a1.0.10-1_amd64.deb ...
Unpacking xauth (1:1.0.10-1) ...
Selecting previously unselected package libdw1:amd64.
Preparing to unpack .../17-libdw1_0.170-0.4_amd64.deb ...
Unpacking libdw1:amd64 (0.170-0.4) ...
Selecting previously unselected package libbabeltrace1:amd64.
Preparing to unpack .../18-libbabeltrace1_1.5.5-1_amd64.deb ...
Unpacking libbabeltrace1:amd64 (1.5.5-1) ...
Selecting previously unselected package libpython3.6:amd64.
Preparing to unpack .../19-libpython3.6_3.6.7-1~18.04_amd64.deb ...
Unpacking libpython3.6:amd64 (3.6.7-1~18.04) ...
Selecting previously unselected package gdb.
Preparing to unpack .../20-gdb_8.1-0ubuntu3_amd64.deb ...
Unpacking gdb (8.1-0ubuntu3) ...
Selecting previously unselected package gdbserver.
Preparing to unpack .../21-gdbserver_8.1-0ubuntu3_amd64.deb ...
Unpacking gdbserver (8.1-0ubuntu3) ...
Selecting previously unselected package libcurl3-gnutls:amd64.
Preparing to unpack .../22-libcurl3-gnutls_7.58.0-2ubuntu3.6_amd64.deb ...
Unpacking libcurl3-gnutls:amd64 (7.58.0-2ubuntu3.6) ...
Selecting previously unselected package liberror-perl.
Preparing to unpack .../23-liberror-perl_0.17025-1_all.deb ...
Unpacking liberror-perl (0.17025-1) ...
Selecting previously unselected package git-man.
Preparing to unpack .../24-git-man_1%3a2.17.1-1ubuntu0.4_all.deb ...
Unpacking git-man (1:2.17.1-1ubuntu0.4) ...
Selecting previously unselected package git.
Preparing to unpack .../25-git_1%3a2.17.1-1ubuntu0.4_amd64.deb ...
Unpacking git (1:2.17.1-1ubuntu0.4) ...
Selecting previously unselected package libc6-dbg:amd64.
Preparing to unpack .../26-libc6-dbg_2.27-3ubuntu1_amd64.deb ...
Unpacking libc6-dbg:amd64 (2.27-3ubuntu1) ...
Setting up libedit2:amd64 (3.1-20170329-1) ...
Setting up git-man (1:2.17.1-1ubuntu0.4) ...
Setting up less (487-0.1) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
Setting up libc6-dbg:amd64 (2.27-3ubuntu1) ...
Setting up libssl1.0.0:amd64 (1.0.2n-1ubuntu5.3) ...
debconf: unable to initialize frontend: Dialog
debconf: (TERM is not set, so the dialog frontend is not usable.)
debconf: falling back to frontend: Readline
Processing triggers for mime-support (3.60ubuntu1) ...
Setting up liberror-perl (0.17025-1) ...
Setting up libcurl3-gnutls:amd64 (7.58.0-2ubuntu3.6) ...
Setting up libelf1:amd64 (0.170-0.4) ...
Setting up libbsd0:amd64 (0.8.7-1) ...
Setting up libpython3.6-minimal:amd64 (3.6.7-1~18.04) ...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Setting up gdbserver (8.1-0ubuntu3) ...
Setting up libxdmcp6:amd64 (1:1.1.2-3) ...
Setting up openssh-client (1:7.6p1-4ubuntu0.2) ...
Setting up git (1:2.17.1-1ubuntu0.4) ...
Setting up libx11-data (2:1.6.4-3ubuntu0.2) ...
Setting up libxau6:amd64 (1:1.0.8-1) ...
Setting up libmpdec2:amd64 (2.4.2-1ubuntu1) ...
Setting up libpython3.6-stdlib:amd64 (3.6.7-1~18.04) ...
Setting up libdw1:amd64 (0.170-0.4) ...
Setting up libxcb1:amd64 (1.13-1) ...
Setting up libbabeltrace1:amd64 (1.5.5-1) ...
Setting up libpython3.6:amd64 (3.6.7-1~18.04) ...
Setting up libx11-6:amd64 (2:1.6.4-3ubuntu0.2) ...
Setting up libxmuu1:amd64 (2:1.1.2-2) ...
Setting up gdb (8.1-0ubuntu3) ...
Setting up libxext6:amd64 (2:1.3.3-1) ...
Setting up xauth (1:1.0.10-1) ...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Removing intermediate container fd03dc8a2e7e
 ---> a390f4fafb79
Step 7/14 : ADD vendor/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux.tar.bz2 /opt
 ---> ccd20a0ae639
Step 8/14 : ADD vendor/sniper-7.2.tgz /opt
 ---> 29c123aa8fc3
Step 9/14 : ENV PIN_HOME=/opt/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux
 ---> Running in b36dc3c53a12
Removing intermediate container b36dc3c53a12
 ---> 4b30340e869b
Step 10/14 : ENV SNIPER_HOME=/opt/sniper-7.2
 ---> Running in 6aa1d1752f59
Removing intermediate container 6aa1d1752f59
 ---> 1cf82c74307e
Step 11/14 : RUN echo "alias run-sniper='/opt/sniper-7.2/run-sniper'" >> ~/.bashrc
 ---> Running in e898f9bc9f5e
Removing intermediate container e898f9bc9f5e
 ---> b0db0c4cf870
Step 12/14 : RUN echo "alias test-sniper='cd /opt/sniper-7.2/test/fft; make run'" >> ~/.bashrc
 ---> Running in c311951ca459
Removing intermediate container c311951ca459
 ---> 5384fc790306
Step 13/14 : WORKDIR /nvmsim
 ---> Running in 7fab46aeda3f
Removing intermediate container 7fab46aeda3f
 ---> 2981a5dbcb44
Step 14/14 : ENTRYPOINT ["/bin/bash"]
 ---> Running in 32101fc2093e
Removing intermediate container 32101fc2093e
 ---> 377f0f77c1b8
Successfully built 377f0f77c1b8
Successfully tagged nvmsim/ubuntu-18.04-sniper-7.2:1.0.0
[william@odysseuss nvmsim]$ docker run -it --rm --privileged -v $NVMSIMPATH/shared:/nvmsim/ nvmsim/ubuntu-18.04-sniper-7.2:1.0.0
root@b142d56852cb:/nvmsim# cd /opt/sniper-7.2
root@b142d56852cb:/opt/sniper-7.2# make
Building for x86 (intel64)
[DOWNLO] mbuild
[DOWNLO] xed
[INSTAL] xed
[PYTHON VERSION] 2.7.15
[GIT VERSION] v10.0-298-g2be2d28
[GCC VERSION] 7
[EXTF PROCESSING] ./datafiles/files.cfg
[EXTF PROCESSING] ./datafiles/files-xregs.cfg
[EXTF PROCESSING] ./datafiles/files-amd.cfg
[EXTF PROCESSING] ./datafiles/amdxop/files.cfg
[EXTF PROCESSING] ./datafiles/mpx/files.cfg
[EXTF PROCESSING] ./datafiles/cet/files.cfg
[EXTF PROCESSING] ./datafiles/rdrand/files.cfg
[EXTF PROCESSING] ./datafiles/glm/files.cfg
[EXTF PROCESSING] ./datafiles/sha/files.cfg
[EXTF PROCESSING] ./datafiles/xsaveopt/files.cfg
[EXTF PROCESSING] ./datafiles/xsaves/files.cfg
[EXTF PROCESSING] ./datafiles/xsavec/files.cfg
[EXTF PROCESSING] ./datafiles/clflushopt/files.cfg
[EXTF PROCESSING] ./datafiles/rdseed/files.cfg
[EXTF PROCESSING] ./datafiles/fsgsbase/files.cfg
[EXTF PROCESSING] ./datafiles/smap/files.cfg
[EXTF PROCESSING] ./datafiles/sgx/files.cfg
[EXTF PROCESSING] ./datafiles/rdpid/files.cfg
[EXTF PROCESSING] ./datafiles/pt/files.cfg
[EXTF PROCESSING] ./datafiles/tremont/files.cfg
[EXTF PROCESSING] ./datafiles/movdir/files.cfg
[EXTF PROCESSING] ./datafiles/waitpkg/files.cfg
[EXTF PROCESSING] ./datafiles/cldemote/files.cfg
[EXTF PROCESSING] ./datafiles/sgx-enclv/files.cfg
[EXTF PROCESSING] ./datafiles/avx/files.cfg
[Clearing file list for type dec-spine: [ ./datafiles/xed-spine.txt ]] 
[EXTF PROCESSING] ./datafiles/ivbavx/files.cfg
[EXTF PROCESSING] ./datafiles/hswavx/files.cfg
[EXTF PROCESSING] ./datafiles/hswbmi/files.cfg
[EXTF PROCESSING] ./datafiles/hsw/files.cfg
[EXTF PROCESSING] ./datafiles/bdw/files.cfg
[EXTF PROCESSING] ./datafiles/skl/files.cfg
[EXTF PROCESSING] ./datafiles/skx/files.cfg
[EXTF PROCESSING] ./datafiles/pku/files.cfg
[EXTF PROCESSING] ./datafiles/clwb/files.cfg
[EXTF PROCESSING] ./datafiles/knl/files.cfg
[EXTF PROCESSING] ./datafiles/knm/files.cfg
[EXTF PROCESSING] ./datafiles/4fmaps-512/files.cfg
[EXTF PROCESSING] ./datafiles/4vnniw-512/files.cfg
[EXTF PROCESSING] ./datafiles/vpopcntdq-512/files.cfg
[EXTF PROCESSING] ./datafiles/avx512f/shared-files.cfg
[Clearing file list for type dec-spine: [ ./datafiles/avx/avx-spine.txt ]] 
CONSIDERING SOURCE /opt/sniper-7.2/xed/datafiles/knc/xed-operand-values-interface-uisa.c source 1
ADDING SOURCE /opt/sniper-7.2/xed/datafiles/knc/xed-operand-values-interface-uisa.c source 1
[EXTF PROCESSING] ./datafiles/avx512f/files.cfg
[EXTF PROCESSING] ./datafiles/avx512cd/files.cfg
[EXTF PROCESSING] ./datafiles/avx512-skx/files.cfg
[EXTF PROCESSING] ./datafiles/cnl/files.cfg
[EXTF PROCESSING] ./datafiles/avx512ifma/files.cfg
[EXTF PROCESSING] ./datafiles/avx512vbmi/files.cfg
[EXTF PROCESSING] ./datafiles/icl/files.cfg
[EXTF PROCESSING] ./datafiles/wbnoinvd/files.cfg
[EXTF PROCESSING] ./datafiles/pconfig/files.cfg
[EXTF PROCESSING] ./datafiles/bitalg/files.cfg
[EXTF PROCESSING] ./datafiles/vbmi2/files.cfg
[EXTF PROCESSING] ./datafiles/vnni/files.cfg
[EXTF PROCESSING] ./datafiles/gfni-vaes-vpcl/files-sse.cfg
[EXTF PROCESSING] ./datafiles/gfni-vaes-vpcl/files-avx-avx512.cfg
[EXTF PROCESSING] ./datafiles/vpopcntdq-vl/files.cfg
[EXTF PROCESSING] ./datafiles/future/files.cfg
[EMIT BUILD DEFINES HEADER FILE] 
R: 1 P: 0 C: 0 E: 0 / 8 msecs [decprep]
[TOUCH] obj/dummy-prep
R: 0 P: 0 C: 1 E: 0 / 599 msecs 
    BUILT: /opt/sniper-7.2/xed/obj/dummy-prep
R: 2 P: 0 C: 1 E: 0 / 600 msecs [encgen decgen]
R: 2 P: 0 C: 1 E: 0 / 20 secs [encgen decgen]
[WRITING] obj/ENC-OUT.txt
[WRITING] obj/ENC-ERR.txt
[ENC-GEN] Return code: 0
R: 1 P: 0 C: 2 E: 0 / 44 secs [decgen]
    BUILT: /opt/sniper-7.2/xed/obj/ENCGEN-OUTPUT-FILES.txt
[WRITING] obj/DEC-OUT.txt
[WRITING] obj/DEC-ERR.txt
[DEC-GEN] Return code: 0
R: 0 P: 0 C: 3 E: 0 / 51 secs 
    BUILT: /opt/sniper-7.2/xed/obj/DECGEN-OUTPUT-FILES.txt
R: 4 P: 107 C: 0 E: 0 / 12 msecs 
R: 4 P: 106 C: 1 E: 0 / 445 msecs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-action-enum.o
R: 4 P: 105 C: 2 E: 0 / 446 msecs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-exception-enum.o
R: 4 P: 104 C: 3 E: 0 / 636 msecs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-hl.o
R: 4 P: 103 C: 4 E: 0 / 858 msecs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-agen.o
R: 4 P: 102 C: 5 E: 0 / 865 msecs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-cpuid-bit-enum.o
R: 4 P: 101 C: 6 E: 0 / 1 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-cpuid-tables.o
R: 4 P: 100 C: 7 E: 0 / 1 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-1.o
R: 4 P: 99 C: 8 E: 0 / 1 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-operand-data.o
R: 4 P: 98 C: 9 E: 0 / 1 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-machine-mode-enum.o
R: 4 P: 97 C: 10 E: 0 / 1 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-ild-eosz.o
R: 4 P: 96 C: 11 E: 0 / 1 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-isa-set.o
R: 4 P: 95 C: 12 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-convert-table-init.o
R: 4 P: 94 C: 13 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-enc-dec.o
R: 4 P: 93 C: 14 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-3.o
R: 4 P: 92 C: 15 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-reg-role-enum.o
R: 4 P: 91 C: 16 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-inst-table.o
R: 4 P: 90 C: 17 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-util.o
R: 4 P: 89 C: 18 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-chip-modes-override.o
R: 4 P: 88 C: 19 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-rep-map.o
R: 4 P: 87 C: 20 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-operand-sequences.o
R: 4 P: 86 C: 21 E: 0 / 2 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-ild-support.o
R: 4 P: 85 C: 22 E: 0 / 3 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-reg-class.o
R: 4 P: 84 C: 23 E: 0 / 3 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-reg-class-enum.o
R: 4 P: 83 C: 24 E: 0 / 3 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-operand-type-mappings.o
R: 4 P: 82 C: 25 E: 0 / 3 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-patch.o
R: 4 P: 81 C: 26 E: 0 / 3 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-enum.o
R: 4 P: 80 C: 27 E: 0 / 4 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed3-static-decode.o
R: 4 P: 79 C: 28 E: 0 / 4 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-ctype-enum.o
R: 4 P: 78 C: 29 E: 0 / 4 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-classifiers.o
R: 4 P: 77 C: 30 E: 0 / 4 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-attribute-enum.o
R: 4 P: 76 C: 31 E: 0 / 4 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-enc-patterns.o
R: 4 P: 75 C: 32 E: 0 / 4 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-iform-max.o
R: 4 P: 74 C: 33 E: 0 / 5 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encode.o
R: 4 P: 73 C: 34 E: 0 / 5 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-4.o
R: 4 P: 72 C: 35 E: 0 / 5 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-element-xtype-enum.o
R: 4 P: 71 C: 36 E: 0 / 5 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-init.o
R: 4 P: 70 C: 37 E: 0 / 6 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-flag-action-enum.o
R: 4 P: 69 C: 38 E: 0 / 6 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-rep-prefix.o
R: 4 P: 68 C: 39 E: 0 / 6 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-iform-map-init.o
R: 4 P: 67 C: 40 E: 0 / 6 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-attributes-init.o
R: 4 P: 66 C: 41 E: 0 / 6 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-disas.o
R: 4 P: 65 C: 42 E: 0 / 7 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-iformfl-enum.o
R: 4 P: 64 C: 43 E: 0 / 7 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-order-init.o
R: 4 P: 63 C: 44 E: 0 / 7 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-ild-disp-l3.o
R: 4 P: 62 C: 45 E: 0 / 7 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-element-type-enum.o
R: 4 P: 61 C: 46 E: 0 / 7 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-ild-imm-l3.o
R: 4 P: 60 C: 47 E: 0 / 7 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-version.o
R: 4 P: 59 C: 48 E: 0 / 7 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-decoded-init.o
R: 4 P: 58 C: 49 E: 0 / 8 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-ild.o
R: 4 P: 57 C: 50 E: 0 / 9 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-error-enum.o
R: 4 P: 56 C: 51 E: 0 / 9 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-table-sizes.o
R: 4 P: 55 C: 52 E: 0 / 9 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-inst.o
R: 4 P: 54 C: 53 E: 0 / 9 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-flag-enum.o
R: 4 P: 53 C: 54 E: 0 / 10 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-isa-set-enum.o
R: 4 P: 52 C: 55 E: 0 / 10 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-extension-enum.o
R: 4 P: 51 C: 56 E: 0 / 10 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-flags.o
R: 4 P: 50 C: 57 E: 0 / 11 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-immed.o
R: 4 P: 49 C: 58 E: 0 / 11 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-inst-table-0.o
R: 4 P: 48 C: 59 E: 0 / 11 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-decode.o
R: 4 P: 47 C: 60 E: 0 / 12 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed3-operand-lu.o
R: 4 P: 46 C: 61 E: 0 / 12 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed3-dynamic-decode.o
R: 4 P: 45 C: 62 E: 0 / 12 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-values-interface-uisa.o
R: 4 P: 44 C: 63 E: 0 / 13 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-iclass-string.o
R: 4 P: 43 C: 64 E: 0 / 13 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-decoded-inst.o
R: 4 P: 42 C: 65 E: 0 / 13 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-action.o
R: 4 P: 41 C: 66 E: 0 / 13 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-immdis.o
R: 4 P: 40 C: 67 E: 0 / 13 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-values-interface.o
R: 4 P: 39 C: 68 E: 0 / 13 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-category-enum.o
R: 4 P: 38 C: 69 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-iform-enum.o
R: 4 P: 37 C: 70 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-flags-simple.o
R: 4 P: 36 C: 71 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-enc-operand-lu.o
R: 4 P: 35 C: 72 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-chip-features.o
R: 4 P: 34 C: 73 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-iforms-init.o
R: 4 P: 33 C: 74 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-accessors.o
R: 4 P: 32 C: 75 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-chip-enum.o
R: 4 P: 31 C: 76 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-state.o
R: 4 P: 30 C: 77 E: 0 / 14 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-portability.o
R: 4 P: 29 C: 78 E: 0 / 15 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-address-width-enum.o
R: 4 P: 28 C: 79 E: 0 / 15 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-width-enum.o
R: 4 P: 27 C: 80 E: 0 / 15 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-ctype-map.o
R: 4 P: 26 C: 81 E: 0 / 15 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-0.o
R: 4 P: 25 C: 82 E: 0 / 15 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-visibility-enum.o
R: 4 P: 24 C: 83 E: 0 / 15 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encode-isa-functions.o
R: 4 P: 23 C: 84 E: 0 / 15 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-convert-enum.o
R: 4 P: 22 C: 85 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-2.o
R: 4 P: 21 C: 86 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-convert-init.o
R: 4 P: 20 C: 87 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-nonterminal-enum.o
R: 4 P: 19 C: 88 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-ild-easz.o
R: 4 P: 18 C: 89 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed3-phash-lu-vv3.o
R: 4 P: 17 C: 90 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-width.o
R: 4 P: 16 C: 91 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-iclass-enum.o
R: 4 P: 15 C: 92 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-iform-map.o
R: 4 P: 14 C: 93 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed3-phash-lu-vv2.o
R: 4 P: 13 C: 94 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-attributes-list.o
R: 4 P: 12 C: 95 E: 0 / 16 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-cpuid.o
R: 4 P: 11 C: 96 E: 0 / 17 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-chip-modes.o
R: 4 P: 10 C: 97 E: 0 / 17 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-operand-type-enum.o
R: 4 P: 9 C: 98 E: 0 / 17 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-pointer-names.o
R: 4 P: 8 C: 99 E: 0 / 17 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-chip-features-table.o
R: 4 P: 7 C: 100 E: 0 / 17 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-flags-complex.o
R: 4 P: 6 C: 101 E: 0 / 17 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-ild.o
R: 4 P: 6 C: 102 E: 0 / 17 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-encoder-pattern-lu.o
R: 4 P: 5 C: 103 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-inst-table-data.o
R: 4 P: 4 C: 104 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-flags-actions.o
R: 4 P: 3 C: 105 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-syntax-enum.o
R: 4 P: 2 C: 106 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed3-phash-lu-vv1.o
R: 4 P: 1 C: 107 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-reg-enum.o
R: 4 P: 0 C: 108 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init.o
R: 3 P: 0 C: 109 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/libxed-ild.so
R: 2 P: 0 C: 110 E: 0 / 18 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-init-reg-class.o
R: 1 P: 0 C: 111 E: 0 / 27 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed3-phash-lu-vv0.o
R: 0 P: 0 C: 112 E: 0 / 27 secs 
    BUILT: /opt/sniper-7.2/xed/obj/xed-enc-groups.o
R: 1 P: 0 C: 112 E: 0 / 27 secs 
R: 0 P: 0 C: 113 E: 0 / 27 secs 
    BUILT: /opt/sniper-7.2/xed/obj/libxed.so
[STRIPPING] obj/libxed.so
[STRIP CMD] strip -x obj/libxed.so
obj/libxed.so
obj/libxed-ild.so
[XED KIT BUILD COMPLETE] 
[ELAPSED TIME] 80 secs
[RETVAL=0] 
[DOWNLO] Python intel64
[DOWNLO] McPAT
[INSTAL] perf_event.h
[DEP   ] common/config/key.d
[DEP   ] common/config/config.d
[DEP   ] common/config/section.d
[DEP   ] common/config/config_file.d
[DEP   ] common/misc/semaphore.d
[DEP   ] common/misc/pthread_thread.d
[DEP   ] common/misc/tags.d
[DEP   ] common/misc/bit_vector.d
[DEP   ] common/misc/packetize.d
[DEP   ] common/misc/utils.d
[DEP   ] common/misc/handle_args.d
[DEP   ] common/misc/modulo_num.d
[DEP   ] common/misc/pthread_lock.d
[DEP   ] common/misc/timer.d
[DEP   ] common/misc/spin_loop_detector.d
[DEP   ] common/misc/config.d
[DEP   ] common/misc/subsecond_time.d
[DEP   ] common/misc/memguard.d
[DEP   ] common/misc/barrier.d
[DEP   ] common/misc/callstack.d
[DEP   ] common/misc/fxsupport.d
[DEP   ] common/misc/stats.d
[DEP   ] common/misc/log.d
[DEP   ] common/misc/selock.d
[DEP   ] common/misc/subsecond_time_c.d
[DEP   ] common/misc/progress.d
[DEP   ] common/misc/checksum.d
[DEP   ] common/misc/syscall_strings.d
[DEP   ] common/misc/cond.d
[DEP   ] common/misc/basic_hash.d
[DEP   ] common/misc/circular_log.d
[DEP   ] common/misc/tls.d
[DEP   ] common/misc/setlock.d
[DEP   ] common/misc/locked_hash.d
[DEP   ] common/misc/logmem.d
[DEP   ] common/misc/lockfree_hash.d
[DEP   ] common/misc/pthread_tls.d
[DEP   ] common/misc/bottlegraph.d
[DEP   ] common/transport/transport.d
[DEP   ] common/transport/smtransport.d
[DEP   ] common/system/magic_client.d
[DEP   ] common/system/barrier_sync_client.d
[DEP   ] common/system/core_manager.d
[DEP   ] common/system/clock_skew_minimization_object.d
[DEP   ] common/system/routine_tracer_ondemand.d
[DEP   ] common/system/core_thread.d
[DEP   ] common/system/sync_server.d
[DEP   ] common/system/routine_tracer.d
[DEP   ] common/system/pthread_emu.d
[DEP   ] common/system/simulator.d
[DEP   ] common/system/thread_stats_manager.d
[DEP   ] common/system/sim_thread.d
[DEP   ] common/system/sim_thread_manager.d
[DEP   ] common/system/fastforward_performance_manager.d
[DEP   ] common/system/dvfs_manager.d
[DEP   ] common/system/routine_tracer_funcstats.d
[DEP   ] common/system/magic_server.d
[DEP   ] common/system/thread_manager.d
[DEP   ] common/system/syscall_server.d
[DEP   ] common/system/sync_client.d
[DEP   ] common/system/barrier_sync_server.d
[DEP   ] common/system/memory_tracker.d
[DEP   ] common/system/hooks_manager.d
[DEP   ] common/system/routine_tracer_print.d
[DEP   ] common/system/inst_mode.d
[DEP   ] common/system/hooks_manager_init.d
[DEP   ] common/scripting/py_mem.d
[DEP   ] common/scripting/py_control.d
[DEP   ] common/scripting/py_thread.d
[DEP   ] common/scripting/hooks_py.d
[DEP   ] common/scripting/py_stats.d
[DEP   ] common/scripting/py_dvfs.d
[DEP   ] common/scripting/py_hooks.d
[DEP   ] common/scripting/py_config.d
[DEP   ] common/scripting/py_bbv.d
[DEP   ] common/network/network_model_emesh_hop_counter.d
[DEP   ] common/network/network_model_bus.d
[DEP   ] common/network/network_model.d
[DEP   ] common/network/network_model_emesh_hop_by_hop.d
[DEP   ] common/network/network.d
[DEP   ] common/network/network_model_magic.d
[DEP   ] common/network/packet_type.d
[DEP   ] common/trace_frontend/trace_manager.d
[DEP   ] common/trace_frontend/trace_thread.d
[DEP   ] common/scheduler/scheduler_big_small.d
[DEP   ] common/scheduler/scheduler_roaming.d
[DEP   ] common/scheduler/scheduler_static.d
[DEP   ] common/scheduler/scheduler_pinned.d
[DEP   ] common/scheduler/scheduler_sequential.d
[DEP   ] common/scheduler/scheduler.d
[DEP   ] common/scheduler/scheduler_dynamic.d
[DEP   ] common/scheduler/scheduler_pinned_base.d
[DEP   ] common/user/sync_api.d
[DEP   ] common/performance_model/instruction_tracers/instruction_tracer_fpstats.d
[DEP   ] common/performance_model/instruction_tracers/instruction_tracer_print.d
[DEP   ] common/performance_model/instruction_tracers/instruction_tracer.d
[DEP   ] common/performance_model/instruction_tracers/loop_profiler.d
[DEP   ] common/performance_model/instruction_tracers/loop_tracer.d
[DEP   ] common/performance_model/branch_predictors/pentium_m_branch_predictor.d
[DEP   ] common/performance_model/branch_predictors/branch_predictor_return_value.d
[DEP   ] common/performance_model/branch_predictors/one_bit_branch_predictor.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_contention_boom_v1.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_smt_timer.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_timer.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/smt_timer.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_contention_nehalem.d
[DEP   ] common/performance_model/performance_models/core_model/core_model.d
[DEP   ] common/performance_model/performance_models/core_model/dynamic_micro_op_nehalem.d
[DEP   ] common/performance_model/performance_models/core_model/core_model_nehalem.d
[DEP   ] common/performance_model/performance_models/core_model/dynamic_micro_op_boom_v1.d
[DEP   ] common/performance_model/performance_models/core_model/core_model_boom_v1.d
[DEP   ] common/performance_model/performance_models/micro_op/instruction_decoder.d
[DEP   ] common/performance_model/performance_models/micro_op/register_dependencies.d
[DEP   ] common/performance_model/performance_models/micro_op/micro_op.d
[DEP   ] common/performance_model/performance_models/micro_op/instruction_decoder_wlib.d
[DEP   ] common/performance_model/performance_models/micro_op/memory_dependencies.d
[DEP   ] common/performance_model/performance_models/micro_op/dynamic_micro_op.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/windows.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/interval_contention_nehalem.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/interval_contention_boom_v1.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/interval_timer.d
[DEP   ] common/performance_model/performance_models/interval_performance_model.d
[DEP   ] common/performance_model/performance_models/rob_smt_performance_model.d
[DEP   ] common/performance_model/performance_models/oneipc_performance_model.d
[DEP   ] common/performance_model/performance_models/rob_performance_model.d
[DEP   ] common/performance_model/performance_models/micro_op_performance_model.d
[DEP   ] common/performance_model/fastforward_performance_model.d
[DEP   ] common/performance_model/queue_model_history_list.d
[DEP   ] common/performance_model/queue_model_contention.d
[DEP   ] common/performance_model/mmu_perf_model_base.d
[DEP   ] common/performance_model/dynamic_instruction.d
[DEP   ] common/performance_model/contention_model.d
[DEP   ] common/performance_model/cache_perf_model.d
[DEP   ] common/performance_model/dram_perf_model_constant.d
[DEP   ] common/performance_model/branch_predictor.d
[DEP   ] common/performance_model/queue_model_basic.d
[DEP   ] common/performance_model/queue_model_windowed_mg1.d
[DEP   ] common/performance_model/dram_perf_model.d
[DEP   ] common/performance_model/dram_perf_model_readwrite.d
[DEP   ] common/performance_model/hit_where.d
[DEP   ] common/performance_model/dram_directory_perf_model_base.d
[DEP   ] common/performance_model/dram_perf_model_normal.d
[DEP   ] common/performance_model/performance_model.d
[DEP   ] common/performance_model/queue_model.d
[DEP   ] common/performance_model/shmem_perf_model.d
[DEP   ] common/performance_model/instruction.d
[DEP   ] common/fault_injection/fault_injector_random.d
[DEP   ] common/fault_injection/fault_injection.d
[DEP   ] common/sampling/periodic_sampling.d
[DEP   ] common/sampling/sampling_provider.d
[DEP   ] common/sampling/sampling_algorithm.d
[DEP   ] common/sampling/sampling_manager.d
[DEP   ] common/core/memory_subsystem/fast_nehalem/memory_manager.d
[DEP   ] common/core/memory_subsystem/cache/shared_cache_block_info.d
[DEP   ] common/core/memory_subsystem/cache/pr_l2_cache_block_info.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_random.d
[DEP   ] common/core/memory_subsystem/cache/cache_set.d
[DEP   ] common/core/memory_subsystem/cache/cache_block_info.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_plru.d
[DEP   ] common/core/memory_subsystem/cache/cache.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_nmru.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_round_robin.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_lru.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_mru.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_nru.d
[DEP   ] common/core/memory_subsystem/cache/cache_base.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_srrip.d
[DEP   ] common/core/memory_subsystem/directory_schemes/directory.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cache.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_req.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cntlr.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_msg.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_perf.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/tlb.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/simple_prefetcher.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_atd.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/nuca_cache.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/ghb_prefetcher.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/prefetcher.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/memory_manager.d
[DEP   ] common/core/memory_subsystem/dram/dram_cntlr_interface.d
[DEP   ] common/core/memory_subsystem/dram/dram_cache.d
[DEP   ] common/core/memory_subsystem/cheetah/cheetah_model.d
[DEP   ] common/core/memory_subsystem/cheetah/util.d
[DEP   ] common/core/memory_subsystem/cheetah/saclru.d
[DEP   ] common/core/memory_subsystem/cheetah/cheetah_manager.d
[DEP   ] common/core/memory_subsystem/mem_component.d
[DEP   ] common/core/memory_subsystem/memory_manager_base.d
[DEP   ] common/core/memory_subsystem/address_home_lookup.d
[DEP   ] common/core/syscall_model.d
[DEP   ] common/core/thread.d
[DEP   ] common/core/bbv_count.d
[DEP   ] common/core/topology_info.d
[DEP   ] common/core/core.d
[CXX   ] common/core/core.o
[CXX   ] common/core/topology_info.o
[CXX   ] common/core/bbv_count.o
[CXX   ] common/core/thread.o
[CXX   ] common/core/syscall_model.o
[CXX   ] common/core/memory_subsystem/address_home_lookup.o
[CXX   ] common/core/memory_subsystem/memory_manager_base.o
[CXX   ] common/core/memory_subsystem/mem_component.o
[CXX   ] common/core/memory_subsystem/cheetah/cheetah_manager.o
[CXX   ] common/core/memory_subsystem/cheetah/saclru.o
[CXX   ] common/core/memory_subsystem/cheetah/util.o
[CXX   ] common/core/memory_subsystem/cheetah/cheetah_model.o
[CXX   ] common/core/memory_subsystem/dram/dram_cache.o
[CXX   ] common/core/memory_subsystem/dram/dram_cntlr_interface.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/memory_manager.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/ghb_prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/nuca_cache.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_atd.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/simple_prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/tlb.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_perf.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_msg.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cntlr.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_req.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cache.o
[CXX   ] common/core/memory_subsystem/directory_schemes/directory.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_srrip.o
[CXX   ] common/core/memory_subsystem/cache/cache_base.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_nru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_mru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_lru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_round_robin.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_nmru.o
[CXX   ] common/core/memory_subsystem/cache/cache.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_plru.o
[CXX   ] common/core/memory_subsystem/cache/cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/cache_set.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_random.o
[CXX   ] common/core/memory_subsystem/cache/pr_l2_cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/shared_cache_block_info.o
[CXX   ] common/core/memory_subsystem/fast_nehalem/memory_manager.o
[CXX   ] common/sampling/sampling_manager.o
[CXX   ] common/sampling/sampling_algorithm.o
[CXX   ] common/sampling/sampling_provider.o
[CXX   ] common/sampling/periodic_sampling.o
[CXX   ] common/fault_injection/fault_injection.o
[CXX   ] common/fault_injection/fault_injector_random.o
[CXX   ] common/performance_model/instruction.o
[CXX   ] common/performance_model/shmem_perf_model.o
[CXX   ] common/performance_model/queue_model.o
[CXX   ] common/performance_model/performance_model.o
[CXX   ] common/performance_model/dram_perf_model_normal.o
[CXX   ] common/performance_model/dram_directory_perf_model_base.o
[CXX   ] common/performance_model/hit_where.o
[CXX   ] common/performance_model/dram_perf_model_readwrite.o
[CXX   ] common/performance_model/dram_perf_model.o
[CXX   ] common/performance_model/queue_model_windowed_mg1.o
[CXX   ] common/performance_model/queue_model_basic.o
[CXX   ] common/performance_model/branch_predictor.o
[CXX   ] common/performance_model/dram_perf_model_constant.o
[CXX   ] common/performance_model/cache_perf_model.o
[CXX   ] common/performance_model/contention_model.o
[CXX   ] common/performance_model/dynamic_instruction.o
[CXX   ] common/performance_model/mmu_perf_model_base.o
[CXX   ] common/performance_model/queue_model_contention.o
[CXX   ] common/performance_model/queue_model_history_list.o
[CXX   ] common/performance_model/fastforward_performance_model.o
[CXX   ] common/performance_model/performance_models/micro_op_performance_model.o
[CXX   ] common/performance_model/performance_models/rob_performance_model.o
[CXX   ] common/performance_model/performance_models/oneipc_performance_model.o
[CXX   ] common/performance_model/performance_models/rob_smt_performance_model.o
[CXX   ] common/performance_model/performance_models/interval_performance_model.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_timer.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_contention_boom_v1.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_contention_nehalem.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/windows.o
[CXX   ] common/performance_model/performance_models/micro_op/dynamic_micro_op.o
[CXX   ] common/performance_model/performance_models/micro_op/memory_dependencies.o
[CXX   ] common/performance_model/performance_models/micro_op/instruction_decoder_wlib.o
[CXX   ] common/performance_model/performance_models/micro_op/micro_op.o
[CXX   ] common/performance_model/performance_models/micro_op/register_dependencies.o
[CXX   ] common/performance_model/performance_models/micro_op/instruction_decoder.o
[CXX   ] common/performance_model/performance_models/core_model/core_model_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/dynamic_micro_op_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/core_model_nehalem.o
[CXX   ] common/performance_model/performance_models/core_model/dynamic_micro_op_nehalem.o
[CXX   ] common/performance_model/performance_models/core_model/core_model.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_contention_nehalem.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/smt_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_smt_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_contention_boom_v1.o
[CXX   ] common/performance_model/branch_predictors/one_bit_branch_predictor.o
[CXX   ] common/performance_model/branch_predictors/branch_predictor_return_value.o
[CXX   ] common/performance_model/branch_predictors/pentium_m_branch_predictor.o
[CXX   ] common/performance_model/instruction_tracers/loop_tracer.o
[CXX   ] common/performance_model/instruction_tracers/loop_profiler.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer_print.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer_fpstats.o
[CXX   ] common/user/sync_api.o
[CXX   ] common/scheduler/scheduler_pinned_base.o
[CXX   ] common/scheduler/scheduler_dynamic.o
[CXX   ] common/scheduler/scheduler.o
[CXX   ] common/scheduler/scheduler_sequential.o
[CXX   ] common/scheduler/scheduler_pinned.o
[CXX   ] common/scheduler/scheduler_static.o
[CXX   ] common/scheduler/scheduler_roaming.o
[CXX   ] common/scheduler/scheduler_big_small.o
[CXX   ] common/trace_frontend/trace_thread.o
[CXX   ] common/trace_frontend/trace_manager.o
[CXX   ] common/network/packet_type.o
[CXX   ] common/network/network_model_magic.o
[CXX   ] common/network/network.o
[CXX   ] common/network/network_model_emesh_hop_by_hop.o
[CXX   ] common/network/network_model.o
[CXX   ] common/network/network_model_bus.o
[CXX   ] common/network/network_model_emesh_hop_counter.o
[CXX   ] common/scripting/py_bbv.o
[CXX   ] common/scripting/py_config.o
[CXX   ] common/scripting/py_hooks.o
[CXX   ] common/scripting/py_dvfs.o
[CXX   ] common/scripting/py_stats.o
[CXX   ] common/scripting/hooks_py.o
[CXX   ] common/scripting/py_thread.o
[CXX   ] common/scripting/py_control.o
[CXX   ] common/scripting/py_mem.o
[CXX   ] common/system/hooks_manager_init.o
[CXX   ] common/system/inst_mode.o
[CXX   ] common/system/routine_tracer_print.o
[CXX   ] common/system/hooks_manager.o
[CXX   ] common/system/memory_tracker.o
[CXX   ] common/system/barrier_sync_server.o
[CXX   ] common/system/sync_client.o
[CXX   ] common/system/syscall_server.o
[CXX   ] common/system/thread_manager.o
[CXX   ] common/system/magic_server.o
[CXX   ] common/system/routine_tracer_funcstats.o
[CXX   ] common/system/dvfs_manager.o
[CXX   ] common/system/fastforward_performance_manager.o
[CXX   ] common/system/sim_thread_manager.o
[CXX   ] common/system/sim_thread.o
[CXX   ] common/system/thread_stats_manager.o
[CXX   ] common/system/simulator.o
[CXX   ] common/system/pthread_emu.o
[CXX   ] common/system/routine_tracer.o
[CXX   ] common/system/sync_server.o
[CXX   ] common/system/core_thread.o
[CXX   ] common/system/routine_tracer_ondemand.o
[CXX   ] common/system/clock_skew_minimization_object.o
[CXX   ] common/system/core_manager.o
[CXX   ] common/system/barrier_sync_client.o
[CXX   ] common/system/magic_client.o
[CXX   ] common/transport/smtransport.o
[CXX   ] common/transport/transport.o
[CXX   ] common/misc/fxsupport.o
[CXX   ] common/misc/bottlegraph.o
[CXX   ] common/misc/pthread_tls.o
[CXX   ] common/misc/config.o
[CXX   ] common/misc/basic_hash.o
[CXX   ] common/misc/cond.o
[CXX   ] common/misc/checksum.o
[CXX   ] common/misc/progress.o
[CXX   ] common/misc/subsecond_time_c.o
[CXX   ] common/misc/packetize.o
[CXX   ] common/misc/locked_hash.o
[CXX   ] common/misc/stats.o
[CXX   ] common/misc/barrier.o
[CXX   ] common/misc/utils.o
[CXX   ] common/misc/selock.o
[CXX   ] common/misc/handle_args.o
[CXX   ] common/misc/tags.o
[CXX   ] common/misc/semaphore.o
[CXX   ] common/misc/circular_log.o
[CXX   ] common/misc/memguard.o
[CXX   ] common/misc/lockfree_hash.o
[CXX   ] common/misc/log.o
[CXX   ] common/misc/pthread_thread.o
[CXX   ] common/misc/tls.o
[CXX   ] common/misc/syscall_strings.o
[CXX   ] common/misc/setlock.o
[CXX   ] common/misc/callstack.o
[CXX   ] common/misc/subsecond_time.o
[CXX   ] common/misc/spin_loop_detector.o
[CXX   ] common/misc/timer.o
[CXX   ] common/misc/pthread_lock.o
[CXX   ] common/misc/modulo_num.o
[CXX   ] common/misc/bit_vector.o
[CXX   ] common/misc/logmem.o
[CXX   ] common/config/config_file.o
[CXX   ] common/config/section.o
[CXX   ] common/config/config.o
[CXX   ] common/config/key.o
[AR    ] lib/libcarbon_sim.a
[DEP   ] decoder_lib/x86_decoder.d
[DEP   ] decoder_lib/decoder.d
[DEP   ] decoder_lib/riscv_decoder.d
[CXX   ] decoder_lib/decoder.o
[CXX   ] decoder_lib/x86_decoder.o
[AR    ] decoder_lib/libdecoder.a
[DEP   ] sift/sift_writer.d
[DEP   ] sift/sift_utils.d
[DEP   ] sift/zfstream.d
[DEP   ] sift/sift_reader.d
[CXX   ] sift/sift_reader.o
[CXX   ] sift/zfstream.o
[CXX   ] sift/sift_utils.o
[CXX   ] sift/sift_writer.o
[AR    ] sift/libsift.a
[CXX   ] sift/siftdump.o
[CXX   ] sift/siftdump
[CXX   ] sift/recorder/sift/sift_reader.o
[CXX   ] sift/recorder/sift/zfstream.o
[CXX   ] sift/recorder/sift/sift_utils.o
[CXX   ] sift/recorder/sift/sift_writer.o
[LD    ] sift/recorder/sift/libsift.a
[CXX   ] sift/recorder/obj-intel64/emulation.o
[CXX   ] sift/recorder/obj-intel64/recorder_base.o
[CXX   ] sift/recorder/obj-intel64/sift_recorder.o
[CXX   ] sift/recorder/obj-intel64/globals.o
[CXX   ] sift/recorder/obj-intel64/threads.o
[CXX   ] sift/recorder/obj-intel64/papi.o
[CXX   ] sift/recorder/obj-intel64/bbv_count.o
[CXX   ] sift/recorder/obj-intel64/trace_rtn.o
[CXX   ] sift/recorder/obj-intel64/pinboost_debug.o
[CXX   ] sift/recorder/obj-intel64/recorder_control.o
[CXX   ] sift/recorder/obj-intel64/syscall_modeling.o
alarm_manager.cpp: In member function 'CONTROLLER::IALARM* CONTROLLER::ALARM_MANAGER::GenUniform()':
alarm_manager.cpp:107:49: error: 'new' of type 'CONTROLLER::ALARM_ICOUNT' with extended alignment 64 [-Werror=aligned-new=]
     return new ALARM_ICOUNT("1",_tid,1,ctxt,this);
                                                 ^
alarm_manager.cpp:107:49: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:107:49: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp: In member function 'CONTROLLER::IALARM* CONTROLLER::ALARM_MANAGER::GenAddress()':
alarm_manager.cpp:117:68: error: 'new' of type 'CONTROLLER::ALARM_ADDRESS' with extended alignment 64 [-Werror=aligned-new=]
         return new ALARM_ADDRESS(_alarm_value,_tid,_count,ctxt,this);
                                                                    ^
alarm_manager.cpp:117:68: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:117:68: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:123:67: error: 'new' of type 'CONTROLLER::ALARM_SYMBOL' with extended alignment 64 [-Werror=aligned-new=]
         return new ALARM_SYMBOL(_alarm_value,_tid,_count,ctxt,this);
                                                                   ^
alarm_manager.cpp:123:67: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:123:67: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:129:73: error: 'new' of type 'CONTROLLER::ALARM_IMAGE' with extended alignment 64 [-Werror=aligned-new=]
         return new ALARM_IMAGE(tokens[0],tokens[1],_tid,_count,ctxt,this);
                                                                         ^
alarm_manager.cpp:129:73: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:129:73: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp: In member function 'CONTROLLER::IALARM* CONTROLLER::ALARM_MANAGER::GenerateAlarm()':
alarm_manager.cpp:140:64: error: 'new' of type 'CONTROLLER::ALARM_ICOUNT' with extended alignment 64 [-Werror=aligned-new=]
                                                       ctxt,this);
                                                                ^
alarm_manager.cpp:140:64: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:140:64: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:143:56: error: 'new' of type 'CONTROLLER::ALARM_SSC' with extended alignment 64 [-Werror=aligned-new=]
                                               ctxt,this);
                                                        ^
alarm_manager.cpp:143:56: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:143:56: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:145:70: error: 'new' of type 'CONTROLLER::ALARM_ISA_EXTENSION' with extended alignment 64 [-Werror=aligned-new=]
                                                 _tid,_count,ctxt,this);
                                                                      ^
alarm_manager.cpp:145:70: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:145:70: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:148:74: error: 'new' of type 'CONTROLLER::ALARM_ISA_CATEGORY' with extended alignment 64 [-Werror=aligned-new=]
                                                                 ctxt,this);
                                                                          ^
alarm_manager.cpp:148:74: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:148:74: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:150:55: error: 'new' of type 'CONTROLLER::ALARM_ITEXT' with extended alignment 64 [-Werror=aligned-new=]
                                                   this);
                                                       ^
alarm_manager.cpp:150:55: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:150:55: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:152:53: error: 'new' of type 'CONTROLLER::ALARM_INT3' with extended alignment 64 [-Werror=aligned-new=]
                                                 this);
                                                     ^
alarm_manager.cpp:152:53: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:152:53: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:153:77: error: 'new' of type 'CONTROLLER::ALARM_INTERACTIVE' with extended alignment 64 [-Werror=aligned-new=]
     case ALARM_TYPE_INTERACTIVE: return new ALARM_INTERACTIVE(_tid,ctxt,this);
                                                                             ^
alarm_manager.cpp:153:77: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:153:77: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:155:77: error: 'new' of type 'CONTROLLER::ALARM_ENTER_FUNC' with extended alignment 64 [-Werror=aligned-new=]
                                                             _count,ctxt,this);
                                                                             ^
alarm_manager.cpp:155:77: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:155:77: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:157:75: error: 'new' of type 'CONTROLLER::ALARM_EXIT_FUNC' with extended alignment 64 [-Werror=aligned-new=]
                                                           _count,ctxt,this);
                                                                           ^
alarm_manager.cpp:157:75: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:157:75: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:160:60: error: 'new' of type 'CONTROLLER::ALARM_CPUID' with extended alignment 64 [-Werror=aligned-new=]
                                                   ctxt,this);
                                                            ^
alarm_manager.cpp:160:60: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:160:60: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:162:60: error: 'new' of type 'CONTROLLER::ALARM_MAGIC' with extended alignment 64 [-Werror=aligned-new=]
                                                   ctxt,this);
                                                            ^
alarm_manager.cpp:162:60: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:162:60: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:164:73: error: 'new' of type 'CONTROLLER::ALARM_PCONTROL' with extended alignment 64 [-Werror=aligned-new=]
                                                         _count,ctxt,this);
                                                                         ^
alarm_manager.cpp:164:73: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:164:73: note: use '-faligned-new' to enable C++17 over-aligned new support
alarm_manager.cpp:166:72: error: 'new' of type 'CONTROLLER::ALARM_TIMEOUT' with extended alignment 64 [-Werror=aligned-new=]
                                                        _count,ctxt,this);
                                                                        ^
alarm_manager.cpp:166:72: note: uses 'void* operator new(size_t)', which does not have an alignment parameter
alarm_manager.cpp:166:72: note: use '-faligned-new' to enable C++17 over-aligned new support
cc1plus: all warnings being treated as errors
/opt/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux/source/tools/Config/makefile.default.rules:196: recipe for target 'obj-intel64/alarm_manager.o' failed
make[3]: *** [obj-intel64/alarm_manager.o] Error 1
/opt/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux/source/tools/Config/makefile.default.rules:152: recipe for target '/opt/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux/source/tools/InstLib/obj-intel64/controller.a' failed
make[2]: *** [/opt/pinplay-drdebug-3.5-pin-3.5-97503-gac534ca30-gcc-linux/source/tools/InstLib/obj-intel64/controller.a] Error 2
Makefile:50: recipe for target 'recorder' failed
make[1]: *** [recorder] Error 2
Makefile:51: recipe for target '/opt/sniper-7.2/sift/libsift.a' failed
make: *** [/opt/sniper-7.2/sift/libsift.a] Error 2
root@b142d56852cb:/opt/sniper-7.2# 
```