# Áurea Den

Catálogo de filmes com contas de usuário, painel de administração e filtros, desenvolvido pela equipe **Devs Den** como trabalho da ETEC.

🔗 **Site no ar:** [aurea-den.netlify.app](https://aurea-den.netlify.app/)

![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Prévia](#prévia)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como rodar localmente](#como-rodar-localmente)
- [Banco de dados](#banco-de-dados)
- [Como funciona o gênero múltiplo](#como-funciona-o-gênero-múltiplo)
- [Deploy](#deploy)
- [Equipe](#equipe)

---

## Sobre o projeto

O Áurea Den é um site de catálogo de filmes com dois tipos de conta: **cliente**, que navega, busca e filtra, e **administrador**, que cadastra, edita e apaga filmes por um painel próprio (o *Dev Tools*).

O front-end é feito só com HTML, CSS e JavaScript puro, sem framework, e conversa com uma API em FastAPI que guarda tudo num PostgreSQL.

## Prévia

**Home**, com o carrossel dos filmes mais bem avaliados e a grade de filmes:

![Home do Áurea Den](docs/img/home.png)

**Filtro por gênero** com seleção múltipla (aqui, Terror e Aventura ao mesmo tempo):

![Filtro por gênero](docs/img/genero.png)

**Dev Tools**, o painel do administrador pra cadastrar, editar e apagar filmes:

![Painel Dev Tools](docs/img/dev-tools.png)

**Créditos**, com a equipe e a função de cada integrante:

![Página de Créditos](docs/img/creditos.png)

---

## Funcionalidades

**Para todos os usuários**

- Busca por nome em tempo real
- Filtro por gênero com **seleção múltipla** (o botão "Todos" limpa a seleção)
- Ordenação por nota com um botão só, que alterna entre padrão, menor → maior e maior → menor
- Carrossel de destaque na home com os 5 filmes mais bem avaliados, com autoplay e navegação manual (setas e bolinhas)
- Modal com os detalhes de cada filme
- Tema claro/escuro, alternado pelo botão do header e lembrado entre as visitas
- Página de Créditos com foto, função e GitHub de cada integrante

**Para administradores**

- Painel **Dev Tools** com CRUD completo de filmes (criar, editar e apagar), tudo por modal
- Cada filme pode ter **vários gêneros** ao mesmo tempo, marcados por checkbox no cadastro
- Capa e banner separados por filme (o banner aparece no carrossel)

**Contas**

- Cadastro e login com autenticação por JWT
- Dois papéis: `ADM` e `CLIENT`
- Limite de **6 contas ADM** cadastradas ao mesmo tempo

## Tecnologias

| Camada | O que foi usado |
|---|---|
| Back-end | Python, FastAPI, SQLAlchemy |
| Banco de dados | PostgreSQL |
| Autenticação | JWT (python-jose) e hash de senha com bcrypt (passlib) |
| Front-end | HTML, CSS e JavaScript puro |
| Sessão no navegador | `localStorage` (token, usuário, role e tema) |
| Deploy | Railway (API e banco) e Netlify (front-end) |

## Estrutura do projeto

```
backend/
├── requirements.txt
├── Procfile
├── .env.example
└── app/
    ├── main.py
    ├── database.py
    ├── models/      # user.py, movie.py
    ├── schemas/     # user.py, movie.py
    ├── core/        # security.py
    └── routers/     # auth.py, movies.py

frontend/
├── index.html
├── genres.html
├── lists.html
├── releases.html
├── credits.html
├── dev-tools.html
├── css/
│   └── style.css
├── js/
│   ├── api.js            # URL da API e chamadas
│   ├── auth.js
│   ├── home.js
│   ├── render-movies.js
│   ├── genres.js
│   ├── busca.js
│   ├── ordenacao.js
│   ├── tema.js
│   ├── dev-tools.js
│   ├── lists.js
│   └── releases.js
└── img/             # logo e fotos da página de créditos

docs/
└── img/             # prints usados neste README
```

## Como rodar localmente

### Pré-requisitos

- Python 3.10 ou mais novo
- PostgreSQL rodando na sua máquina, com um banco criado (ex.: `aurea_den`)

### 1. Back-end

```bash
cd backend
cp .env.example .env      # depois edite o .env com os seus dados
pip install -r requirements.txt
uvicorn app.main:app --reload
```

A API sobe em `http://127.0.0.1:8000` e a documentação automática fica em `http://127.0.0.1:8000/docs`.

**Variáveis de ambiente (`.env`)**

```env
DATABASE_URL=postgresql://usuario:senha@localhost:5432/aurea_den
SECRET_KEY=troque-por-uma-chave-aleatoria-forte
```

> ⚠️ Sem a `SECRET_KEY`, a API usa um valor padrão que serve só pra teste local. Em produção, sempre defina uma chave própria.

### 2. Front-end

Abra o `frontend/index.html` no navegador ou use a extensão **Live Server** do VS Code.

O `frontend/js/api.js` aponta por padrão pra `http://127.0.0.1:8000`, então não precisa mudar nada pra rodar local. Só altere a `URL_API` quando for publicar (veja [Deploy](#deploy)).

## Banco de dados

As tabelas são criadas automaticamente na primeira subida da API (`Base.metadata.create_all`), incluindo a `movie_genres`. Não precisa de migration.

Se você já tinha um banco criado **antes** dos campos `role` e `banner_url` existirem, ou antes de o gênero virar uma lista, apague as tabelas e os tipos enum pra eles serem recriados certos:

```sql
DROP TABLE IF EXISTS movie_genres;
DROP TABLE IF EXISTS movies;
DROP TABLE IF EXISTS users;
DROP TYPE IF EXISTS user_role;
DROP TYPE IF EXISTS movie_genre;
```

> ⚠️ Isso apaga todos os dados. Use só em desenvolvimento.

## Como funciona o gênero múltiplo

`MovieGenre` é um enum fixo com os valores possíveis: Ação, Drama, Ficção, Terror, Comédia, Aventura, Espadachim, Romance, Melhor amigo, Anime e Outros.

Como um filme pode ter vários gêneros ao mesmo tempo, eles não ficam num campo só dentro do filme. Ficam numa tabela à parte, a `movie_genres`, que liga cada `movie_id` a um valor do enum.

### Adicionando um gênero novo

São 4 arquivos pra mexer:

| # | Arquivo | O que fazer |
|---|---|---|
| 1 | `backend/app/models/movie.py` | Adicionar o valor no enum `MovieGenre` |
| 2 | `frontend/js/dev-tools.js` | Adicionar o rótulo em português na função `rotuloGenero` |
| 3 | `frontend/dev-tools.html` | Adicionar o checkbox no formulário de cadastro |
| 4 | `frontend/genres.html` | Adicionar o botão de filtro na página de Gênero |

Não precisa mexer em `schemas/movie.py` nem em `routers/movies.py`, porque eles trabalham com "lista de gêneros" de forma genérica e não dependem de quais valores existem.

## Deploy

### Back-end e banco → Railway

1. Crie um projeto no Railway ligado ao repositório do GitHub (pasta `backend/`).
2. Adicione um serviço de **PostgreSQL** no mesmo projeto. O Railway injeta a `DATABASE_URL` sozinho.
3. Em *Variables*, defina a `SECRET_KEY` manualmente.

O `requirements.txt` e o `Procfile` já estão em `backend/`.

### Front-end → Netlify

1. Antes de publicar, troque a `URL_API` em `frontend/js/api.js` pelo domínio que o Railway gerou.
2. No Netlify, conecte o repositório do GitHub.
3. Deixe o *Build command* vazio (não tem build) e aponte o *Publish directory* pra `frontend`.

## Equipe

Projeto desenvolvido pela equipe **Devs Den** ([github.com/etecvav26-1C2-03](https://github.com/etecvav26-1C2-03)).

| Nome | Função | GitHub |
|---|---|---|
| Felipe Barbosa Santos | Back-end, JavaScript e liderança do projeto | [@felipebsa](https://github.com/felipebsa) |
| Guilherme Miguel Rodrigues Pereira Lakonski | Rodapé e seção de Créditos | [@LAKONSKI](https://github.com/LAKONSKI) |
| Richard Murilo Araújo Freire | Navbar e Header | [@richard426278](https://github.com/richard426278) |
| Gabriel Fernandes Barbarini | CSS | [@FeLaLost](https://github.com/FeLaLost) |
| Cauã | Testes | [@CauanSouzaa](https://github.com/CauanSouzaa) |
| Eduardo | Conteúdo (cadastro de filmes) | [@Eduardo-Bargueiras](https://github.com/Eduardo-Bargueiras) |

Mais detalhes de cada parte na página `/credits.html` do site.
