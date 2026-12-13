---
locale: pt
translationKey: context-manager
pathSlug: context-manager
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "ctx: Contextos de Engenharia Prontos para Usar"
description: "Um gerenciador local de contextos que prepara AWS, GitHub, variáveis de ambiente e VPN, com integração global para agentes no Codex e Claude."
seo_title: "Gerenciador de Contextos ctx | Lucas Bedatty"
seo_description: "Conheça o ctx, uma CLI e servidor MCP para gerenciar contextos de engenharia reutilizáveis com AWS, GitHub, variáveis de ambiente e VPN no Codex e Claude, em qualquer repositório."
technologies:
  - Go
  - JSON
  - Bash
  - Zsh
  - AWS CLI
  - GitHub CLI
  - Model Context Protocol
  - Integração com Shell
  - TUI
github_link: "https://github.com/Bedatty-Engineering/context-manger"
architecture_notes: "Uma CLI em Go 1.22+ lê contextos nomeados de um arquivo JSON local com permissões restritas. Um instalador one shot pode registrar MCPs no escopo do usuário e instruções globais para Codex e Claude, deixando o ctx disponível em todos os repositórios. Criar e editar contextos e executar comandos usam permissões MCP separadas. MCPs opcionais de awsp e ghp oferecem descoberta somente leitura de perfis e contas."
---

## Visão geral

O ctx reúne contas e configurações de um ambiente de engenharia em um contexto nomeado e reutilizável. Em vez de repetir os detalhes de setup a cada tarefa, desenvolvedores podem preparar um contexto uma vez e ativá-lo pelo terminal.

Um contexto pode selecionar um perfil AWS pelo awsp, escolher uma identidade GitHub pelo ghp, definir variáveis de ambiente e executar comandos opcionais para conectar ou desconectar uma VPN. A configuração fica em um arquivo JSON local e pode ser gerenciada pela interface guiada do terminal ou por um editor de código.

## 🧭 Fluxo do contexto

~~~mermaid
flowchart LR
  User["👩‍💻 Desenvolvedor"] --> CLI["🧩 CLI e TUI do ctx"]
  Agent["🤖 Codex ou Claude"] --> MCP["🔌 MCP no escopo do usuário"]
  Agent --> Providers["🔎 MCPs awsp e ghp"]
  CLI --> Config[("📄 Configuração local")]
  MCP -. "descobrir e planejar" .-> Config
  MCP -. "gerir com --allow-manage" .-> Config
  MCP -. "executar com --allow-exec" .-> CLI
  Providers -. "listar perfis e contas locais" .-> Agent
  Config --> AWS["☁️ Perfil AWS"]
  Config --> GitHub["🐙 Identidade GitHub"]
  Config --> Env["🔧 Ambiente e VPN"]
  AWS --> Session["🚀 Shell ou comando preparado"]
  GitHub --> Session
  Env --> Session
~~~

## Fluxos para pessoas e agentes

A CLI pode ativar um contexto no shell atual, executar um comando com suas configurações ou abrir um shell interativo. Ao trocar de contexto, as variáveis de ambiente do contexto anterior são substituídas; ao limpar a sessão, elas são removidas.

Execute o instalador one shot uma vez por máquina para registrar o ctx como MCP no escopo do usuário e instalar instruções globais para Codex e Claude. Depois de reiniciar o aplicativo do agente, a configuração vale para novas sessões em todos os repositórios. Os agentes podem detectar o repositório atual, descobrir contextos e, com `--allow-manage`, criar ou atualizar definições. A execução de comandos continua separada e exige `--allow-exec`.

## Configuração e operação

Instale e configure o acesso global do Codex/Claude em uma etapa no macOS ou Linux:

~~~sh
curl -fsSL https://raw.githubusercontent.com/Bedatty-Engineering/context-manger/main/scripts/install-release.sh | bash
~~~

O menu interativo permite criar, editar, selecionar e remover contextos. Os perfis AWS e as contas GitHub podem ser escolhidos pelo awsp e pelo ghp quando essas ferramentas estão instaladas; também é possível preencher os valores manualmente. Quando disponíveis, o setup registra seus MCPs independentes em modo somente leitura para que agentes listem perfis AWS e contas GitHub locais. Antes da ativação, o usuário pode revisar as ações com um plano.

O ctx foi pensado para trabalhar com ferramentas de linha de comando existentes, sem assumir o controle das credenciais. A autenticação AWS e GitHub continua sob responsabilidade da AWS CLI e do GitHub CLI; o ctx coordena quais configurações ficam ativas para cada tarefa.

## Implementação e limite do shell

O `ctx` é implementado em Go 1.22+ como CLI local com interface de terminal. As definições de contexto ficam em um arquivo JSON no diretório de configuração do usuário no sistema operacional. O comando `plan` permite revisar as configurações antes da execução; `exec` e `shell` iniciam processos filhos com o perfil AWS, a identidade GitHub, as variáveis de ambiente e os comandos opcionais de ciclo da VPN.

Um processo filho não consegue alterar seu shell pai. Por isso, mudanças na sessão atual usam uma pequena integração carregada pelo Bash ou Zsh. Ela delega a alteração solicitada à CLI e aplica as variáveis no shell já aberto. Para comandos filhos, o ctx limita as configurações àquele processo e preserva o ambiente pai.

## Interface para agentes e gestão de credenciais

O servidor MCP se comunica por stdio. Criar e atualizar contextos é habilitado com `--allow-manage`; remover um contexto exige um pedido explícito do usuário. A execução direta de comandos é exposta separadamente com `--allow-exec` e permanece desabilitada por padrão. As ferramentas de contexto não retornam valores de variáveis de ambiente. Os MCPs independentes de awsp e ghp oferecem descoberta de perfis e contas somente leitura.

A ferramenta coordena gestores de credenciais existentes em vez de armazenar credenciais de nuvem: a autenticação AWS continua com AWS CLI e `awsp`, e a do GitHub com GitHub CLI e `ghp`. Tokens selecionados são entregues ao comando filho quando necessário; o ctx não contata um serviço hospedado. Assim, as definições permanecem locais, e o operador continua responsável por proteger valores de ambiente e comandos de VPN salvos no arquivo.
