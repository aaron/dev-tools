# Personal Development Tools

Environment setup and configuration files for Ruby on Rails development on macOS.

## Dotfiles

Add the following to ~/.zshrc:

```sh
# Load dev-tools zshrc
source "$HOME/git/dev-tools/dotfiles/.zshrc"
```

Symlink Dotfiles

- `~/.config/alacritty/alacritty.toml`
- `~/.config/nvim`
- `~/.config/rubocop/config.yml`
- `~/.config/zellij/config.kdl`
- `~/.gemrc`
- `~/.gitignore_global`

```sh
ln -s dotfiles/.file/path ~/.file/path
```

## Log rotation

Run `bin/setup-newsyslog` as your regular user to create or update the
newsyslog configurations. The script renders every `.conf` template in
`newsyslog/` with your home directory and username, validates it without
rotating logs, and uses `sudo` to install it under `/private/etc/newsyslog.d/`.
It leaves matching files alone and replaces changed files without prompting.
Run it again after updating the templates.

## Environment Setup

## Install Homebrew

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Install Rust

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Install Github CLI

```sh
brew install gh
```

### Install or Update AWS CLI

```sh
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```
