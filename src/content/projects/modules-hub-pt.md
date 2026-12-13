---
locale: pt
translationKey: modules-hub
pathSlug: modules-hub
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "modules-hub: Automação GitHub Compartilhada"
description: "Workflows reutilizáveis e composite actions do GitHub para validar, publicar releases e manter repositórios de engenharia."
seo_title: "modules-hub | GitHub Actions Compartilhadas | Lucas Bedatty"
seo_description: "Veja como o modules-hub organiza workflows reutilizáveis e composite actions do GitHub com contratos documentados e testes automatizados."
technologies:
  - GitHub Actions
  - YAML
  - JavaScript
  - Composite Actions
  - Reusable Workflows
  - Node.js
github_link: "https://github.com/Bedatty-Engineering/modules-hub"
architecture_notes: "Definições de workflow em YAML expõem contratos workflow_call versionados para repositórios consumidores. Workflows reutilizáveis controlam orquestração de jobs, permissões, runners e fluxo de secrets; composite actions em composite/ agrupam capacidades por etapa, incluindo actions JavaScript/Node.js. Guias de consumidores documentam entradas e permissões, e testes de contrato verificam essas interfaces. Consumidores adotam releases por tag para validar mudanças compartilhadas antes da distribuição."
---

## Visão geral

O modules-hub é a camada de automação compartilhada dos repositórios da Bedatty Engineering. Ele organiza workflows e composite actions do GitHub para que os repositórios usem padrões consistentes de validação, release e manutenção por meio de um workflow chamador pequeno.

## 🧭 Modelo de reutilização

~~~mermaid
flowchart LR
  Caller["📄 Workflow do repositório"] --> Shared["🧭 Workflow reutilizável"]
  Shared --> Composite["🧩 Composite action"]
  Composite --> Result["✅ Validação, release ou manutenção"]
  Tests["🧪 Testes de contrato"] -. protegem .-> Shared
  Guide["📚 Guia do consumidor"] -. explica .-> Caller
~~~

## Contratos e operação

O repositório consumidor define os eventos, entradas e secrets específicos do seu projeto. O workflow reutilizável coordena jobs, permissões, seleção de runners e condições. Composite actions agrupam sequências de etapas para uma capacidade específica.

Os requisitos de cada consumidor são documentados junto dos workflows, e testes de contrato protegem as interfaces compartilhadas. Os consumidores usam versões publicadas, permitindo validar e promover mudanças antes de adotá-las nos repositórios.

O modules-hub funciona como uma base de automação, sem se tornar um catálogo de cada repositório ou workflow. Seu foco é o contrato reutilizável entre o repositório consumidor e a implementação compartilhada.

## Fronteiras entre workflows e actions

O repositório é principalmente uma coleção de definições de workflows do GitHub Actions em YAML e composite actions; JavaScript e Node.js são usados quando uma action precisa executar lógica própria. Um repositório consumidor chama um workflow reutilizável publicado por `workflow_call`; esse workflow controla o grafo de jobs, seleção de runners, permissões, condições e entradas de secrets declaradas. Assim, os arquivos locais do consumidor permanecem pequenos e a implementação compartilhada concentra as políticas comuns.

Composite actions oferecem uma fronteira de reutilização mais granular. Elas agrupam etapas relacionadas em `composite/` para que workflows componham capacidades sem duplicar configuração ou validação. Guias em `docs/` e READMEs das actions descrevem entradas, secrets, permissões e comportamento esperado; cada consumidor consulta o guia do workflow que utiliza.

## Versionamento e validação de contratos

Os consumidores apontam para tags publicadas em vez de seguir mudanças ainda não revisadas na branch padrão. Esse limite por release permite que a implementação compartilhada evolua enquanto cada consumidor controla quando adotá-la. Testes de contrato exercitam interfaces de workflows reutilizáveis e composite actions, detectando entradas incompatíveis ou pressupostos diferentes antes da publicação de uma versão. O resultado é uma camada central de automação cujo principal produto é um contrato estável e documentado, não um pipeline monolítico.
