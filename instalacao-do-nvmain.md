## Instalação de dependências
```bash
apt-get update && apt-get install -y mercurial scons
```

## Clone do repositório
```bash 
cd /opt && hg clone https://bitbucket.org/mrp5060/nvmain
```

## Remoção da dependência do Gem5
```bash
sed -i -e 's/from gem5_scons import Transform/#from gem5_scons import Transform/g' /opt/nvmain/SConscript
```

## Geração do binário NVMain
```bash
cd /opt/nvmain && scons --build-type=fast
cd /opt/nvmain && scons --build-type=debug
cd /opt/nvmain && scons --build-type=prof
```