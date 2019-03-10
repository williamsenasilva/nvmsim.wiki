**nota 1:** Todos os programas foram encerrados forçadamente após pelo menos 5 minutos rodando sem resposta.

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
[SNIPER] End
[SNIPER] Elapsed time: 1706.94 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 1387.42 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 374.87 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 483.42 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 579.49 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 611.52 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 924.90 seconds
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
[SNIPER] End
[SNIPER] Elapsed time: 128.43 seconds
running  05  ... done
```

#### Sniper logs: [server-debian-9.4-sniper-7.2-pinplay-3.5.zip](uploads/737e354678e7c2c22697c72df0e17e58/server-debian-9.4-sniper-7.2-pinplay-3.5.zip)