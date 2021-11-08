Sincronize o seu repositório com o repositório remoto

```bash
$ git fetch
```

Verifique se a branch que você quer criar já existe no repositório
```bash
git branch -a
```
Caso a branch não exista, você pode cria-la localmente e começar a trabalhar nela, para isso seguimos o padrão do gitflow, caso ainda não conheça, você pode ver [aqui](https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html).

No windows ele já acompanha o instalador do git, já no Linux e Mac, ele precisa ser instalado manualmente, veja 


Crie a branch
```bash
git branch <nome_da_branch>

** Em caso de duvida use o exemplo abaixo: **
git branch <feature/nome_da_feature>
git branch <bugfix/nome_do_bug_ou_numero_da_issue>
```

Selecione a branch que você criou
```bash
git checkout <nome_da_branch>
```