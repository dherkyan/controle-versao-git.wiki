# Fluxo de Versionamento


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





