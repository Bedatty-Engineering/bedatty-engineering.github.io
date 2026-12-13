---
locale: pt
translationKey: awsp
pathSlug: awsp
published_at: "2026-10-22"
updated_at: "2026-12-12"
title: "awsp: Seletor de Perfis da AWS CLI"
description: "Uma CLI multiplataforma em Go para alternar perfis AWS, gerenciar sessões SSO, verificar credenciais e aplicar regiões ao shell atual."
seo_title: "AWSP: Seletor de Perfis AWS CLI | Lucas Bedatty"
seo_description: "Alterne perfis AWS, verifique autenticação e gerencie sessões do AWS IAM Identity Center com o awsp, uma CLI Go multiplataforma com suporte MCP."
technologies:
  - Go 1.22+
  - AWS CLI v2
  - AWS IAM Identity Center (SSO)
  - fzf
  - Model Context Protocol
  - Bash
  - Zsh
  - PowerShell
  - Integração com Shell
github_link: "https://github.com/Bedatty-Engineering/awsp"
architecture_notes: "Uma CLI em Go 1.22+ lê perfis existentes da AWS CLI e delega operações de credenciais e SSO à AWS CLI v2. Ela verifica autenticação com AWS STS e devolve mudanças de shell para wrappers finos em Bash, Zsh ou PowerShell, que aplicam perfil e região à sessão atual. O servidor MCP por stdio oferece descoberta de perfis somente para leitura por padrão; login SSO só fica disponível com uma opção explícita."
---

## Visão geral

`awsp` é uma ferramenta de linha de comando em Go para trabalhar com perfis configurados da AWS CLI. É possível escolher um perfil com `fzf` ou pelo nome, verificar a autenticação e iniciar ou encerrar sessões do AWS IAM Identity Center (SSO). Releases pré-compiladas atendem macOS, Linux e Windows; wrappers de shell conectam o executável Go à sessão Bash, Zsh ou PowerShell ativa.

## Integração com o shell

Um processo filho não pode alterar o ambiente do shell que o iniciou. O `awsp` resolve isso com wrappers pequenos em torno do executável Go. Bash e Zsh usam uma função carregada no shell, enquanto o Windows usa um wrapper PowerShell. O wrapper aplica as mudanças devolvidas pela CLI, permitindo que seleção de perfil, `awsp use`, `awsp clear` e logout atualizem `AWS_PROFILE`, `AWS_REGION` e `AWS_DEFAULT_REGION` no terminal atual.

A região configurada no perfil é exportada para as duas variáveis. Se o perfil não tiver uma região, ambas são limpas para evitar que permaneça a região de um perfil anterior.

## Perfis e autenticação

A ferramenta lê as configurações e credenciais existentes da AWS CLI. Ela não cria nem edita arquivos de credenciais. Os perfis podem ser configurados pela própria AWS CLI ou por ferramentas de gerenciamento de configuração já utilizadas.

O status de autenticação é verificado pelo AWS STS. Quando um perfil selecionado usa SSO e a sessão está ausente ou expirada, o `awsp` inicia `aws sso login` para esse perfil. Também é possível iniciar o login SSO explicitamente ou encerrar todas as sessões SSO.

## Pré-requisitos

A CLI é escrita em Go 1.22+ e os binários de release estão disponíveis para macOS, Linux e Windows em amd64 e arm64. AWS CLI v2 é necessária para comandos de perfil e SSO. O seletor interativo usa [`fzf`](https://github.com/junegunn/fzf), mas comandos diretos não dependem dele. A integração Bash/Zsh funciona em macOS e Linux; a integração PowerShell funciona no Windows.

## Instalação

Instale a versão mais recente usando o instalador do projeto:

```sh
curl -fsSL https://raw.githubusercontent.com/Bedatty-Engineering/awsp/main/scripts/install.sh | bash
```

Por padrão, o comando é instalado em `~/.local/bin` e a integração com o shell em `~/.local/share/awsp`. Verifique se `~/.local/bin` está no `PATH` e adicione esta linha ao `~/.zshrc` ou `~/.bashrc`:

```sh
source "$HOME/.local/share/awsp/awsp.sh"
```

Reinicie o shell ou carregue o arquivo uma vez para ativar a integração. O instalador também aceita diretórios personalizados pelas variáveis `AWSP_INSTALL_DIR` e `AWSP_DATA_DIR`. Como alternativa, clone o repositório e execute `./scripts/install.sh` dentro dele. No Windows, baixe o ZIP da release correspondente, adicione o diretório ao `PATH` e carregue o wrapper PowerShell daquela versão. Para compilar a partir do código, instale Go e execute `make build`.

## Uso

Com a integração ativada, execute `awsp` para abrir o seletor interativo do `fzf`. Escolha um perfil para aplicá-lo ao terminal atual. Também é possível usar estes comandos diretamente:

```sh
awsp                    # Escolher um perfil com fzf
awsp use meu-perfil     # Alternar para um perfil
awsp list               # Listar perfis configurados
awsp status             # Mostrar perfil e status de autenticação STS
awsp login [perfil]     # Iniciar login SSO (usa AWS_PROFILE por padrão)
awsp logout             # Encerrar todas as sessões SSO
awsp clear              # Limpar variáveis de perfil e região
awsp mcp                # Iniciar o servidor MCP somente para leitura
awsp help               # Mostrar a ajuda dos comandos
```

Sem a integração com o shell, avalie a saída do comando para aplicar as mudanças ao shell atual:

```sh
eval "$(awsp use meu-perfil)"
eval "$(awsp)"  # Seleção interativa
```

O projeto inclui scripts de atualização e desinstalação; o atualizador das releases verifica checksums antes de substituir binários e integrações de shell. Se você adicionou a linha `source` ao arquivo de inicialização, remova-a ao desinstalar.

## Interface para agentes e decisões de projeto

`awsp mcp` expõe descoberta de perfis, estado de autenticação e dados de preparação por stdio. A interface retorna nomes de perfis, regiões, configuração SSO, estado de autenticação e valores de ambiente não secretos, mas não altera o ambiente do cliente MCP. Login SSO é opt-in com `--allow-auth`, pois modifica o cache AWS local e pode abrir um navegador.

O executável Go oferece uma implementação comum entre sistemas; wrappers finos de shell contornam o limite de ambiente que um processo independente não atravessa. O `awsp` deixa perfis e credenciais sob gestão da AWS CLI v2 e não cria nem edita arquivos de credenciais.
