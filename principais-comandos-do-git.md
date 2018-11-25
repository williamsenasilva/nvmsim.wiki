**Baixar o código atualizado**
```
git pull 
```

**Listar os logs de commits**
```
git log
```

**Listar os arquivos que foram modificados localmente**
```
git status
```


**Cancelar alterações locais - declarando nome dos arquivos**
```
git checkout "nome_do_arquivo_1" "nome_do_arquivo_2" 
```

**Cancelar todos os arquivos modificados localmente**
```
git checkout .
```


**Salvar suas modificações para enviar pro servidor - declarando nome dos arquivos**
```
git add "nome_do_arquivo_1" "nome_do_arquivo_2" 
```

**Salvar suas modificações para enviar pro servidor - todos os arquivos**
``` 
git add .
```

**Descrever suas alterações**
```
git commit -m "descrição das suas alterações"
```

**Enviar suas alterações pro servidor**
```
git push "nome_do_servidor" "nome_do_branch"
```

**Ignorar suas modificações locais deixando como na última atualização**
```
git stash save --keep-index
```

**Retornar a um commit específico**
```
git reset --hard <commit-hash> 
```

**Forçar o server a receber o versionamento local**
```
git push -f origin master
```

**Ver graficamente o que foi alterado**
```
gitk
```
