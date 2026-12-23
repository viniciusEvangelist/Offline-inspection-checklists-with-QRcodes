# Atas de reunião

<!-- Uma seção por reunião, da mais recente para a mais antiga: data, quem participou, o que foi discutido e decidido e as tarefas, cada uma com um responsável. Seja breve. -->

## 2026-12-22

**Participantes:** Vinicius Evangelista e Geovanna Medeiros

**Assunto:** como escrever os requisitos ([issue #9](https://github.com/viniciusEvangelist/Offline-inspection-checklists-with-QRcodes/issues/9))

Esta ata foi escrita depois da reunião, com base no guia que Vinicius apresentou ("Guia para escrever os requisitos").

**O que foi discutido**

- **Onde os requisitos entram:** o mesmo material serve para a seção 4 do documento de visão e para a [página de requisitos](../requirements.md) deste site.
- **Ponto de partida:** a seção 1 do documento de visão, o README e o [roadmap](roadmap.md).
- **Estrutura:** cinco níveis, dos perfis de usuário até os critérios de aceitação. Cada item pertence a um item do nível de cima, então todo critério pode ser rastreado até o problema.
- **Requisitos funcionais e não funcionais:** os dois precisam ser testáveis e dizem o que o sistema faz, não como ele é construído. Escolhas técnicas vão para um ADR.
- **Histórias de usuário:** "Como &lt;perfil&gt;, quero &lt;ação&gt; para &lt;benefício&gt;", com 3 a 6 critérios de aceitação que também cobrem os casos de erro.
- **Prioridades:** MoSCoW. Um requisito é Must se, sem ele, o produto não resolve o problema.

**Tarefas**

- [ ] Escrever os requisitos na ordem do guia: perfis, técnicas de elicitação, cenários, requisitos funcionais e não funcionais, histórias com critérios de aceitação e, por fim, prioridades e marcos. (Geovanna, #9)
- [ ] Escolher as técnicas de elicitação em dupla. (a dupla)
- [ ] Revisar os requisitos em dupla antes do pull request. (a dupla)
