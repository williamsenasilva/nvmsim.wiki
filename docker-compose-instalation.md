#### Download versão atual
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

#### Tornar binário executável
```bash
sudo chmod +x /usr/local/bin/docker-compose
```

#### Testar
```bash
docker-compose --version
```

#### Criar link (caso comando falhe) 
```bash
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```