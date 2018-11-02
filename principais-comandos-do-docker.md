* **listar containers em execução**
```
docker ps
```
exemplo (sem containers em execução)
```
docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

* **listar containers**
```
docker container ls
```
exemplo
```
docker images
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
6a74196a27be        01a697fecd4e        "/bin/bash"         14 minutes ago      Up 14 minutes                           vibrant_haibt

```

* **listar imagens**
```
docker images
```
exemplo
```
docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
hello-world         latest              4ab4c602aa5e        7 weeks ago         1.84kB
```

* **executar uma imagem usando nome e versão (caso não exista localmente então será baixada)**
```
docker run -ti image_name:version command
```
exemplo
```
docker run -ti debian:9.5 /bin/bash
```

* **executar uma imagem usando image_id**
``` 
docker run -ti image_id /bin/bash
```

* **executar uma imagem com pasta compartilhada com host**
```
docker run -v /host_path:container_path -ti image_id /bin/bass
```

* **sair de um container**
```
Tecle **control + p + q**
```

* **voltar para um container**
```
docker attach container_id
```

* **encerrar um container**
```
docker stop container_id
```

* **inicializar um container**
```
docker start container_id
```

* **remover um container** 
```
docker rm container_id
```

* **remover uma imagem**
```
docker rmi image_id
```

* **listar diferença entre container atual e anterior**
```
docker diff container_id
```
exemplo
```
docker diff 7f45125800e8
C /bin
A /bin/kill
A /bin/ps
A /bin/fuser
C /etc
A /etc/sysctl.conf
C /etc/ld.so.cache
C /etc/init.d
A /etc/init.d/procps
C /etc/rcS.d
A /etc/rcS.d/S01procps
A /etc/sysctl.d
A /etc/sysctl.d/README.sysctl
```

* **salvar estado do container**
```
docker commit container_id image_name:version
```
exemplo
```
docker commit 4eaf629a8cf9 debian/nvmsim:0.1
```

* **rodar uma imagem específica**
```
docker run -i -t image_name:version /bin/bash
```
exemplo 
```
docker run -i -t debian/nvmsim:0.1 /bin/bash
```

* **rodar um comando no container**
```
docker exec container_id coomand
```
exemplo
```
docker exec 20383ea07490 ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 03:19 pts/0    00:00:00 /bin/bash
root         8     0  0 03:20 ?        00:00:00 ps -ef
```

* **listar detalhes do container**
```
docker inspect container_id
```
exemplo
```
docker inspect 20383ea07490
[
    {
        "Id": "20383ea07490450506de5fae2d4e624f119373fae1809819b6ca88bc8b6e8a06",
        "Created": "2018-10-30T03:19:00.167063252Z",
        "Path": "/bin/bash",
        "Args": [],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
```

* **listar consumo do container**
```
docker status container_id
```
exemplo
```
docker stats 20383ea07490
CONTAINER ID        NAME                CPU %               MEM USAGE / LIMIT    MEM %               NET I/O             BLOCK I/O           PIDS
20383ea07490        boring_khorana      0.00%               2.77MiB / 7.699GiB   0.04%               10.2kB / 672B       11.2MB / 0B
```

