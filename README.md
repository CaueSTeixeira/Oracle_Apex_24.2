# Documentação Oracle APEX 24.2 (offline + Markdown)

Repositório de **referência**, não de aplicação: não contém exports de app, SQL ou PL/SQL.
Guarda a documentação oficial do Oracle APEX 24.2 em duas formas:

| Pasta | O que é | Para quê |
|---|---|---|
| [`content/`](content/) | HTML oficial da Oracle (pacote offline `apex_24.2.zip`) | Consulta completa no navegador |
| [`Clean_MD/`](Clean_MD/) | Recorte convertido para Markdown limpo | Base de conhecimento de um assistente de IA (projeto Claude) |

Ambiente de referência: Oracle APEX 24.2 sobre Oracle Database 19c.

---

## `content/` — documentação oficial em HTML

Cópia do pacote offline publicado pela Oracle. Para navegar, abra [`Readme.html`](Readme.html)
(lista as publicações e versões) ou direto [`content/index.html`](content/index.html).

Cada publicação fica numa subpasta com o código do livro:

| Código | Publicação |
|---|---|
| `aeapi` | API Reference (pacotes `APEX_*`) |
| `htmdb` | App Builder User's Guide |
| `aexjs` | JavaScript API Reference (`apex.*`) |
| `htmrn` | Release Notes |
| `aeadm` | Administration Guide |
| `aeutl` | SQL Workshop Guide |
| `aeeug` | End User's Guide |
| `aeacc` | Accessibility Guide |
| `aelim` | Licensing Information |
| `htmig` | Installation Guide |

Os mesmos códigos aparecem na URL pública: `https://docs.oracle.com/en/database/oracle/apex/24.2/<código>/`.

---

## `Clean_MD/` — Markdown para o assistente

Conversão do HTML oficial para Markdown limpo (sem menus, imagens e links internos),
pensada para ser carregada como arquivos de projeto do Claude. O guia completo está em
[`Clean_MD/00_LEIA-ME.md`](Clean_MD/00_LEIA-ME.md). Tokens estimados = caracteres / 4.

### Camada 1: carregar sempre (~4,7 mil tokens)

- [`00_indice_apex_api.md`](Clean_MD/00_indice_apex_api.md): os 12 pacotes `APEX_*` cobertos e os nomes de todos os seus subprogramas (evita inventar API).
- [`00_indice_js_api.md`](Clean_MD/00_indice_js_api.md): namespaces `apex.*` e seus membros.

### Camada 2: arquivos de projeto, recuperados sob demanda

| Pasta | Conteúdo | ~Tokens |
|---|---|---|
| [`api_compacto/`](Clean_MD/api_compacto/) | APEX_UTIL, APEX_APPLICATION, APEX_ERROR, APEX_DEBUG, APEX_COLLECTION, APEX_SESSION, APEX_SESSION_STATE, APEX_STRING, APEX_JSON, APEX_PAGE, APEX_AUTHORIZATION, APEX_ITEM (descrição, sintaxe, parâmetros e retorno; sem exemplos) | 85 mil |
| [`app_builder/`](Clean_MD/app_builder/) | Estado de sessão e itens; processamento de página; Dynamic Actions; Debug; Autorização | 48 mil |
| [`js_api/`](Clean_MD/js_api/) | apex.item, item, apex.page, apex.server, apex.message, apex.da, apex.region, region, apex.util, apex.event, apex.debug, apex.navigation, apex.lang (sem exemplos) | 43 mil |
| [`release_notes/`](Clean_MD/release_notes/) | Novidades, mudanças de comportamento, depreciados e problemas conhecidos da 24.2 | 15 mil |

Dica: APEX_UTIL (~31 mil tokens), APEX_COLLECTION, APEX_JSON e APEX_ITEM são os maiores.
Se o projeto ficar pesado, suba só os pacotes que o sistema realmente usa.

### Citação

Cada arquivo traz um comentário `Fonte:` com a publicação de origem.
Link base: https://docs.oracle.com/en/database/oracle/apex/24.2/

### Fora do recorte (de propósito)

- Livros: SQL Workshop, Administration, End User, Installation, Licensing, Accessibility (continuam disponíveis em HTML em `content/`).
- Exemplos de código.
- Pacotes `APEX_*` além dos 12 listados acima (ex.: APEX_ESCAPE, APEX_EXEC, APEX_MAIL, APEX_WEB_SERVICE). Eles não estão nem no índice da camada 1; consulte `content/aeapi/` (ex.: `content/aeapi/APEX_MAIL.html`).
- Documentação do Oracle Database 19c.

---

## Origem

A documentação é © Oracle e foi obtida do pacote offline oficial do APEX 24.2.
Este repositório serve apenas como referência de estudo e de apoio ao desenvolvimento.
