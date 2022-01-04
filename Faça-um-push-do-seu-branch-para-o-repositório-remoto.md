Verifique os arquivos alterados:

```
$ git status
```

Faça o commit dos arquivos alterados:

```
$ git add -A
```

ou 

```
$ git add .
```

ou adicione arquivo por arquivo

```
$ git add <caminho_do_arquivo>
```

Após adicionar todos os arquivos faça o commit:

```
$ git commit -m "seja breve e sucinto seguinto o padrao do projeto"
```

e publique a branch com suas alterações

```
$ git push -u origin <nome_da_branch>
```

Ao concluir volte para a branch de develop
```
$ git checkout develop
```
