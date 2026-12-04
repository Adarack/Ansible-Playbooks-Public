# Oh My Zsh Ansible Role

Installs and configures [Oh My Zsh](https://ohmyz.sh/) - a delightful & open source framework for managing your zsh configuration.

## Requirements

- Zsh 5.8 or higher (installed automatically by this role)
- Git (installed automatically by this role)

## Role Variables

All variables are prefixed with `oh_my_zsh_` and have sensible defaults. See `defaults/main.yml` for the complete list.

### Installation Settings

```yaml
oh_my_zsh_user: "{{ ansible_user }}"           # User to install for
oh_my_zsh_install_dir: "~/.oh-my-zsh"         # Installation directory
oh_my_zsh_set_default_shell: true              # Set zsh as default shell
```

### Theme Configuration

```yaml
oh_my_zsh_theme: "robbyrussell"                # Theme name or "random"
oh_my_zsh_random_theme_candidates: []          # List of themes for random selection
```

### Plugins

```yaml
oh_my_zsh_plugins:
  - git
  - docker
  - ansible
  - sudo
  - command-not-found
```

### Update Settings

```yaml
oh_my_zsh_auto_update_mode: "auto"             # auto, reminder, or disabled
oh_my_zsh_update_frequency: 13                 # Update interval in days
```

### Completion & Behavior

```yaml
oh_my_zsh_case_sensitive: false                # Case-sensitive completion
oh_my_zsh_hyphen_insensitive: false            # Treat _ and - as interchangeable
oh_my_zsh_completion_waiting_dots: false       # Show dots while waiting
oh_my_zsh_enable_correction: false             # Command auto-correction
```

### Display Settings

```yaml
oh_my_zsh_disable_ls_colors: false             # Disable colors in ls
oh_my_zsh_disable_auto_title: false            # Disable auto terminal title
oh_my_zsh_disable_magic_functions: false       # Fix URL pasting issues
```

### Git & History

```yaml
oh_my_zsh_disable_untracked_files_dirty: false # Faster git status for large repos
oh_my_zsh_hist_stamps: ""                      # History timestamp format
```

### Starship Prompt

```yaml
oh_my_zsh_install_starship: false              # Install Starship prompt
oh_my_zsh_starship_install_method: "script"    # Installation method: script or package
oh_my_zsh_starship_deploy_config: true         # Deploy starship.toml configuration

# Starship Prompt Configuration
oh_my_zsh_starship_add_newline: true
oh_my_zsh_starship_command_timeout: 1000
oh_my_zsh_starship_format: "$os$username$hostname$kubernetes$directory$git_branch$git_status"

# Character symbols
oh_my_zsh_starship_success_symbol: ""
oh_my_zsh_starship_error_symbol: ""

# Module display settings
oh_my_zsh_starship_os_disabled: false
oh_my_zsh_starship_username_show_always: true
oh_my_zsh_starship_hostname_ssh_only: false
oh_my_zsh_starship_kubernetes_disabled: false

# Directory display
oh_my_zsh_starship_directory_truncation_length: 1
oh_my_zsh_starship_directory_home_symbol: "󰋜 ~"

# Git display
oh_my_zsh_starship_git_branch_symbol: " "
oh_my_zsh_starship_git_status_style: "bold green"

# Disabled modules (set to false to enable)
oh_my_zsh_starship_vagrant_disabled: true
oh_my_zsh_starship_docker_context_disabled: true
oh_my_zsh_starship_helm_disabled: true
oh_my_zsh_starship_python_disabled: true
oh_my_zsh_starship_nodejs_disabled: true
oh_my_zsh_starship_ruby_disabled: true
oh_my_zsh_starship_terraform_disabled: true
```

**Note**: Full Starship configuration requires Nerd Fonts for icons. See [Starship documentation](https://starship.rs/config/) for all available options.

### Nerd Fonts

```yaml
oh_my_zsh_install_nerd_fonts: false            # Install Nerd Fonts
oh_my_zsh_nerd_font_name: "FiraCode"           # Font name to install (without .zip)
oh_my_zsh_nerd_fonts_version: "v3.4.0"         # Nerd Fonts version
oh_my_zsh_fonts_dir: "~/.local/share/fonts"    # Font installation directory
```

**Popular Font Packs:**
- `FiraCode` - Fira Code with programming ligatures
- `JetBrainsMono` - JetBrains Mono font
- `Hack` - Hack typeface
- `Meslo` - Meslo LG font
- `RobotoMono` - Roboto Mono font
- `UbuntuMono` - Ubuntu Mono font
- `CascadiaCode` - Cascadia Code (Microsoft)
- `SourceCodePro` - Adobe Source Code Pro
- `DejaVuSansMono` - DejaVu Sans Mono
- `Inconsolata` - Inconsolata font

Browse all available fonts: https://github.com/ryanoasis/nerd-fonts/releases

### Custom Configuration

```yaml
oh_my_zsh_custom_dir: ""                       # Custom folder location

oh_my_zsh_custom_before: []                    # Lines added before sourcing OMZ
oh_my_zsh_custom_after: []                     # Lines added after sourcing OMZ
```

## Example Playbook

### Minimal Configuration

```yaml
- hosts: all
  roles:
    - role: oh_my_zsh
```

### Custom Configuration

```yaml
- hosts: all
  roles:
    - role: oh_my_zsh
      vars:
        oh_my_zsh_theme: "agnoster"
        oh_my_zsh_enable_correction: true
        oh_my_zsh_completion_waiting_dots: true
        oh_my_zsh_plugins:
          - git
          - ansible
          - ubuntu
          - kubectl
          - docker
```

### With Starship Prompt & Nerd Fonts

```yaml
- hosts: all
  roles:
    - role: oh_my_zsh
      vars:
        oh_my_zsh_theme: "robbyrussell"
        oh_my_zsh_enable_correction: true
        oh_my_zsh_completion_waiting_dots: true
        oh_my_zsh_plugins:
          - git
          - ansible
          - ubuntu
          - kubectl
          - asdf
        # Install Starship prompt
        oh_my_zsh_install_starship: true
        oh_my_zsh_starship_install_method: "script"
        # Install FiraCode Nerd Font
        oh_my_zsh_install_nerd_fonts: true
        oh_my_zsh_nerd_font_name: "FiraCode"
```

### Advanced Configuration with NVM & pnpm

```yaml
- hosts: all
  roles:
    - role: oh_my_zsh
      vars:
        oh_my_zsh_theme: "robbyrussell"
        oh_my_zsh_enable_correction: true
        oh_my_zsh_completion_waiting_dots: true
        oh_my_zsh_plugins:
          - git
          - ansible
          - ubuntu
          - kubectl
          - asdf
        # Install Starship and Nerd Fonts
        oh_my_zsh_install_starship: true
        oh_my_zsh_install_nerd_fonts: true
        # Add custom configuration
        oh_my_zsh_custom_after:
          - "# Load NVM"
          - 'export NVM_DIR="$HOME/.nvm"'
          - '[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"'
          - '[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"'
          - ""
          - "# pnpm"
          - 'export PNPM_HOME="$HOME/.local/share/pnpm"'
          - 'case ":$PATH:" in'
          - '  *":$PNPM_HOME:"*) ;;'
          - '  *) export PATH="$PNPM_HOME:$PATH" ;;'
          - 'esac'
```

## Group Variables Configuration

Add to `group_vars/all.yml`:

```yaml
# Enable Oh My Zsh role
role_enabled:
  ohmyzsh: true

# Oh My Zsh configuration
oh_my_zsh_theme: "robbyrussell"
oh_my_zsh_enable_correction: true
oh_my_zsh_completion_waiting_dots: true

oh_my_zsh_plugins:
  - git
  - docker
  - ansible
  - sudo
  - kubectl

# Starship prompt
oh_my_zsh_install_starship: true
oh_my_zsh_starship_install_method: "script"
oh_my_zsh_starship_deploy_config: true
oh_my_zsh_starship_format: "$os$username$hostname$kubernetes$directory$git_branch$git_status"

# Nerd Fonts (choose one)
oh_my_zsh_install_nerd_fonts: true
oh_my_zsh_nerd_font_name: "FiraCode"        # Options: FiraCode, JetBrainsMono, Hack,
oh_my_zsh_nerd_fonts_version: "v3.4.0"      # Meslo, RobotoMono, UbuntuMono, CascadiaCode,
                                             # SourceCodePro, DejaVuSansMono, Inconsolata
                                             # Full list: https://github.com/ryanoasis/nerd-fonts/releases

# Custom configuration
oh_my_zsh_custom_after:
  - "# Custom aliases"
  - "alias ll='ls -lah'"
  - "alias k='kubectl'"
```

## License

MIT

## Author

Ansible Automation
