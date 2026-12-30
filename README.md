# dotfiles

## Fonts

- [JetBrains Mono](https://www.jetbrains.com/lp/mono/)

## Applications

```bash
# mise
# @see {@link https://starship.rs/}
curl -sS https://starship.rs/install.sh | sh

# starship
# @see {@link https://mise.jdx.dev/}
curl -fsSL https://mise.run | sh

# neovim
# @see {@link https://github.com/neovim/neovim/releases}
cd /tmp
curl -fLO https://github.com/neovim/neovim/releases/download/v0.13.0/nvim-linux-x86_64.tar.gz
tar -xzf nvim-linux-x86_64.tar.gz
mkdir -p ~/.local/opt
mv nvim-linux-x86_64 ~/.local/opt
ln -s ~/.local/opt/nvim-linux-x86_64/bin/nvim ~/.local/bin/nvim

# TypeScript
npm install -g prettier oxfmt pino-pretty

# Python
curl -LsSf https://astral.sh/uv/install.sh | sh
curl -LsSf https://astral.sh/ty/install.sh | sh
```
