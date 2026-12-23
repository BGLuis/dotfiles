# ❄️ Dotfiles & Sistema Multi-OS (Arch Linux, macOS, Windows)

Gerenciamento unificado de configurações e provisionamento automatizado de pacotes pós-formatação para **Desktop** e **Notebook**, gerenciado via [chezmoi](https://www.chezmoi.io/).

---

## 🚀 Como restaurar após formatar

> ⚠️ **Antes de começar**: o Quickshell é clonado a partir de um repositório **privado** (`git@github.com:BGLuis/quickshell.git`). Garanta que sua chave SSH já esteja associada à sua conta do GitHub (ou rode `gh auth login`) **antes** do primeiro `chezmoi apply`, caso contrário o passo do Quickshell falhará com `Permission denied (publickey)`.

### 🐧 No Linux (Arch, Ubuntu, Debian) e 🍏 macOS
Abra o terminal e execute:
```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply BGLuis
```

### 🪟 No Windows (PowerShell)
Abra o PowerShell como Administrador ou usuário comum:
```powershell
& {irm 'https://get.chezmoi.io/ps1' | iex} ; chezmoi init --apply BGLuis
```

---

## 🖧 Servidores Headless (sem GUI)

O `chezmoi init` detecta automaticamente se a máquina **não tem monitor conectado** (checando `/sys/class/drm/*/status`) e se o `systemd` não está no `graphical.target`. Se for o caso, o tipo de dispositivo já vem pré-selecionado como `headless` — basta apertar **ENTER** na pergunta "Qual o tipo deste dispositivo?" para confirmar (ou escolher outro tipo manualmente se a detecção errar).

No modo `headless`:
- **Pulado por completo**: Hyprland, Hypridle, Hyprlock, Hyprpaper, Quickshell, Vicinae, Kitty, apps desktop (Discord, VS Code, Spotify, Bitwarden, Solaar, Dolphin) e o download de fontes de interface (Rubik/Material Symbols).
- **Instalado normalmente**: Git, Zsh (com todos os plugins do `znap`, `fzf`, `eza`, `lsd`, `zoxide` etc.), Starship, Btop, Lazygit, Tailscale, Nano — tudo que faz sentido usar via SSH.
- A pergunta sobre clonar o Quickshell nem é feita.

---

## 📋 Menu Interativo de Seleção de Pacotes

Ao rodar a instalação em um computador recém-formatado com **Arch Linux**, o script apresentará um menu interativo no terminal:

```text
==========================================================================
 📦 Menu Interativo de Pacotes - Arch Linux
==========================================================================
 Selecione os pacotes que deseja instalar nesta máquina:

   [ 1] [✓] [Oficial] git
   [ 2] [✓] [Oficial] kitty
   [ 3] [✓] [Oficial] hyprland
   [ 4] [✓] [Oficial] quickshell
   [ 5] [✓] [AUR    ] vicinae-bin
   [ 6] [✓] [AUR    ] bitwarden
   [ 7] [✓] [AUR    ] spotify-launcher
   ...
==========================================================================
 [ENTER]          - Confirmar e instalar os pacotes marcados [✓]
 [números]        - Digite os números para marcar/desmarcar (ex: 6 7)
 [t]              - Inverter tudo (marcar todos / desmarcar todos)
 [e]              - Abrir lista no editor (nano) para apagar manualmente
 [p]              - Pular instalação de pacotes (continuar só com dotfiles)
==========================================================================
```

### O que você pode fazer no menu:
- **Pressionar ENTER**: Instala todos os pacotes recomendados imediatamente.
- **Digitar números (ex: `6 7`)**: Desmarca os itens escolhidos (ex: remove Bitwarden e Spotify).
- **Digitar `e`**: Abre a lista no `nano` para você apagar as linhas que não quiser instalar.
- **Digitar `p`**: Pula a instalação de pacotes por completo.

---

## 📦 Estrutura de Pacotes por Sistema Operacional

Os pacotes são gerenciados centralmente no arquivo [`.chezmoidata/packages.yaml`](.chezmoidata/packages.yaml):

| Sistema | Gerenciador | Pacotes Instalados |
|---|---|---|
| **Todos os Sistemas** | Nativo do SO | Git, Starship, Bitwarden, Tailscale, Spotify, Discord, VS Code |
| **Linux (Geral)** | Apt / Pacman | Kitty, Nano |
| **Arch Linux** | Pacman + Yay (AUR) | Quickshell, Hyprland, Hypridle, Hyprlock, Vicinae, Btop, Lazygit, Grim/Slurp, Wayland tools, Fontes (`ttf-jetbrains-mono-nerd`, `ttf-material-symbols-variable`, `ttf-rubik-vf`) |
| **macOS** | Homebrew | Git, Starship, Nano, Btop, Lazygit, Kitty, Bitwarden, Tailscale, Spotify, Discord, VS Code, Fonte (`font-jetbrains-mono-nerd-font`) |
| **Windows** | Winget | Git, Starship, Bitwarden, Tailscale, Spotify, Discord, VS Code, Nano, Fonte (`JetBrains.JetBrainsMonoNF`) |

---

## 🔤 Gestão Automática de Fontes (Zero Configuração)

O repositório gerencia automaticamente as fontes necessárias para o terminal e a interface gráfica:

1. **JetBrains Mono Nerd Font**: Ícones e glifos do terminal ([Kitty](dot_config/kitty/kitty.conf)), prompt ([Starship](dot_config/starship.toml)), Lazygit e Zsh.
2. **Rubik**: Interface de status do [Quickshell](.chezmoiexternal.yaml.tmpl) e relógio do [Hyprlock](dot_config/hypr/hyprlock.conf).
3. **Material Symbols Rounded**: Ícones do sistema e widgets do Hyprlock/Quickshell.

### Como funciona o provisionamento:
* **Via Pacotes de Sistema**: Incluídos nas listas de pacotes (`pacman`, `yay`, `brew cask` e `winget`).
* **Fallback Automático de Usuário (`run_onchange_after_install-fonts.sh.tmpl`)**: Se você estiver em uma máquina sem `sudo` ou pular a instalação de pacotes no menu interativo, o script baixa automaticamente as fontes ausentes para `~/.local/share/fonts/` e atualiza o `fontconfig` via `fc-cache`. Nenhum ícone fica quebrado!

---

## 🖥️ Suporte Multi-Máquina (Desktop vs Notebook)

O chezmoi utiliza templates (`.tmpl`) para adaptar configurações de acordo com o tipo de computador:

| Configuração | Desktop | Notebook | Headless |
|---|---|---|---|
| **Monitores (`monitors.lua`)** | 3 telas (Odyssey G3 vertical, Super Frame 1440p, HDMI secundário) | Tela padrão `eDP-1` automática | N/A (todo `dot_config/hypr` é ignorado) |
| **Touchpad (`input.lua`)** | Scroll e gestos desabilitados | `natural_scroll = true` e `workspace_swipe = true` | N/A |
| **Launcher / Menu** | Vicinae (`vicinae toggle` e `vicinae dmenu`) | Vicinae (`vicinae toggle` e `vicinae dmenu`) | N/A |
| **Pacotes extras (Arch)** | Pacotes padrão | `brightnessctl` (controle de brilho de tela) | Somente pacotes `core` (sem GUI) |
| **Quickshell** | Clona repositório oficial (se habilitado) | Clona repositório oficial (se habilitado) | Nunca clonado |

---

## 🧹 Rotinas de Manutenção & Limpeza (`sys-clean` & `sys-update`)

O repositório inclui utilitários automáticos para manter o sistema limpo, rápido e atualizado:

### 1. `sys-clean` — Diagnóstico e Limpeza Inteligente
Disponível em `~/.local/bin/sys-clean` (ou via alias `clean` e `clean-scan`):
* **`clean-scan` / `sys-clean --scan`**: Diagnostica o espaço ocupado por caches sem apagar nada.
* **`sys-clean --system`**: Limpa cache do pacman (`paccache -rk2`), cache AUR do yay, logs do systemd e lixeira.
* **`sys-clean --dev`**: Limpa caches pesados de desenvolvimento (`~/.npm`, `~/.gradle`, `~/go/pkg/mod`, Cargo).
* **`sys-clean --docker`**: Limpa build cache, imagens órfãs e volumes não utilizados.
* **`sys-clean --ai-mcp`**: Limpa temporários antigos do Gemini (`~/.gemini/tmp`) e navegadores headless do Playwright/Puppeteer.
* **`sys-clean --builds [pasta]`**: Varre diretórios de compilação em qualquer profundidade (`target/`, `build/`, `dist/`, `bin/`, `node_modules/`, `.next/`, `.cxx/`...) e pergunta quais apagar. Só lista o que o git ignora ou o que está ao lado de um manifesto de projeto (`Cargo.toml`, `package.json`...); pastas com arquivos versionados nunca aparecem.
* **`sys-clean --stale-targets [pasta]`**: Remove `target/` de projetos Rust sem modificação há mais de 30 dias.
* **`sys-clean --all`**: Executa `--system`, `--dev`, `--docker`, `--ai-mcp` e `--stale-targets` (não inclui `--builds`).

As limpezas pedem confirmação; sem terminal interativo, são puladas. Combine com:
* **`-n` / `--dry-run`**: Mostra o que seria removido, sem apagar nada.
* **`-y` / `--yes`**: Confirma automaticamente.

### 2. `sys-update` — Atualizações Unificadas
Disponível em `~/.local/bin/sys-update` (ou via alias `update` e `update-check`):
* **`update-check` / `sys-update --check`**: Lista atualizações pendentes (pacman oficiais, AUR e flatpaks).
* **`update` / `sys-update`**: Executa a atualização completa do sistema e plugins.

### 3. Rotinas Automáticas (Systemd User Timers)
No Linux, o chezmoi configura timers periódicos que rodam em segundo plano de forma silenciosa e segura:
* **`sys-clean.timer`**: Executa a limpeza segura de caches toda segunda-feira às 12:00, incluindo `target/` de projetos Rust parados há mais de 30 dias. Como roda sem terminal, o chezmoi instala `/etc/sudoers.d/sys-clean`, que libera sem senha apenas os três comandos exatos usados pela rotina (`paccache -rk2`, `paccache -ruk0` e `journalctl --vacuum-time=2weeks`).
* **`sys-update-check.timer`**: Checa atualizações duas vezes na semana (seg/qui às 10:00) e envia notificação no desktop (`notify-send`) se houver pacotes novos.

#### ⚙️ Gerenciamento dos Timers (Ativar, Desativar e Status)

| Ação | Comando do `sys-clean` | Comando do `sys-update` |
|---|---|---|
| **Ativar** | `systemctl --user enable --now sys-clean.timer` | `systemctl --user enable --now sys-update-check.timer` |
| **Desativar** | `systemctl --user disable --now sys-clean.timer` | `systemctl --user disable --now sys-update-check.timer` |
| **Ver Status** | `systemctl --user status sys-clean.timer` | `systemctl --user status sys-update-check.timer` |
| **Rodar Agora** | `systemctl --user start sys-clean.service` | `systemctl --user start sys-update-check.service` |

> [!TIP]
> Para ver todas as rotinas ativas e a data da próxima execução no seu sistema:
> ```bash
> systemctl --user list-timers
> ```

---

## 🛠️ Comandos Úteis no Dia a Dia

Os arquivos deste repositório estão localizados em:
- `~/Documents/hand-on/dotfiles` (linkado para `~/.local/share/chezmoi`)

| Comando | Descrição |
|---|---|
| `chezmoi status` | Mostra quais arquivos locais estão diferentes do repositório |
| `chezmoi diff` | Mostra o diff linha por linha das alterações |
| `chezmoi apply` | Aplica as configurações do repositório no seu sistema (`~`) |
| `chezmoi add ~/.config/<app>` | Adiciona uma nova pasta ou arquivo aos dotfiles |
| `chezmoi cd` | Entra diretamente na pasta dos dotfiles no terminal |

### Para enviar alterações para o GitHub:
```bash
cd ~/Documents/hand-on/dotfiles
git add .
git commit -m "feat: atualiza configuracao"
git push origin main
```
