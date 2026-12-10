# Repository guide

## Project shape

This repository collects macOS environment setup scripts, standalone command-line utilities, and dotfiles for Ruby/Rails development. `README.md` documents the environment and dotfile setup; executable scripts live in `bin/`, while files under `dotfiles/` are the source configurations intended for use in the home directory.

The shared `dotfiles/.zshrc` adds this repository's `bin/` directory to `PATH` based on the location of the sourced file. Setup scripts in `bin/` install tools or configure macOS and Git; the other scripts perform focused Git, AWS, GPX, or image/PDF tasks. They are separate utilities, not a single application with a shared runtime.

The Neovim config in `dotfiles/.config/nvim/` starts from LazyVim. `init.lua` loads `lua/config/lazy.lua`, which imports LazyVim and the custom plugin specs under `lua/plugins/`. Put Neovim defaults and keymaps in `lua/config/`, plugin overrides in separate files under `lua/plugins/`, and preserve `lazy-lock.json` as the plugin version lock.

## Build, test, and lint

There are no repository-wide build, test, or lint commands, and no test suite or single-test runner is configured. The Ruby formatter is configured through `dotfiles/.config/rubocop/config.yml`; Neovim's Conform config uses RuboCop for Ruby and `htmlbeautifier` for ERB when those tools are available in the consuming project.

For the standalone PDF utility, run `bin/images-to-pdf` from a directory of numbered PNG files; it requires the `prawn` and `mini_magick` gems and ImageMagick. `bin/gpxreduce <file.gpx>` writes a simplified GPX file and requires `gpsbabel`.

## Repository conventions

- Keep shell utilities self-contained and use their declared shebang/interpreter. Utilities that take required arguments generally print usage or an error to stderr and exit nonzero when input is missing or invalid.
- Ruby style is configured for double-quoted string literals in `dotfiles/.config/rubocop/config.yml`.
- Neovim Lua uses two-space indentation and a 120-column width (`dotfiles/.config/nvim/stylua.toml`); plugin customizations follow Lazy.nvim's returned plugin-spec table format.
- The shell configuration expects Zsh and initializes tools such as `rbenv` and `zoxide`; macOS setup scripts may invoke Homebrew, AppleScript, and `defaults`.
