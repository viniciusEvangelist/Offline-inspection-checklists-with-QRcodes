# Arquitetura

!!! warning "Rascunho"
    A ser escrito no marco M0. A visão geral abaixo vem do README e é o ponto de partida.

## Visão geral

```mermaid
flowchart LR
    subgraph phone["Celular do técnico (PWA)"]
        ui["Telas do checklist"] <--> idb[("IndexedDB<br/>cache + outbox")]
    end
    subgraph server["Servidor"]
        api["FastAPI"] --> db[("PostgreSQL")]
        api --> files[("Armazenamento<br/>de fotos")]
        api --> pdf["Relatórios em PDF<br/>(WeasyPrint)"]
    end
    admin["App web do gestor"] --> api
    idb <-->|"sincroniza quando online"| api
```

## Componentes

<!-- Frontend (área do gestor e app de campo), API, banco de dados, armazenamento de fotos, geração de PDF: o que cada um faz e com quem se comunica. -->

## Modelo de dados

<!-- Um diagrama entidade-relacionamento (erDiagram do Mermaid) de organizações, usuários, equipamentos, modelos, versões de modelo, inspeções e fotos. -->

## API

<!-- Os principais endpoints. O FastAPI gera a especificação OpenAPI completa; ponha o link aqui quando ela existir. -->

## Sincronização offline

<!-- O coração do projeto: o que o celular baixa, como a outbox funciona, por que repetir um envio é seguro, o que acontece com as fotos e com as sessões expiradas. Para cada escolha, ponha o link do registro de decisão que a justifica. -->

## Segurança

<!-- Autenticação, papéis (gestor, técnico), o que fica guardado no celular e por quanto tempo. -->

## Implantação

<!-- Onde cada parte roda e como uma nova versão chega lá. -->

## Testes

<!-- Unitários, de integração, e o teste ponta a ponta com Playwright que tira o navegador da rede. -->
