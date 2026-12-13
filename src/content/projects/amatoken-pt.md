---
locale: pt
translationKey: amatoken
pathSlug: amatoken
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "amatoken: Dashboard Local de Uso e Custos de IA"
description: "Um dashboard self-hosted que reúne dados de sessões do Claude Code e Codex, uso de tokens, custos estimados, orçamentos e preços."
seo_title: "amatoken | Dashboard de Uso e Custos de IA | Lucas Bedatty"
seo_description: "Conheça o amatoken, um dashboard local para uso do Claude Code e Codex, custos de tokens, orçamentos, preços e operações por sessão."
technologies:
  - Go 1.24+
  - Docker Compose
  - SQLite
  - JavaScript
  - Alpine.js
  - Chart.js
  - Claude Code
  - Codex
  - OpenRouter
github_link: "https://github.com/Bedatty-Engineering/amatoken"
architecture_notes: "Um servidor em Go 1.24+ separa a ingestão local de sessões, persistência SQLite, preços, telemetria opcional do RTK e handlers HTTP. Fontes JSONL do Claude Code e, opcionalmente, do Codex são lidas incrementalmente por notificações do sistema de arquivos e reconciliação periódica; IDs de mensagens e offsets salvos permitem retomar imports após reinicializações. A API serve um dashboard embutido feito com Alpine.js e Chart.js. O Docker Compose monta entradas locais e um volume persistente, mantendo o serviço self-hosted."
---

## Visão geral

O amatoken é um dashboard self-hosted para explorar o uso e os custos de ferramentas de programação com IA. Ele lê o histórico local de sessões do Claude Code e também pode ingerir sessões do Codex, organizando tokens, custos estimados e atividade por projeto, sessão e modelo.

## 🧭 Fluxo local dos dados

~~~mermaid
flowchart LR
  Claude["🧠 Sessões do Claude Code"] --> Import["📥 Ingestão local"]
  Codex["🤖 Sessões do Codex"] --> Import
  Import --> DB[("🗄️ SQLite")]
  Pricing["💱 Preços do OpenRouter"] --> Dashboard["📊 Dashboard local"]
  DB --> Dashboard
  RTK["📉 Histórico opcional do RTK"] --> Dashboard
~~~

## Visualizações de uso

O dashboard reúne uso e preços com informações de orçamento, economia e detalhes das sessões. Fontes locais opcionais podem acrescentar o histórico do RTK e metadados de modelos do Codex quando estiverem disponíveis.

O amatoken executa em um container local e mantém o banco em um volume Docker. Os arquivos de sessão permanecem na máquina e são montados conforme as operações suportadas pela aplicação. O projeto oferece observabilidade pessoal e self-hosted, não um serviço hospedado de uso.

## Implementação e ciclo dos dados

O backend é escrito em Go 1.24+ e organizado em pacotes para ingestão, armazenamento, preços e API HTTP. Os logs de sessão do Claude Code e do Codex são processados localmente; o scanner acompanha offsets e evita duplicar registros de assistente pelo ID da mensagem. Notificações do sistema de arquivos aceleram as atualizações, enquanto uma reconciliação periódica recupera eventos que não foram observados. O SQLite usa um driver Go puro, sem exigir um serviço de banco separado.

A interface do navegador usa JavaScript sem framework, com Alpine.js e Chart.js. Os arquivos estáticos e as migrations são embutidos no executável Go, que é empacotado em uma imagem Docker. A API HTTP alimenta cards de resumo, séries temporais, detalhes de sessões, orçamentos e preços. O volume nomeado mantém uso normalizado, estado de importação, configurações e orçamentos disponíveis após reiniciar o container.

## Preços e integrações locais

Os preços são tratados separadamente da leitura das sessões. Um provedor OpenRouter atualiza os preços dos modelos; um registry aplica precedência entre fontes para preservar entradas manuais, atualizar dados remotos e oferecer preços iniciais offline. Um calculator resolve identificadores de modelos e aplica as tarifas correspondentes ao uso de tokens registrado.

A ingestão de sessões Codex, os metadados de modelos do Codex e o histórico de economia do RTK são opcionais. A ausência dessas fontes não impede o dashboard principal de funcionar. A aplicação roda na máquina do usuário e mantém a base de sessões no volume local do Docker; a sincronização externa de preços é a integração de rede usada pelo app.
