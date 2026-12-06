# Projeto Anna Bella

Site estático de quatro páginas sobre uma personalidade fictícia, "Anna Bella", feito com HTML e CSS como exercício de estrutura de páginas e navegação.

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página inicial ("Sobre Anna Bella") |
| `biografia.html` | Biografia |
| `campanhas-publicitarias.html` | Campanhas publicitárias |
| `contato.html` | Contato |

Todas compartilham o mesmo menu (Home, Biografia, Campanhas publicitárias, Contato) e a folha de estilos `style.css`.

## Estrutura

```text
.
├── *.html        # Páginas
├── style.css     # Estilos compartilhados
└── img/          # Capa, fotos e fundo
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5 e CSS3.
