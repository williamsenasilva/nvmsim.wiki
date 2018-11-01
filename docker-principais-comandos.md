* **listar containers em execução**
```
docker ps
```
exemplo de saída (sem containers em execução)
```
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

* **listar imagens**
```
docker images
```
exemplo de saída 
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
hello-world         latest              4ab4c602aa5e        7 weeks ago         1.84kB
```

Install Debian 9.5
sudo docker run -i -t debian:9.5 /bin/bash

After that install ps command, because ps is not installed in the base wheezy image. Try this from within the container:
apt-get update && apt-get install procps

Exit container but stay with container active
control + p + q

List container active
example
sudo docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
7f45125800e8        be2868bebaba        "/bin/bash"         5 minutes ago       Up 5 minutes                            xenodochial_thompson

To back to container → docker container_id
example
sudo docker attach 7f45125800e8

To stop a container → docker stop container_id
example
sudo docker stop 4eaf629a8cf9
4eaf629a8cf9

To start a container → docker start container_id
example
sudo docker start 20383ea07490
20383ea07490

to remove a container → docker rm container_id

to remove a image → docker rmi image_id


Get the difference between actual version of container and the last version
command: docker diff container_id

example
sudo docker diff 7f45125800e8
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

List active process
root@4e4c76f269d5:/# ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 00:08 pts/0    00:00:00 /bin/bash
root       462     1  0 00:16 pts/0    00:00:00 ps -ef

Commit your changes - docker commit container_id image_name:version 
example
sudo docker commit 4eaf629a8cf9 debian/nvmsim:0.1

run a specific image → docker run -i -t image_name:version /bin/bash
example 
sudo docker run -i -t debian/nvmsim:0.1 /bin/bash

run a command on container → docker exec container_id command
example 
sudo docker exec 20383ea07490 ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 03:19 pts/0    00:00:00 /bin/bash
root         8     0  0 03:20 ?        00:00:00 ps -ef

get all details about container → docker inspect container_id
example
sudo docker inspect 20383ea07490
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

get container consum → docker status container_id
example
sudo docker stats 20383ea07490
CONTAINER ID        NAME                CPU %               MEM USAGE / LIMIT    MEM %               NET I/O             BLOCK I/O           PIDS
20383ea07490        boring_khorana      0.00%               2.77MiB / 7.699GiB   0.04%               10.2kB / 672B       11.2MB / 0B
