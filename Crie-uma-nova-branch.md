Sincronize o seu repositório com o repositório remoto

```bash
$ git pull
```

Verifique se a branch que você quer criar já existe no repositório
```bash
git branch -a 
(para sair aperte "q")
```
Caso a branch não exista, você pode cria-la localmente e começar a trabalhar nela, para isso seguimos o padrão do gitflow, caso ainda não conheça, você pode ver [aqui](https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html).

No windows ele já acompanha o instalador do git, já no Linux e Mac, ele precisa ser instalado manualmente, veja [aqui](https://github.com/espacomercado/guia-de-desevolvimento/wiki/Instala%C3%A7%C3%A3o-do-Gitflow).

Crie a branch de acordo com que é demandado. Em caso de nova feature:
```bash
git branch <feature/nome_da_feature>
```
ou 
```bash
git flow feature start <nome_da_feaure>
```
Em caso de correção de Bugs:
```bash
git branch <hotfix/nome_do_bug_ou_numero_da_issue>
```
ou
```bash
git flow hotfix start VERSAO [ISSUE OU A QUE SE REFERE]
```
Caso não esta usando o Gitflow, o comando abaixo é obrigatório.
```bash
git checkout <nome_da_branch>
```