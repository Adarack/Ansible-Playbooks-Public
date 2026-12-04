# Node.js Role

Multi-platform Ansible role for installing Node.js and configuring npm for sudo-free global package installation.

## Description

This role installs Node.js and npm on Debian, Ubuntu, RHEL, CentOS, Fedora, and Arch Linux systems. It configures npm to allow users to install global packages without requiring sudo privileges by setting up a user-specific global package directory.

## Features

- **Multi-distribution support**: Debian/Ubuntu (apt), RHEL/CentOS/Fedora (dnf/yum), Arch Linux (pacman)
- **Multi-architecture support**: x86_64, aarch64 (ARM64), armv7l (ARM32)
- **Sudo-free npm**: Configures npm prefix to allow global package installation without sudo
- **User-specific configuration**: Automatically configures specified users with npm global directory
- **Shell integration**: Adds npm bin directory to PATH in .bashrc and .zshrc (if present)
- **ansible-lint compliant**: Passes production-level linting standards

## Requirements

- Ansible 2.9 or higher
- Target system with package manager (apt, dnf/yum, or pacman)
- Users must exist on the system before running this role

## Role Variables

All variables are defined in `defaults/main.yml` and can be overridden in `group_vars/all.yml`:

### Core Configuration

```yaml
# Node.js version to install
nodejs_version: "lts"  # Options: "lts", "current", or specific version like "20.x"

# NPM global package installation directory (per-user, no sudo required)
nodejs_npm_global_path: "~/.npm-global"

# Configure npm to use the global path (prevents sudo requirement)
nodejs_configure_npm_prefix: true

# Users to configure npm for
nodejs_users:
  - "{{ ansible_user }}"
  - "pi"
  - "jason"
```

### Distribution-Specific Packages

```yaml
nodejs_debian_packages:
  - nodejs
  - npm

nodejs_redhat_packages:
  - nodejs
  - npm

nodejs_arch_packages:
  - nodejs
  - npm
```

## Centralized Configuration

Add to `group_vars/all.yml`:

```yaml
# Node.js Configuration
nodejs_version: "lts"
nodejs_npm_global_path: "~/.npm-global"
nodejs_configure_npm_prefix: true
nodejs_users:
  - "{{ ansible_user }}"
  - "pi"
  - "jason"
```

## Usage

### Enable in main.yml

The role is already integrated into the main playbook:

```yaml
- name: Install Node.js and configure npm
  ansible.builtin.import_role:
    name: nodejs
  when: role_enabled.nodejs | default(true)
```

### Enable/Disable the Role

In `group_vars/all.yml`:

```yaml
role_enabled:
  nodejs: true  # Set to false to disable
```

### Run the Playbook

```bash
# Run complete playbook (includes nodejs role)
ansible-playbook -i inventory/hosts.yml main.yml

# Run only nodejs role
ansible-playbook -i inventory/hosts.yml main.yml --tags nodejs

# Check mode (dry run)
ansible-playbook -i inventory/hosts.yml main.yml --check
```

## What This Role Does

1. **Installs Node.js and npm** using the distribution's package manager
2. **Creates user-specific npm global directory** at `~/.npm-global` for each configured user
3. **Configures npm prefix** to use the user-specific directory
4. **Creates .npmrc configuration** with custom prefix and cache settings
5. **Updates shell PATH** by adding npm bin directory to `.bashrc` and `.zshrc`
6. **Verifies installation** by checking Node.js and npm versions

## Post-Installation

After the role runs, users can:

### Install Global Packages Without Sudo

```bash
# Reload shell configuration
source ~/.bashrc  # or source ~/.zshrc

# Install global packages without sudo
npm install -g typescript
npm install -g eslint
npm install -g @angular/cli

# Verify installation
which tsc  # Should show ~/.npm-global/bin/tsc
```

### Configuration Files Created

- `~/.npmrc` - NPM configuration with custom prefix
- `~/.npm-global/` - Global package directory
- `~/.npm-global/bin/` - Global binary executables
- `~/.bashrc` - Updated with PATH export
- `~/.zshrc` - Updated with PATH export (if exists)

## Platform Support

### Tested Distributions

- Debian 11, 12
- Ubuntu 20.04, 22.04, 24.04
- Raspbian (Raspberry Pi OS)
- RHEL/CentOS 8, 9
- Fedora 38+
- Arch Linux

### Architectures

- x86_64 (Intel/AMD 64-bit)
- aarch64 (ARM 64-bit - Raspberry Pi 4, ARM servers)
- armv7l (ARM 32-bit - Raspberry Pi 3 and older)

## Example Inventory Configuration

```yaml
all:
  children:
    debian_based:
      children:
        raspberry_pi:
          hosts:
            10.10.2.220:
              ansible_user: pi

    development_servers:
      hosts:
        10.10.2.100:
          ansible_user: developer
```

## Troubleshooting

### npm still requires sudo

If npm still requires sudo after running the role:

```bash
# Reload shell
source ~/.bashrc

# Verify npm prefix
npm config get prefix
# Should output: /home/username/.npm-global

# Check PATH
echo $PATH | grep npm-global
# Should include ~/.npm-global/bin
```

### Global packages not found

If globally installed packages aren't found:

```bash
# Verify PATH is updated
echo $PATH

# Manually add to current session
export PATH="$HOME/.npm-global/bin:$PATH"

# Make permanent (already done by role)
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### User doesn't exist

The role will skip configuration for users that don't exist on the target system. Ensure users are created before running this role (use the `users` role first).

## Dependencies

None. This role is self-contained.

## License

MIT

## Author

jason
