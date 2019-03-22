#### run-sniper-spec-tests.sh
```bash
#!/bin/bash

DATE=`date '+%Y-%m-%d-%Hh%Mm%Ss'`

cd /opt/spec_cpu2006/
. ./shrc 
cd /nvmsim/ 
mkdir -p ./logs/sniper/spec/$DATE 
mkdir -p ./logs/sniper/spec/$DATE/logs

echo "running..."
run-sniper -d ./logs/sniper/spec/$DATE/logs -- /opt/spec_cpu2006/bin/runspec --config=linux64-amd64-gcc63.cfg --test
echo "running... done"
```

#### saída
```bash
root@54d7fcb39ee2:/nvmsim# . run-sniper-spec-tests.sh
running   ...
[SNIPER] Start
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
runspec v4662 - Copyright 1999-2006 Standard Performance Evaluation Corporation
Using 'linux-suse101-AMD64' tools
Reading MANIFEST... 17910 files
Loading runspec modules...............
Running the Perl test suite...
EXECV ignored while in ROI
test/base/cond..........ok
test/base/if............ok
test/base/lex...........ok
test/base/num...........ok
test/base/pat...........ok
test/base/rs............ok
test/base/term..........ok
test/comp/bproto........ok
test/comp/cmdopt........ok
test/comp/colon.........ok
test/comp/decl..........ok
test/comp/hints.........ok
test/comp/multiline.....ok
test/comp/our...........ok
test/comp/package.......ok
test/comp/parser........ok
test/comp/proto.........ok
test/comp/redef.........ok
test/comp/require.......ok
test/comp/script........ok
test/comp/term..........ok
test/comp/use...........ok
test/cmd/elsif..........ok
test/cmd/for............ok
test/cmd/mod............ok
test/cmd/subval.........ok
test/cmd/switch.........ok
test/cmd/while..........ok
test/run/exit...........ok
test/run/fresh_perl.....ok
test/run/noswitch.......ok
test/run/runenv.........ok
test/run/switchC........ok
test/run/switchF........ok
test/run/switchI........ok
test/run/switcha........ok
test/run/switchd........ok
test/run/switches.......ok
test/run/switchn........ok
test/run/switchp........ok
test/run/switchx........ok
test/io/argv............ok
test/io/binmode.........ok
test/io/crlf............ok
test/io/dup.............ok
test/io/fflush..........ok
test/io/fs..............ok
test/io/inplace.........ok
test/io/iprefix.........ok
test/io/layers..........ok
test/io/nargv...........ok
test/io/open............ok
test/io/openpid.........ok
test/io/pipe............ok
test/io/print...........ok
test/io/read............ok
test/io/tell............ok
test/io/utf8............ok
test/op/64bitint........ok
test/op/alarm...........ok
test/op/anonsub.........ok
test/op/append..........ok
test/op/args............ok
test/op/arith...........ok
test/op/array...........ok
test/op/assignwarn......ok
test/op/attrs...........ok
test/op/auto............ok
test/op/avhv............ok
test/op/bless...........ok
test/op/bop.............ok
test/op/caller..........ok
test/op/chars...........ok
test/op/chdir...........ok
test/op/chop............ok
test/op/closure.........ok
test/op/cmp.............ok
test/op/concat..........ok
test/op/cond............ok
test/op/context.........ok
test/op/cproto..........ok
test/op/crypt...........ok
test/op/defins..........ok
test/op/delete..........ok
test/op/die.............ok
test/op/die_exit........ok
test/op/do..............ok
test/op/each............ok
test/op/eval............ok
test/op/exec............ok
test/op/exists_sub......ok
test/op/exp.............ok
test/op/fh..............ok
test/op/filetest........ok
test/op/flip............ok
test/op/fork............ok
test/op/getpid..........skipping test on this platform
test/op/glob............ok
test/op/gmagic..........ok
test/op/goto............ok
test/op/goto_xs.........ok
test/op/grent...........ok
test/op/grep............ok
test/op/gv..............ok
test/op/hashassign......ok
test/op/hashwarn........ok
test/op/inc.............ok
test/op/inccode.........ok
test/op/index...........ok
test/op/int.............ok
test/op/join............ok
test/op/lc..............ok
test/op/lc_user.........ok
test/op/length..........ok
test/op/lex_assign......ok
test/op/lfs.............ok
test/op/list............ok
test/op/local...........ok
test/op/localref........ok
test/op/loopctl.........ok
test/op/lop.............ok
test/op/magic...........ok
test/op/method..........ok
test/op/mkdir...........ok
test/op/my..............ok
test/op/my_stash........ok
test/op/nothr5005.......ok
test/op/numconvert......ok
test/op/oct.............ok
test/op/or..............ok
test/op/ord.............ok
test/op/override........ok
test/op/pack............ok
test/op/pat.............ok
test/op/pos.............ok
test/op/pow.............ok
test/op/push............ok
test/op/pwent...........ok
test/op/qq..............ok
test/op/quotemeta.......ok
test/op/rand............ok
test/op/range...........ok
test/op/read............ok
test/op/readdir.........ok
test/op/readline........ok
test/op/recurse.........ok
test/op/ref.............ok
test/op/regexp..........ok
test/op/regexp_noamp....ok
test/op/regmesg.........ok
test/op/repeat..........ok
test/op/reverse.........ok
test/op/runlevel........ok
test/op/sleep...........ok
test/op/sort............ok
test/op/splice..........ok
test/op/split...........ok
test/op/sprintf.........ok
test/op/srand...........ok
test/op/stash...........ok
test/op/stat............ok
test/op/study...........ok
test/op/sub_lval........ok
test/op/subst...........ok
test/op/subst_amp.......ok
test/op/subst_wamp......ok
test/op/substr..........ok
test/op/sysio...........ok
test/op/tie.............ok
test/op/tiearray........ok
test/op/tiehandle.......ok
test/op/time............ok
test/op/tr..............ok
test/op/undef...........ok
test/op/universal.......ok
test/op/unshift.........ok
test/op/utf8decode......ok
test/op/utfhash.........ok
test/op/vec.............ok
test/op/ver.............ok
test/op/wantarray.......ok
test/op/write...........ok
test/uni/fold...........ok
test/uni/lower..........ok
test/uni/sprintf........ok
test/uni/title..........ok
test/uni/tr_utf8........ok
test/uni/upper..........ok
test/uni/write..........ok
test/lib/1_compile......ok
test/lib/commonsense....ok
All tests successful.
u=165.55  s=17.96  cu=6.49  cs=1.72  scripts=190  tests=28301
[SIFT:0] Error: Resource temporarily unavailable
[TRACE:0] -- DONE --
[SNIPER] Disabling performance models
[SNIPER] Leaving ROI after 1998.48 seconds
[SNIPER] Simulated 961.9M instructions, 928.8M cycles, 1.04 IPC
[SNIPER] Simulation speed 481.3 KIPS (481.3 KIPS / target core - 2077.7ns/instr)
[SNIPER] Setting instrumentation mode to FAST_FORWARD
[SNIPER] End
[SNIPER] Elapsed time: 1998.00 seconds
running   ... done
root@54d7fcb39ee2:/nvmsim# 
```

#### logs do Sniper: [logs.zip](uploads/785f248e5a6be4ce150c0ecce8e3dd4b/logs.zip)