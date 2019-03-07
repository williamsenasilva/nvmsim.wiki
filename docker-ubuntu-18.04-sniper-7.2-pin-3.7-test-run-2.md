**nota 1: ** Após mais de 6h de espera nenhum programa finalizou, e ao tentar finalizar todos forçadamente a aplicação travou.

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