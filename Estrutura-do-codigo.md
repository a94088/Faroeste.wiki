# Estrutura do código

## Ficheiros
Faroeste/
├── main.py        # Menu principal
├── funcoes.py     # Lógica das opções e leitura/escrita em JSON
├── dados.json     # Ficheiro gerado automaticamente (biblioteca e playlists)
├── .gitignore     # Ficheiros ignorados pelo Git (ex.: pycache)
└── README.md      # Descrição do projeto

## Formato dos dados
Cada música é um dicionário:
`{"Título": "...", "Artista": "...", "Género": "...", "Ano": 2006}`

O ficheiro `dados.json` guarda:
- `biblioteca`: lista de músicas
- `playlists`: dicionário em que a chave é o nome da playlist e o valor é a lista das suas músicas

## Funções de `funcoes.py`

| Função | O que faz |
|---|---|
| `carregar_dados()` | Lê o `dados.json` (ou usa a biblioteca padrão) |
| `guardar_dados()` | Grava a biblioteca e as playlists no `dados.json` |
| `biblioteca_musicas()` | Mostra todas as músicas |
| `inserir_musica()` | Pede os dados, valida e adiciona uma música |
| `remover_musica()` | Remove uma música pelo título |
| `pesquisar_musica()` | Pesquisa por título ou artista |
| `criar_playlist()` | Cria uma playlist com músicas da biblioteca |
| `ver_playlists()` | Mostra as playlists e as suas músicas |
| `ver_artistas()` | Conta as músicas de cada artista |
| `sobre_nos()` | Mostra a apresentação do projeto |
| `estatisticas_biblioteca()` | Calcula e mostra as estatísticas |

## Organização do trabalho (Git)
Cada funcionalidade foi desenvolvida numa branch própria
(`feature/playlists`, `feature/artistas`, `feature/estatisticas`, ...)
e depois integrada no `main`.