---
locale: pt
translationKey: infra-cloudflare
pathSlug: infra-cloudflare
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "infra-cloudflare: Infraestrutura Cloudflare como Código"
description: "Módulos Terraform e stacks independentes para hosting, DNS e infraestrutura de deploy na Cloudflare."
seo_title: "infra-cloudflare | Infraestrutura Terraform para Cloudflare | Lucas Bedatty"
seo_description: "Veja como o infra-cloudflare organiza infraestrutura Cloudflare com módulos reutilizáveis, estado Terraform isolado e CI por stack."
technologies:
  - Terraform
  - HCL
  - Cloudflare
  - GitHub Actions
  - Terraform Cloud
  - Infraestrutura como Código
github_link: "https://github.com/Bedatty-Engineering/infra-cloudflare"
architecture_notes: "Módulos Terraform definem recursos Cloudflare reutilizáveis, enquanto cada site ou ambiente é uma raiz independente em stacks/ com provider, variáveis, backend Terraform Cloud e estado próprios. O Makefile oferece a interface local suportada. O GitHub Actions mapeia caminhos alterados para ambientes específicos de cada stack e executa planos em paralelo; merges em main aplicam as stacks correspondentes. Estado e credenciais isolados mantêm cada deploy no escopo da stack."
---

## Visão geral

O infra-cloudflare gerencia hosting, DNS e infraestrutura de deploy na Cloudflare com Terraform. Módulos compartilhados fornecem blocos reutilizáveis, enquanto stacks independentes definem a infraestrutura de cada site ou ambiente.

## 🧭 Fluxo das stacks

~~~mermaid
flowchart LR
  Modules["🧱 Módulos Terraform compartilhados"] --> Stacks["📦 Stacks independentes"]
  Stacks --> State["🗃️ Estado isolado"]
  PR["🔎 Pull request"] --> Plan["🧮 Plano das stacks afetadas"]
  Main["🚀 Merge em main"] --> Apply["☁️ Aplicar infraestrutura"]
  Plan --> Apply
~~~

## Isolamento e entrega

Cada stack tem sua própria raiz Terraform e seu próprio estado, limitando o impacto de mudanças entre sites. O Makefile oferece a interface padrão para operações locais com Terraform.

O GitHub Actions planeja apenas as stacks afetadas por uma pull request. Mudanças em módulos compartilhados executam planos para todas as stacks; alterações aprovadas e mergeadas em main são aplicadas pelo workflow do repositório.

## Organização Terraform e modelo de estado

A configuração é escrita em Terraform HCL e separa definições de recursos reutilizáveis das raízes implantáveis. O código em `modules/` fornece blocos como DNS e Workers; cada módulo é consumido por uma ou mais stacks e não é aplicado diretamente. Cada diretório em `stacks/` é uma raiz Terraform para um site ou ambiente lógico, com configuração própria de provider, variáveis de entrada, backend e estado remoto no Terraform Cloud.

Essa separação cria limites independentes de plano e estado para cada site. Uma alteração em uma stack não modifica automaticamente o estado de outra, enquanto uma mudança em módulo compartilhado aciona validação dos consumidores. O Makefile encapsula comandos comuns de init, validate, plan, apply, formatação e outputs para que operações locais usem a mesma interface por stack que o CI.

## Da pull request ao deploy

O GitHub Actions detecta os caminhos alterados na pull request e seleciona os jobs das stacks afetadas. Uma alteração em uma stack executa apenas aquela stack; uma mudança em módulo compartilhado se expande para a matriz completa. Os planos rodam em paralelo e usam credenciais do GitHub Environment correspondente, enquanto o Terraform Cloud armazena os estados remotos. Após o merge em `main`, os jobs apply correspondentes atualizam os recursos Cloudflare. Tokens, identificadores de conta e zona e domínios são fornecidos como secrets e variáveis por ambiente, sem serem gravados nos arquivos Terraform.
