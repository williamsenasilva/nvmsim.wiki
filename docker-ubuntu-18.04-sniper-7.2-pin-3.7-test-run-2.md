**nota 1:** Após mais de 6h de espera nenhum programa finalizou, e ao tentar finalizar todos forçadamente a aplicação travou.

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
[william@odysseuss ~]$ docker run -it --rm --privileged -v $NVMSIMPATH/shared:/nvmsim/ nvmsim/ubuntu-18.04-sniper-7.2-pin-3.7:1.0.0 
root@f1408adf16cd:/nvmsim# . run-sniper-memory-tests.sh ubuntu-18.04-sniper-7.2-pin-3.7
running  01-a  ...
[SNIPER] Start
[RECORD-TRACE] Using the Pin frontend (sift/recorder)
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Sniper using SIFT/trace-driven frontend
[SNIPER] Running full application in DETAILED mode
[SNIPER] --------------------------------------------------------------------------------
[SNIPER] Enabling performance models
[SNIPER] Setting instrumentation mode to DETAILED
^C[SNIPER] End
[SNIPER] Elapsed time: 35220.99 seconds
^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C^C
```

#### Sniper logs: [ubuntu-18.04-sniper-7.2-pin-3.7.zip](uploads/3e73f6f91005facbdc02fddcbaaaae01/ubuntu-18.04-sniper-7.2-pin-3.7.zip) 