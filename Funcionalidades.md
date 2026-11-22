# Funcionalidades

A aplicação funciona através de um menu de comandos (`main.py`).
Ao arrancar, carrega os dados do ficheiro `dados.json`. Se o ficheiro
não existir, começa com uma biblioteca de exemplo com 3 músicas.

| Opção | Nome | Descrição |
|---|---|---|
| 1 | Ver biblioteca | Lista todas as músicas com título, artista, género e ano |
| 2 | Inserir música | Pede título, artista, género e ano e adiciona a música |
| 3 | Remover música | Remove a música com o título indicado (sem distinguir maiúsculas/minúsculas) |
| 4 | Pesquisar música | Procura por parte do título ou do artista |
| 5 | Criar playlist | Cria uma playlist e adiciona músicas existentes na biblioteca |
| 6 | Ver playlists | Mostra todas as playlists e as respetivas músicas |
| 7 | Ver artistas | Mostra cada artista e quantas músicas tem na biblioteca |
| 8 | Sobre nós | Apresenta o projeto |
| 9 | Estatísticas | Totais, género mais comum, música mais antiga e mais recente |
| 0 | Sair | Termina a aplicação |

## Regras e validações

**Inserir música**
- Título, artista e género não podem estar vazios.
- O ano tem de ser um número inteiro entre 1900 e 2100.
- Não é possível adicionar uma música que já exista (duplicado).

**Pesquisar música**
- A pesquisa não distingue maiúsculas de minúsculas.
- Se não for escrito nada ou não houver resultados, é mostrada uma mensagem de aviso.

**Criar playlist**
- O nome não pode estar vazio.
- Se já existir uma playlist com esse nome, a aplicação pergunta se se pretende substituí-la.
- As músicas são adicionadas pelo título e têm de existir na biblioteca.
- Uma música não pode ser adicionada duas vezes à mesma playlist.
- Para terminar, escreve-se `0`.

## Persistência dos dados
Os dados são guardados em `dados.json` sempre que se insere ou remove
uma música ou se cria uma playlist.