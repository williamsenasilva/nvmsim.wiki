**Rodar o sniper**
```bash
run-sniper -- nome_do_binário
```
Exemplo
```bash
run-sniper -- /bin/ls
```

**set de comandos**
```
run-sniper [-n <ncores (1)>] [-d <outputdir (.)>] [-c <sniper-config>]
[-c [objname:]<name[.cfg]>,<name2[.cfg]>,...] [-g <sniper-options>]
[-s <script>] [--roi] [--roi-script] [--viz] [--perf] [--gdb] [--gdb-wait]
[--gdb-quit] [--appdebug] [--appdebug-manual] [--appdebug-enable]
[--power] [--cache-only] [--fast-forward] [--no-cache-warming] [--save-patch]
[--pin-stats] [--mpi [--mpi-ranks=<ranks>] ] {--traces=<trace0>,<trace1>,...
[--response-traces=<resptrace0>,<resptrace1>,...] | -- <cmdline>}
```