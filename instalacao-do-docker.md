# Instalar
Processo de instalação em distribuições Linux

* ## Fedora 
* **instalar a última versão**
```
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install docker-ce
```

* **instalar uma versão específica**
```
sudo dnf -y install docker-ce-<VERSION STRING>
```

* **buscar uma versão**
```
dnf list docker-ce  --showduplicates | sort -r
```

* ## Outras distribuições
* **Para instalar a última versão**
```
curl -sSL https://get.docker.com | sh
```

# Pós instalação

* **remover necessidade do sudo**
```
sudo usermod -aG docker $USER
```
Reinicie sua sessão para validar as alterações

# Inicializar
Inicializar a aplicação para testes

* **via systemctl**
```
sudo systemctl start docker
```

* **via init.d**
```
/etc/init.d/docker start
```

# Testar
Como testar se a aplicação está rodando
* **via hello world**
```
sudo docker run hello-world
```
Uma saída similar a abaixo indica o funcionamento
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
d1725b59e92d: Pull complete 
Digest: sha256:0add3ace90ecb4adbf7777e9aacf18357296e799f81cabc9fde470971e499788
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

* **via processos**
```
ps -ef | grep docker
```
uma saída similar a abaixo indica o funcionamento
```

root      6766     1  1 20:56 ?        00:00:00 /usr/bin/dockerd
root      6777  6766  0 20:56 ?        00:00:00 docker-containerd --config /var/run/docker/containerd/containerd.toml
will      6997  3850  0 20:57 pts/0    00:00:00 grep --color=auto docker
```