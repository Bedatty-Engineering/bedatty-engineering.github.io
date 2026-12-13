---
locale: pt
translationKey: context-manager
pathSlug: context-manager
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "ctx: Contextos de Engenharia Prontos para Usar"
description: "Um gerenciador de contextos que prepara AWS, GitHub, variáveis de ambiente e configurações opcionais de VPN para desenvolvedores e agentes de IA."
seo_title: "Gerenciador de Contextos ctx | Lucas Bedatty"
seo_description: "Conheça o ctx, uma CLI para ativar contextos reutilizáveis com AWS, GitHub, variáveis de ambiente, VPN e fluxos para agentes de IA."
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
architecture_notes: "Uma CLI em Go 1.22+ lê contextos nomeados de um arquivo JSON local com permissões restritas. Adapters preparam configurações AWS via awsp e GitHub via ghp, aplicando-as somente a um comando ou shell filho. Uma integração pequena em Bash/Zsh é carregada quando o shell pai precisa ser alterado. O servidor MCP por stdio oferece descoberta e planejamento sem retornar valores de variáveis; executar comandos é uma opção separada."
---

## Visão geral

O ctx reúne contas e configurações de um ambiente de engenharia em um contexto nomeado e reutilizável. Em vez de repetir os detalhes de setup a cada tarefa, desenvolvedores podem preparar um contexto uma vez e ativá-lo pelo terminal.

Um contexto pode selecionar um perfil AWS pelo awsp, escolher uma identidade GitHub pelo ghp, definir variáveis de ambiente e executar comandos opcionais para conectar ou desconectar uma VPN. A configuração fica em um arquivo JSON local e pode ser gerenciada pela interface guiada do terminal ou por um editor de código.

## 🧭 Fluxo do contexto

~~~mermaid
flowchart LR
  User["👩‍💻 Desenvolvedor"] --> CLI["🧩 CLI e TUI do ctx"]
  Agent["🤖 Codex ou Claude"] --> MCP["🔌 Servidor MCP por stdio"]
  CLI --> Config[("📄 Configuração local")]
  MCP -. "descoberta e plano somente leitura" .-> Config
  MCP -. "execução apenas com --allow-exec" .-> CLI
  Config --> AWS["☁️ Perfil AWS"]
  Config --> GitHub["🐙 Identidade GitHub"]
  Config --> Env["🔧 Ambiente e VPN"]
  AWS --> Session["🚀 Shell ou comando preparado"]
  GitHub --> Session
  Env --> Session
~~~

## Fluxos para pessoas e agentes

A CLI pode ativar um contexto no shell atual, executar um comando com suas configurações ou abrir um shell interativo. Ao trocar de contexto, as variáveis de ambiente do contexto anterior são substituídas; ao limpar a sessão, elas são removidas.

Clientes MCP podem descobrir os contextos configurados. A execução é uma opção explícita, permitindo que um agente navegue pelos ambientes disponíveis sem receber automaticamente permissão para executar comandos.

## Configuração e operação

O menu interativo permite criar, editar, selecionar e remover contextos. Os perfis AWS e as contas GitHub podem ser escolhidos pelo awsp e pelo ghp quando essas ferramentas estão instaladas; também é possível preencher os valores manualmente. Antes da ativação, o usuário pode revisar as ações com um plano.

O ctx foi pensado para trabalhar com ferramentas de linha de comando existentes, sem assumir o controle das credenciais. A autenticação AWS e GitHub continua sob responsabilidade da AWS CLI e do GitHub CLI; o ctx coordena quais configurações ficam ativas para cada tarefa.

## Implementação e limite do shell

O `ctx` é implementado em Go 1.22+ como CLI local com interface de terminal. As definições de contexto ficam em um arquivo JSON no diretório de configuração do usuário no sistema operacional. O comando `plan` permite revisar as configurações antes da execução; `exec` e `shell` iniciam processos filhos com o perfil AWS, a identidade GitHub, as variáveis de ambiente e os comandos opcionais de ciclo da VPN.

Um processo filho não consegue alterar seu shell pai. Por isso, mudanças na sessão atual usam uma pequena integração carregada pelo Bash ou Zsh. Ela delega a alteração solicitada à CLI e aplica as variáveis no shell já aberto. Para comandos filhos, o ctx limita as configurações àquele processo e preserva o ambiente pai.

## Interface para agentes e gestão de credenciais

O servidor MCP se comunica por stdio. Por padrão, permite descoberta e planejamento somente de leitura e não retorna valores de variáveis de ambiente. A execução direta de comandos só é exposta quando o servidor é iniciado com `--allow-exec`, separando essa capacidade da descoberta de contextos.

A ferramenta coordena gestores de credenciais existentes em vez de armazenar credenciais de nuvem: a autenticação AWS continua com AWS CLI e `awsp`, e a do GitHub com GitHub CLI e `ghp`. Tokens selecionados são entregues ao comando filho quando necessário; o ctx não contata um serviço hospedado. Assim, as definições permanecem locais, e o operador continua responsável por proteger valores de ambiente e comandos de VPN salvos no arquivo.
