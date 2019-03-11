# Fluxo de Versionamento

![Git WorkFlow](https://nvie.com/img/git-model@2x.png)

## Principais Branches
O repositório central deve possuir 2 branches principais

* master
* develop

A branch **master** é a principal branch do projeto, e contém versão do código que está em produção.

A branch **develop** contém o código mais atualizado que está em desenvolvimento.

## Outras Branches

A branch **features** contém as funcionalidades que estão sendo desenvolvidas.

A branch **release** Utilizada para como pré lançamento de produção. 

A branch **hotfix** Utilizada para correções urgentes na **branch** master ou **release**.

### Branch Features

* **branch feature** deve ter a **develop** como origem

`git checkout develop`

`git checkout -b features/id`

***

* Concluída a tarefa deve-se fazer o **commit** das alterações.

`git commit -m "[features/id] - Descrição do trabalho desenvolvido"`

***

* Após ter realizado o **commit** deve-se fazer a atualização da **develop**

`git checkout develop`

`git pull --rebase`

***

* Após a atualização da **develop**. Integramos nossas alterações com a **develop**

`git checkout features/id`

`git rebase develop`

***

* Após a integração das nossas alterações vamos enviar para o repositório.

`git push -f origin features/id`



### Branch Release

* Primeiro atualizamos a **develop**

`git checkout develop`

`git pull --rebase`

***

* Criamos a branch **release**

`git checkout -b release/x.x.x develop`

`git push origin release/x.x.x`


***

* Integrar a branch **release/x.x.x** com a **develop**

`git checkout develop`

`git merge --no-ff release/x.x.x`

`git push origin develop`

### Branch Master

Acessar a branch **master**:

`git checkout master`

`git pull --rebase`

***


Realize o merge da **master** com a **release**:

`git merge --no-ff release/x.x.x`

***


Envie as alterações para o repositório:

`git push origin master`

***


Crie a tag na branch **master** com a mesma versão que está no pom.xml:

   `git tag -a v1.x.x master`

   `git push --tags`

