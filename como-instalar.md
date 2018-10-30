## Instalação

#### forma manual - no Fedora 
```
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install docker-ce
```

Para instalar uma versão específica, busque primeiro pela versão
```
dnf list docker-ce  --showduplicates | sort -r
```

e na sequência execute
```
sudo dnf -y install docker-ce-<VERSION STRING>
```

#### forma automática - em qualquer distro
```
dnf list docker-ce  --showduplicates | sort -r
```

## Inicialização

#### Fedora
```
sudo systemctl start docker
```

#### Linux
```
/etc/init.d/docker start
```