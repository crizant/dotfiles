# dotfiles

Personal config for fish and Starship, linked into the home directory with [GNU Stow](https://www.gnu.org/software/stow/). `dot-config` becomes `~/.config`. `Brewfile` becomes `~/Brewfile`.

Run Stow from `~/dotfiles`. Its target is the parent directory.

## New machine

### 1. Install Homebrew

[Homebrew](https://brew.sh) installs the packages in `Brewfile`. In Terminal:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

The installer adds `/opt/homebrew/bin` to `/etc/paths.d/homebrew`. Open a new terminal if `brew` is not found.

### 2. Clone this repo

```sh
git clone https://github.com/crizant/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

Repo: <https://github.com/crizant/dotfiles>

### 3. Install the Brewfile

```sh
brew bundle --file Brewfile
```

Language versions managed by mise are not in this repo. On a new machine, install them with [`mise use`](https://mise.jdx.dev/cli/use.html) or from a project's `mise.toml`.

### 4. Link the config

```sh
stow .
```

### 5. Install fish plugins

```sh
fish -c "fisher update"
```

This reads `dot-config/fish/fish_plugins` and installs [plugin-git](https://github.com/jhillyerd/plugin-git).

### 6. Make fish the login shell

```sh
./setup-fish-shell
```

The script adds the fish binary to `/etc/shells` when it is missing (that step uses `sudo`), then runs `chsh`. To point at a specific binary:

```sh
FISH_PATH=/opt/homebrew/bin/fish ./setup-fish-shell
```

Open a new terminal afterward.

### 7. Sign in to GitHub

```sh
gh auth login
```

Docs: <https://cli.github.com/manual/gh_auth_login>

In the terminal's font settings, choose **FiraCode Nerd Font** so the Starship icons render.
