# Autenticação com o GitHub

### Baixar [GitHub Cli](https://cli.github.com/)

### Fazer login

``` bash
gh auth login
``` 
# Comandos Git

### Baixar o repositório
 ``` bash 
git clone https://github.com/TECFlyingCommunity/e-vote.git
```

### Verificar os status do git 
``` bash 
git status
```

### Adicionar todos os arquivos alterados 
``` bash
git add --all
```
### Escrever o commit com um editor de texto 
``` bash
git commit -s
```
### Editor de commit simples para o linux
[Commit](https://flathub.org/apps/details/re.sonny.Commit)

### Enviar as atualizações para o GitHUb
``` bash 
git push
``` 
ou
``` bash 
git push origin nome_da_branch
```

### Atualizar a branch
``` bash 
git pull
```

### Mudar para outra branch 
``` bash 
git checkout nome_da_branch
```

### Para criar uma nova branch
``` bash 
git checkout -b nome_da_branch
```
# Estrutura do commit 

### Primeira linha -> Titulo
Deve conter o titulo da mensagem

### Segunda linha -> Descrição da tarefa 
Deve conter a descrição da tarefa que você realizou 

### Terceira linha -> Referencia para a tarefa 
Deve conter a referencia para a tarefa na qual você esta trabalhando.
Exemplo:
```
TECFlyingCommunity/e-vote#numero_da_issues
``` 
Coloque o numero da issues que você esta trabalhando no local indicado.