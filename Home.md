`git checkout develop`
`git checkout -b task-x`
`git checkout develop`
`git pull --rebase`
`git checkout -b task-x`
`git rebase develop`
`git push origin task-x`


`git status`

`git log --oneline --graph`

`git clone https://github.com/tdstecnologia/curso-java-task-01.git`

`git clone https://github.com/tdstecnologia/curso-java-task-01.git tasks`

# Controle de Versão com Git


## Adicionando informações básicas no Git
Cada vez que é realizado um `commit `no git ele utiliza as informações para identificar o autor do `commit`

```bash
git config --global user.name "informe seu nome"
```

```bash
git config --global user.email "inform seu nome"
```

Para ver as informações armazenadas execute o mesmo comando, porém sem os parâmetros
```bash
git config --global user.name
-- nome informado
```

```bash
git config --global user.email
-- e-mail informado
```

Para visualizar as informações armazenadas podemos utilizar o comando
```bash
git config --global --list
```

## Funções Básicas


## Clone e Criação de Projetos


### init
Este comando cria um repositório Git vazio - basicamente um diretório .git

```git
git init
```

### clone
Clona uma repositório remoto para um repositório local.

```git
git clone <url-do-repositorio>
```

`git clone <url-do-repositorio> <nome-do-diretorio>` 

### add
Adiciona arquivos na Stage. 

**Exe:**

`git add .` -> Adiciona todos arquivos com criados/modificados na Stage

`git add <caminho-do-arquivo>` -> Adiciona o arquivo informado na Stage

### status 
Exibe informações como arquivos criados/modificados, dentro ou fora da stage e diferenças entre o repositório local e remoto.

**Exe:**

`git status` -> Exibe informações

`git status -s` -> Exibe informações resumidas.


### commit
Salvar as alterações no repositório. 

**Exe:**

`git commit -m"Mensagem informativa"` -> Salva as alterações

`git rebase <nome-da-branch>`

`git checkout <nome-da-branch>`

`git checkout <hash-do-commit>`

`git checkout -b <nome-da-branch>`

`git log --oneline --graph`

## Desfazendo Alterações

### git reset

### git revert


### stash
Remove as alterações do projeto e Armazena separadamente do código
`git stash save "Mensagem de Identificação do stash"`

`git stash list`

`git stash clear`

`git stash drop stash{x}`

`git stash pop stash{x}`

`git stash apply stash{x}`

### alias

Criando alias para comandos comuns

* alias `git go` para fazer o checkout

`
git config --global alias.go checkout
`

* alias `git graph` para fazer o log

`
git config --global alias.graph 'log --oneline --graph'
`




