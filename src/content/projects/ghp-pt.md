---
locale: pt
translationKey: ghp
pathSlug: ghp
published_at: "2026-10-22"
updated_at: "2026-12-13"
title: "ghp: Gerenciador de Contas do GitHub CLI"
description: "Uma CLI multiplataforma em Go para alternar contas do GitHub CLI, gerenciar autenticação e criar chaves SSH para assinatura de commits."
seo_title: "GHP: Gerenciador de Contas GitHub CLI | Lucas Bedatty"
seo_description: "Gerencie contas, autenticação e chaves SSH com o ghp, ferramenta Go multiplataforma com suporte a GitHub Enterprise e MCP."
technologies:
  - Go 1.22+
  - GitHub CLI
  - fzf
  - SSH
  - Ed25519
  - GitHub Enterprise
  - Model Context Protocol
  - Bash
  - Zsh
  - PowerShell
github_link: "https://github.com/Bedatty-Engineering/ghp"
architecture_notes: "Uma CLI em Go 1.22+ gerencia identidades já autenticadas no GitHub CLI e delega ao gh o estado de login e armazenamento de tokens. Binários multiplataforma usam wrappers finos Bash/Zsh ou PowerShell para integração com o shell; GH_HOST seleciona GitHub Enterprise. O servidor MCP por stdio informa contas e autenticação sem tokens e oculta a troca de conta por padrão. O instalador registra o MCP no escopo do usuário para Codex e Claude Code quando algum deles está instalado, deixando-o disponível em todos os repositórios e sessões. A configuração de assinatura SSH verifica a identidade selecionada e mantém chaves privadas Ed25519 na máquina."
---

## Visão geral

`ghp` é um gerenciador de contas em Go para o [GitHub CLI](https://cli.github.com/). Ele alterna entre contas já autenticadas pelo `gh`, inicia ou encerra sessões de login e cria ou reutiliza uma chave SSH para assinatura de commits. Binários de release atendem macOS, Linux e Windows; wrappers Bash, Zsh e PowerShell facilitam o uso no shell ativo.

## Pré-requisitos

Os binários de release funcionam em macOS, Linux e Windows para amd64 e arm64. O GitHub CLI é obrigatório e as contas precisam ser autenticadas com `gh auth login` antes da troca. `fzf` só é necessário para o menu interativo e `ssh-keygen` para configurar chaves de assinatura. Go 1.22+ é necessário para compilar o código. Há wrappers Bash/Zsh em macOS/Linux e PowerShell no Windows.

## Instalação

Instale a versão mais recente usando o instalador one-shot do projeto:

```sh
curl -fsSL https://raw.githubusercontent.com/Bedatty-Engineering/ghp/main/scripts/install.sh | bash
```

O instalador configura o arquivo de inicialização do shell e registra o MCP no
escopo do usuário quando Codex ou Claude Code já está instalado. No Windows,
ele também configura `PATH`, o perfil PowerShell e o MCP se esses clients
estiverem presentes.

Por padrão, o instalador copia `ghp` para `~/.local/bin`. Verifique se esse diretório está no `PATH`. Para usar outro diretório, defina `GHP_INSTALL_DIR`:

```sh
curl -fsSL https://raw.githubusercontent.com/Bedatty-Engineering/ghp/main/scripts/install.sh | GHP_INSTALL_DIR="$HOME/bin" bash
```

Também é possível clonar o repositório e executar `./scripts/install.sh`, passando opcionalmente o diretório de destino. O executável pode ser usado diretamente do checkout com `./ghp`.

No Windows, execute `irm https://raw.githubusercontent.com/Bedatty-Engineering/ghp/main/scripts/install.ps1 | iex`. O instalador verifica o checksum, configura `PATH` e o perfil PowerShell, e registra o MCP se Codex ou Claude Code estiver instalado. Há arquivos de release para macOS, Linux e Windows em amd64 e arm64. Para compilar com Go 1.22+, use `make build` em macOS/Linux ou `go build` para Windows.

## Uso

Execute `ghp` para abrir o menu interativo de contas ou use um comando diretamente:

```sh
ghp                          # Abrir o menu interativo
ghp use minha-conta          # Alternar para uma conta
ghp list                     # Listar contas autenticadas
ghp status                   # Mostrar conta ativa e status de autenticação
ghp login                    # Autenticar outra conta
ghp logout [conta]           # Sair (usa a conta ativa por padrão)
ghp signing-key [conta]     # Criar ou reutilizar chave de assinatura SSH
ghp mcp                      # Iniciar o servidor MCP somente para leitura
ghp agent setup              # Configurar Codex/Claude globalmente para este usuário
ghp agent remove             # Remover a configuração gerenciada do agent
ghp help                     # Mostrar a ajuda dos comandos
```

Para usar o GitHub Enterprise, defina `GH_HOST` para um comando ou exporte a variável durante a sessão do shell. O host padrão é `github.com`:

```sh
GH_HOST=github.example.com ghp status
export GH_HOST=github.example.com
```

## Assinatura de commits com SSH

`ghp signing-key [conta]` verifica a identidade GitHub selecionada, cria uma chave Ed25519 em `~/.ssh` ou atualiza o comentário de uma chave gerada anteriormente para aquele host e conta, e então mostra instruções específicas de sistema para adicionar a chave pública ao GitHub como **Signing Key**. O comando não envia a chave. A chave privada permanece na máquina local e deve ser mantida em sigilo.

## Interface para agentes

`ghp mcp` oferece `ghp.accounts.list` e `ghp.account.status` por stdio. Ele informa nomes de usuário e estado de autenticação para o host selecionado e nunca retorna tokens. Execute `ghp agent setup` uma vez para registrar o MCP globalmente para o usuário atual; o instalador faz isso quando Codex ou Claude Code já está instalado. A troca de conta fica oculta por padrão porque altera a identidade ativa do GitHub CLI. `ghp agent remove` remove o registro e as instruções gerenciadas.

## Atualização e privacidade

O repositório inclui scripts de atualização e desinstalação para os sistemas suportados. Os arquivos de release têm checksums e os atualizadores específicos de cada plataforma verificam o arquivo antes de substituir o executável e o wrapper de shell. A autenticação fica no GitHub CLI; o `ghp` não armazena tokens, e as chaves de assinatura geradas permanecem na máquina local.
