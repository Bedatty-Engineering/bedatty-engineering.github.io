---
locale: pt
translationKey: in-cash-out
pathSlug: in-cash-out
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "in-cash-out: Base Local para App de Finanças Domésticas"
description: "Uma base de desenvolvimento local para um app de finanças domésticas, com interface web, autenticação, PostgreSQL, worker, migrations e dados de exemplo."
seo_title: "in-cash-out | Base de App de Finanças Domésticas | Lucas Bedatty"
seo_description: "Conheça a base local do app in-cash-out e sua stack Docker Compose para web, autenticação, PostgreSQL, migrations e testes."
technologies:
  - Next.js 16
  - React 19
  - TypeScript 5
  - Node.js 22
  - PostgreSQL
  - GoTrue
  - Docker Compose
  - SQL
  - Playwright
github_link: "https://github.com/Bedatty-Engineering/in-cash-out"
architecture_notes: "Um monorepo TypeScript com npm workspaces separa o app web Next.js 16/React 19, um worker Node.js, contratos compartilhados, lógica de domínio e acesso ao PostgreSQL. GoTrue cuida da autenticação e o PostgreSQL é o sistema de registro, atualizado por migrations SQL ordenadas e seeds repetíveis. O Docker Compose coordena saúde e dependências de inicialização, com Mailpit capturando e-mails locais. Testes de navegador e smoke tests executam na mesma rede. O ambiente versionado é para desenvolvimento local, não hosting de produção."
---

## Visão geral

O in-cash-out é a base local de desenvolvimento de uma aplicação de finanças domésticas. Sua stack Compose inicia em conjunto a aplicação web, o serviço de autenticação, o banco PostgreSQL, o worker, a caixa de entrada Mailpit, as migrations e identidades de exemplo.

## 🧭 Stack local

~~~mermaid
flowchart LR
  User["👨‍👩‍👧 Pessoas da casa"] --> Web["🖥️ App Next.js"]
  Web --> Auth["🔐 GoTrue"]
  Web --> DB[("🐘 PostgreSQL")]
  Worker["⚙️ Worker"] --> DB
  Migrations["🧱 Migrations versionadas"] --> DB
  Seed["🌱 Dados de exemplo"] --> DB
  Tests["🧪 Testes de navegador e smoke"] --> Web
  Tests --> Auth
  Tests --> Worker
~~~

## Desenvolvimento e verificação

As migrations são aplicadas em ordem e registram checksums antes da inicialização dos serviços dependentes. O job de seed cria dados repetíveis para famílias e finanças. Fluxos de navegador com Playwright verificam compartilhamento e isolamento entre domicílios; health checks cobrem a aplicação web, o worker e a autenticação.

A configuração versionada é explicitamente local. Ela não prepara hosting de produção, Kubernetes ou envio de e-mail externo, servindo como base para desenvolver e validar a stack da aplicação em uma máquina de trabalho.

## Arquitetura da aplicação

O repositório é um monorepo com npm workspaces e TypeScript no app web, worker, contratos compartilhados, pacote de domínio, pacote de banco e ferramentas de testes de navegador. A aplicação web usa Next.js 16 e React 19 em Node.js 22. O worker é um processo Node.js separado para tarefas em segundo plano e health checks. Pacotes compartilhados mantêm contratos de requisição/resposta e regras financeiras fora da interface; o pacote de banco concentra acesso ao PostgreSQL, migrations SQL e seeds.

O PostgreSQL é o armazenamento persistente. Migrations versionadas rodam em um serviço dedicado do Compose antes dos serviços dependentes, e o job de seed cria dados determinísticos de domicílios e finanças. GoTrue oferece autenticação; nesta stack local, e-mails de recuperação são encaminhados ao Mailpit, não a um provedor real. O Docker Compose fornece descoberta de serviços, health checks, persistência do banco e ordem de dependências para desenvolvimento e integração.

## Domínio e limites de validação

A aplicação modela usuários e registros financeiros isolados por domicílio, incluindo contas, categorias, transações, itens recorrentes, parcelamentos e os fluxos documentados de orçamento, vault, empréstimos e dashboard. Contratos compartilhados definem as fronteiras entre web e worker, enquanto o pacote de domínio concentra cálculos e regras reutilizáveis. Mudanças no banco entram por migrations SQL ordenadas, sem criação de schema em tempo de execução.

O fluxo de navegador usa logins isolados para verificar que registros são compartilhados dentro do mesmo domicílio e ficam invisíveis para outro. Smoke checks do Compose exercitam os endpoints de saúde da aplicação web, do worker e da autenticação; testes unitários e de integração com o banco cobrem o comportamento dos pacotes. Essas validações usam a stack local. Hosting de produção, infraestrutura e envio externo de e-mail continuam fora do escopo atual.
