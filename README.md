# Lanchonete do Campus

Projeto da aula **Versionamento de código com Git e GitHub**.

## As branches

| Branch | Para que serve |
|---|---|
| `main` | Produção: o que o cliente vê |
| `staging` | Homologação: onde se testa antes de publicar |
| `develop` | Desenvolvimento: onde o trabalho da equipe se junta |
| `feature/...` | Uma funcionalidade em construção |

## Desafio para a próxima aula

Escolha **um comando** da lista abaixo, use neste projeto e conte para a turma o que ele faz.

1. Faça um **fork** deste repositório.
2. Clone a sua cópia e entre na pasta:

       git clone https://github.com/SEU-USUARIO/lanchonete.git
       cd lanchonete

3. Crie a sua branch:

       git checkout -b desafio-seu-apelido

4. Faça uma alteração no site, usando o comando que você escolheu.
5. Crie o arquivo `pedidos/seu-apelido.md` com o nome do comando, o que ele fez e o texto que apareceu no terminal (a sua evidência).
6. Salve e envie:

       git add .
       git commit -m "Desafio: nome do comando"
       git push -u origin desafio-seu-apelido

7. No GitHub, abra um **pull request** para a branch `develop`.

> O repositório é público. Use um apelido e não escreva dados pessoais. Antes de colar o texto do terminal, apague nomes de usuário, e-mails e caminhos do seu computador.

## Comandos para escolher

| Comando | Para que serve |
|---|---|
| `git status` | Mostra o que mudou e ainda não foi salvo |
| `git log --oneline` | Lista os commits |
| `git diff` | Mostra o que mudou, linha por linha |
| `git show` | Mostra os detalhes de um commit |
| `git blame index.html` | Mostra quem alterou cada linha |
| `git restore index.html` | Descarta a alteração não salva de um arquivo (não dá para desfazer) |
| `git revert HEAD` | Cria um commit que desfaz o último |
| `git stash` | Guarda uma alteração para retomar depois |
| `git tag v1.0` | Marca uma versão |

## Sem computador ou sem conta?

Escolha um comando da lista, pesquise o que ele faz e traga a explicação com um exemplo.

## Para estudar

- Livro Pro Git, em português: https://git-scm.com/book/pt-br/v2
- Referência dos comandos do Git: https://git-scm.com/docs
- Documentação do GitHub, em português: https://docs.github.com/pt
- Jogo para treinar branches e merge: https://learngitbranching.js.org/?locale=pt_BR

## Licença

[MIT](LICENSE): pode copiar, alterar e reaproveitar este material, mantendo o aviso de licença.
