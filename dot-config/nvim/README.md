# Nvim 

## Language Servers

```bash
# Create the directory for lsp configs.
mkdir -p lsp

cd lsp

# Go
# @see {@link https://github.com/neovim/nvim-lspconfig/blob/master/lsp/gopls.lua}
curl -fLO https://raw.githubusercontent.com/neovim/nvim-lspconfig/refs/heads/master/lsp/gopls.lua

# Install the language server.
# @see {@link https://go.dev/gopls/#installation}
go install golang.org/x/tools/gopls@latest

# Rust

# @see {@link https://github.com/neovim/nvim-lspconfig/blob/master/lsp/rust_analyzer.lua}
curl -fLO https://raw.githubusercontent.com/neovim/nvim-lspconfig/refs/heads/master/lsp/rust_analyzer.lua
# Install the language server.
rustup component add rust-analyzer

# TypeScript

# @see {@link https://github.com/neovim/nvim-lspconfig/blob/master/lsp/tsc.lua}
curl -fLO https://raw.githubusercontent.com/neovim/nvim-lspconfig/refs/heads/master/lsp/tsc.lua
```
