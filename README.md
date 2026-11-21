# Projeto TP2 - Biblioteca
Aplicação de consola desenvolvida em **Python** no âmbito do **Trabalho Prático 2 - Desenvolver a aplicação (TP2)**, que permite gerir utilizadores, consultar um catálogo de obras literárias, efetuar requisições de livros, guardar favoritos, acompanhar prazos de devolução e consultar informações gerais da biblioteca.

---

## Índice
- [Projeto TP2 - Biblioteca](#projeto-tp2---biblioteca)
  - [Índice](#índice)
  - [Funcionalidades Implementadas](#funcionalidades-implementadas)
    - [1. Gestão de Utilizadores (`utilizadores.py`)](#1-gestão-de-utilizadores-utilizadorespy)
    - [2. Catálogo de Livros (`catalogo.py`)](#2-catálogo-de-livros-catalogopy)
    - [3. Requisições e Histórico (`Requisicoes.py`)](#3-requisições-e-histórico-requisicoespy)
    - [4. Prazos e Avisos de Devolução (`prazos.py`)](#4-prazos-e-avisos-de-devolução-prazospy)
    - [5. Lista de Favoritos (`favoritos.py`)](#5-lista-de-favoritos-favoritospy)
    - [6. Informações e Regulamento (`informacoes.py`)](#6-informações-e-regulamento-informacoespy)
  - [Arquitetura e Estrutura do Projeto](#arquitetura-e-estrutura-do-projeto)
  - [Requisitos e Configuração](#requisitos-e-configuração)
  - [Fluxo de Trabalho Git](#fluxo-de-trabalho-git)
  - [Documentação Detalhada (Wiki)](#documentação-detalhada-wiki)
  - [Equipa de Desenvolvimento](#equipa-de-desenvolvimento)

---

## Funcionalidades Implementadas

### 1. Gestão de Utilizadores (`utilizadores.py`)
- **Criação de conta:** Registo com validação de nome de utilizador único, nome completo, e-mail válido (contendo `@`) e palavra-passe, com opção de cancelamento (`0`) em qualquer etapa.
- **Autenticação:** Início e término de sessão (`iniciar_sessao` / `terminar_sessao`).
- **Gestão de perfil:** Alteração de nome, e-mail ou palavra-passe e eliminação irreversível da conta mediante confirmação.

### 2. Catálogo de Livros (`catalogo.py`)
- **Consulta integral:** Listagem de todas as obras disponíveis no acervo inicial (10 obras clássicas), indicando ID, título, autor, ano, género e estado (`Disponível` / `Indisponível`).
- **Pesquisa e filtragem:** Pesquisa por título, pesquisa por autor e filtragem por género literário (insensível a maiúsculas/minúsculas).
- **Detalhes e destaques:** Consulta da ficha completa de uma obra (incluindo sinopse) e listagem dos livros mais requisitados.

### 3. Requisições e Histórico (`Requisicoes.py`)
- **Requisição de obras:** Empréstimo de livros disponíveis através do respetivo ID, atualizando automaticamente o estado para indisponível e definindo uma data limite de devolução de **14 dias** a contar da data de requisição.
- **Consulta de empréstimos:** Visualização das requisições ativas e respetivas datas limite.
- **Devolução e histórico:** Registo de devolução pelo título do livro, reposição automática da disponibilidade no catálogo e registo no histórico de requisições concluídas.

### 4. Prazos e Avisos de Devolução (`prazos.py`)
- **Cálculo de dias restantes:** Cálculo dinâmico da diferença entre a data limite de devolução e a data atual (`date.today()`).
- **Menu dedicado (`4. Prazos`):** Consulta rápida do estado temporal de todos os livros atualmente requisitados.

### 5. Lista de Favoritos (`favoritos.py`)
- **Gestão pessoal por utilizador:** Adição de obras do catálogo aos favoritos do leitor autenticado (evitando duplicados) e consulta da lista pessoal guardada.

### 6. Informações e Regulamento (`informacoes.py`)
- **Contactos e localização:** Consulta da morada, coordenadas GPS, transportes públicos, contactos telefónicos/digitais e horário de funcionamento.
- **Regulamento interno:** Regras de requisição (limite de obras, identificação), prazos/renovações e normas de utilização dos espaços.

---

## Arquitetura e Estrutura do Projeto

O código encontra-se modularizado por domínio funcional na raiz do repositório, orquestrado pelo ponto de entrada `main.py`:

```text
Biblioteca/
├── main.py             # Ponto de entrada da aplicação e menus principais (com e sem sessão)
├── utilizadores.py     # Registo, autenticação, edição de perfil e eliminação de conta
├── catalogo.py         # Base de dados em memória do catálogo e funções de pesquisa/filtro
├── Requisicoes.py      # Empréstimos ativos, devoluções, histórico e integração com prazos
├── prazos.py           # Cálculo de dias restantes
├── favoritos.py        # Gestão da lista de livros favoritos por utilizador
├── informacoes.py      # Localização, horários, contactos e regulamento da biblioteca
├── .gitignore          # Exclusão de ficheiros temporários e cache Python (__pycache__, etc.)
└── README.md           # Documentação principal do projeto
```

> **Nota sobre persistência de dados:** Os dados de utilizadores, catálogo, requisições, histórico e favoritos são mantidos em memória durante a execução da sessão (estruturas `list` e `dict` em Python).

---

## Requisitos e Configuração

- **Linguagem:** Python **3.10** ou superior (necessário devido ao uso de *type hints* com união `list[dict] | None` e `date | None` em `catalogo.py` e `prazos.py`).
- **Bibliotecas externas:** Nenhuma. O projeto utiliza apenas a biblioteca padrão do Python (`datetime`).
- **Sistema Operativo:** Compatível com Windows, Linux e macOS (terminal com suporte UTF-8 para correta visualização de acentuação e emojis).

---

## Fluxo de Trabalho Git

O desenvolvimento seguiu uma estratégia baseada em *feature branches* isoladas por funcionalidade, integradas no ramo principal (`main`) através de *merges* e *Pull Requests* associados às *Issues* do repositório:

| Ramo (`Branch`) | Módulo / Responsabilidade |
| :--- | :--- |
| `main` | Código estável e integrado da aplicação |
| `feature/utilizadores` | Gestão de contas e autenticação (`utilizadores.py`) |
| `feature/catalogo-consultas` | Catálogo de livros e pesquisas (`catalogo.py`) |
| `feature/requisicoes` | Empréstimos, devoluções e histórico (`Requisicoes.py`) |
| `feature/prazos-devolucao` | Cálculo de prazos (`prazos.py`) |
| `feature/favoritos` | Lista de livros favoritos (`favoritos.py`) |
| `feature/funcionalidades-adicionais` | Informações gerais e regulamento (`informacoes.py`) |

---

## Documentação Detalhada (Wiki)

Para consultar a documentação interna do projeto — incluindo as regras de trabalho nos ramos Git, estrutura de pastas, estruturas de dados utilizadas, parâmetros importantes, esquemas da aplicação e guias rápidos para a equipa — dá uma vista de olhos na **[Wiki do Projeto](https://github.com/RodrigoOliveira29/Biblioteca/wiki)**.

---

## Equipa de Desenvolvimento

| Elemento | GitHub | Módulo(s) Principal(is) |
| :--- | :--- | :--- |
| Bernardo Gonçalves | `@BernardoGoncalves26` | Catálogo e Prazos (`catalogo.py`, `prazos.py`) |
| Rodrigo Oliveira | `@RodrigoOliveira29` | Utilizadores e Favoritos (`utilizadores.py`, `favoritos.py`) |
| João Montes | `@JoaoMontes79` | Requisições e Informações (`Requisicoes.py`, `informacoes.py`) |