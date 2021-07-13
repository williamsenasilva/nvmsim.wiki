# Instalação - Fedora 
* #### instalar a última versão
```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install docker-ce
```

* #### instalar uma versão específica
```bash
sudo dnf -y install docker-ce-<VERSION STRING>
```

* #### buscar uma versão
```bash
dnf list docker-ce  --showduplicates | sort -r
```

# Instalação - Ubuntu
* #### Instalar pacotes para permitir apt via https
```bash
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
```

* #### Adicionar chave GPG
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
* #### Adicionar repositório
```bash
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

* #### Atualizar repositórios e instalar o Docker
```bash
sudo apt-get update && sudo apt-get install docker-ce docker-ce-cli containerd.io
```

# Outras distribuições
* #### Para instalar a última versão
```bash
curl -sSL https://get.docker.com | sh
```

# Configuração

* #### remover necessidade do sudo
```bash
sudo usermod -aG docker $USER
```
Reinicie sua sessão para validar as alterações

* #### inicializar o Docker no boot
```bash
sudo systemctl enable docker
```

* #### Inicialização

```bash
sudo systemctl start docker
```

# Testes

* #### via hello world
```bash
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

* #### via processos
```bash
ps -ef | grep docker
```
uma saída similar a abaixo indica o funcionamento
```bash
root      6766     1  1 20:56 ?        00:00:00 /usr/bin/dockerd
root      6777  6766  0 20:56 ?        00:00:00 docker-containerd --config /var/run/docker/containerd/containerd.toml
will      6997  3850  0 20:57 pts/0    00:00:00 grep --color=auto docker
```