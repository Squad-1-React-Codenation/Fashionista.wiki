Instale o GitHub CLI

https://github.com/cli/cli

1. Crie um fork do do repositorio da Undefined

2. Clone o fork recem gerado
`git clone git@github.com:SEU_USUARIO/Fashionista.git`

3. Crie um remote que aponte para o remote da Undefined
`git remote add git@github.com:Squad-1-React-Codenation/Fashionista.git`

4. Dentro do repositorio clonado, execute um comando do github cli, exemplo: `gh issue list`, isso pedira para você autenticar o github, caso ainda não tenha.

## Checkout em PR's

1. Execute o comando `gh pr list`, ele exibira todos prs abertos no momento
2. Consulte número do PR, após isso execute o commando `gh pr checkout #NUMBERO_DO_PR`, após isso sera criada ou atualizada uma nova branch com as modificações daquele pr. Caso a branch tenha sofrido um `push --force` sera necessario apagar a branch na sua maquina `git branch -D NOME_DA_BRANCH` e então executar o comando novamente