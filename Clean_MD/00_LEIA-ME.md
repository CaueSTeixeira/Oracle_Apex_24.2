# Documentação APEX 24.2 em Markdown (extraída de CaueSTeixeira/Oracle_Apex_24.2)

Origem: HTML oficial da Oracle (APEX 24.2). Convertido para Markdown limpo (sem menus/imagens/links internos).
Tokens estimados = caracteres / 4 (aproximação).

## Camada 1 — carregar SEMPRE no projeto (~2,3 mil tokens)
- 00_indice_apex_api.md  — os 61 pacotes APEX_* da 24.2, uma linha de finalidade cada (nível 1 do índice)
- 00_indice_js_api.md    — namespaces apex.* e membros (política: JS só em último caso)

## Camada 2 — carregar como arquivos do projeto (recuperados sob demanda)
| Pasta | Conteúdo | ~Tokens |
|---|---|---|
| api_indice/ | Nível 2 do índice: um arquivo por pacote APEX_* (61) com os nomes exatos de todos os subprogramas. Um pacote costuma ter 100-1.000 tokens (APEX_UTIL ~1,5 mil) | 13,5 mil |
| api_compacto/ | APEX_UTIL, APEX_APPLICATION, APEX_ERROR, APEX_DEBUG, APEX_COLLECTION, APEX_SESSION, APEX_SESSION_STATE, APEX_STRING, APEX_JSON, APEX_PAGE, APEX_AUTHORIZATION, APEX_ITEM — só descrição, sintaxe, parâmetros e retorno (sem exemplos) | 85 mil |
| app_builder/ | Estado de sessão e itens; processamento de página (processos, validações, computations, branches, condições); Dynamic Actions; Debug; Autorização | 48 mil |
| js_api/ | apex.item, item, apex.page, apex.server, apex.message, apex.da, apex.region, region, apex.util, apex.event, apex.debug, apex.navigation, apex.lang (sem exemplos) | 43 mil |
| release_notes/ | Novidades, mudanças de comportamento, depreciados, problemas conhecidos da 24.2 | 15 mil |

Dica: APEX_UTIL (~31 mil) e APEX_COLLECTION/APEX_JSON/APEX_ITEM são os maiores; se o projeto ficar pesado, suba só os pacotes que o sistema realmente usa.

## Regra de consulta da API PL/SQL
Antes de citar qualquer subprograma APEX_*, abra api_indice/<PACOTE>.md e confirme o nome exato (e a assinatura em api_compacto/<PACOTE>.md, se existir). Se não estiver no arquivo do pacote, responder "não encontrei na documentação da 24.2".

## Regra de citação
Cada arquivo traz o comentário "Fonte:" com a publicação. Link base: https://docs.oracle.com/en/database/oracle/apex/24.2/
(aeapi = API Reference, htmdb = App Builder, aexjs = JavaScript API, htmrn = Release Notes)

## Fora do pacote (de propósito)
SQL Workshop, Administration, End User, Installation, Licensing, Accessibility; exemplos de código; Oracle Database 19c (não faz parte do repositório).
