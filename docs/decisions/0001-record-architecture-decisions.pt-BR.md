# 0001 – Registrar decisões de arquitetura

- **Status:** Proposto
- **Data:** 2026-12-16

## Contexto

Escolhas como tornar as inspeções imutáveis ou gerar os IDs no celular moldam o sistema inteiro. Sem um registro, os motivos se perdem. Quem entra na equipe, ou quem lê o projeto num portfólio, não consegue distinguir uma escolha deliberada de um acaso.

## Decisão

Vamos registrar cada decisão significativa num registro de decisão de arquitetura (ADR), no formato proposto por Michael Nygard: contexto, decisão e consequências. Os ADRs ficam em `docs/decisions/`, são numerados em ordem e nunca são reescritos. Uma decisão que muda ganha um novo ADR, que substitui o antigo.

## Consequências

- Um pull request que toma uma decisão significativa acrescenta um ADR.
- Os primeiros ADRs a escrever no M0 tratam do PWA offline-first, das inspeções imutáveis, dos IDs gerados no celular e dos modelos versionados.
