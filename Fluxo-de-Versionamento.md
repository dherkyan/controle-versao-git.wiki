# Fluxo de Versionamento

![Git WorkFlow](https://drive.google.com/file/d/1UOqpwbbiWYnK7cJtC4tyvfSokn2QPdR9/view?usp=sharing)

### Branch Features

* Todas **branch feature** deve ter a **develop** como origem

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

`git checkout task-id`

`git rebase develop`

***

* Após a integração das nossas alterações vamos enviar para o repositório.

`git push origin task-id`



### Branch Release

* Primeiro atualizamos a **develop**

`git checkout develop`

`git pull --rebase`

***

* Criamos a branch **release**

`git checkout -b release-x.x.x develop`

`git push origin release-x.x.x`


***

* Integrar a branch **release-x.x.x** com a **develop**

`git checkout develop`

`git merge --no-ff release-x.x.x`

`git push origin develop`




