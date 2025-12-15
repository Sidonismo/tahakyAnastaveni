# Neovim - Cheatsheet

Komplexní průvodce klávesovými zkratkami a konfigurací Neovim editoru.

## Obsah
1. [Základní navigace](#základní-navigace)
2. [Editování](#editování)
3. [Vizuální mód](#vizuální-mód)
4. [Hledání a náhrada](#hledání-a-náhrada)
5. [Okna a splitování](#okna-a-splitování)
6. [Tagy a záložky](#tagy-a-záložky)
7. [Buffery](#buffery)
8. [Pluginy - správa modulů](#pluginy---správa-modulů)
9. [Konfigurace](#konfigurace)
10. [Užitečné pluginy](#užitečné-pluginy)

---

## Základní Navigace

### Pohyb kurzoru
| Zkratka | Popis |
|---------|-------|
| `h` | Vlevo |
| `j` | Dolů |
| `k` | Nahoru |
| `l` | Vpravo |
| `w` | Na začátek dalšího slova |
| `W` | Na začátek dalšího slova (bez znaků) |
| `b` | Na začátek předchozího slova |
| `B` | Na začátek předchozího slova (bez znaků) |
| `e` | Na konec slova |
| `E` | Na konec slova (bez znaků) |
| `0` | Na začátek řádku |
| `^` | Na první non-blank znak v řádku |
| `$` | Na konec řádku |
| `gg` | Na začátek souboru |
| `G` | Na konec souboru |
| `5G` nebo `:5` | Na konkrétní řádek (5. řádek) |
| `Ctrl + u` | Страница nahoru |
| `Ctrl + d` | Stránka dolů |
| `Ctrl + b` | Stránka nahoru (back) |
| `Ctrl + f` | Stránka dolů (forward) |

### Skákání
| Zkratka | Popis |
|---------|-------|
| `(` | Na začátek věty |
| `)` | Na konec věty |
| `{` | Na začátek odstavce |
| `}` | Na konec odstavce |
| `%` | Na odpovídající závorku/tag |
| `*` | Na další výskyt slova pod kurzorem |
| `#` | Na předchozí výskyt slova pod kurzorem |
| `Ctrl + ]` | Skočit na definici (vyžaduje tagy) |
| `Ctrl + t` | Skočit zpět |

---

## Editování

### Vkládání textu
| Zkratka | Popis |
|---------|-------|
| `i` | Insert před kurzorem |
| `I` | Insert na začátek řádku |
| `a` | Append za kurzorem |
| `A` | Append na konec řádku |
| `o` | Nový řádek pod |
| `O` | Nový řádek nad |

### Mazání
| Zkratka | Popis |
|---------|-------|
| `x` | Smazat znak pod kurzorem |
| `X` | Smazat znak před kurzorem |
| `dw` | Smazat slovo |
| `dW` | Smazat slovo (bez znaků) |
| `dd` | Smazat řádek |
| `d$` | Smazat od kurzoru do konce řádku |
| `d0` | Smazat od kurzoru na začátek řádku |
| `D` | Smazat od kurzoru do konce řádku |
| `5dd` | Smazat 5 řádků |
| `dib` | Smazat vnitřek závorky |
| `dab` | Smazat závorku a vnitřek |

### Kopírování a vkládání
| Zkratka | Popis |
|---------|-------|
| `yy` | Zkopírovat řádek |
| `yw` | Zkopírovat slovo |
| `y$` | Zkopírovat do konce řádku |
| `p` | Vložit za kurzorem |
| `P` | Vložit před kurzorem |
| `5p` | Vložit 5x |

### Změna a náhrada
| Zkratka | Popis |
|---------|-------|
| `r` | Nahradit jeden znak |
| `cw` | Změnit slovo |
| `cc` | Změnit řádek |
| `c$` | Změnit od kurzoru do konce řádku |
| `C` | Změnit od kurzoru do konce řádku |
| `s` | Smazat a vložit (substituovat) |
| `S` | Smazat řádek a vložit |
| `u` | Undo |
| `U` | Undo celý řádek |
| `Ctrl + r` | Redo |

### Odsazování
| Zkratka | Popis |
|---------|-------|
| `>>` | Zvětšit odsazení |
| `<<` | Zmenšit odsazení |
| `=` | Auto-odsazení |
| `5>>` | Zvětšit odsazení 5 řádků |

### Spojování řádků
| Zkratka | Popis |
|---------|-------|
| `J` | Spojit s dalším řádkem |
| `5J` | Spojit 5 řádků |

---

## Vizuální Mód

| Zkratka | Popis |
|---------|-------|
| `v` | Zahájit vizuální mód (znaky) |
| `V` | Zahájit vizuální mód (řádky) |
| `Ctrl + v` | Zahájit vizuální mód (blok) |
| `o` | Přepnout konec výběru |
| `d` | Smazat vybraný text |
| `y` | Zkopírovat vybraný text |
| `c` | Změnit vybraný text |
| `>` | Zvětšit odsazení |
| `<` | Zmenšit odsazení |
| `=` | Auto-odsazení |
| `:s/foo/bar/` | Nahradit pouze ve výběru |
| `~` | Měnit case (velká/malá) |

---

## Hledání a Náhrada

### Hledání
| Zkratka | Popis |
|---------|-------|
| `/foo` | Hledat "foo" dopředu |
| `?foo` | Hledat "foo" zpět |
| `n` | Další výskyt |
| `N` | Předchozí výskyt |
| `*` | Hledat slovo pod kurzorem |
| `#` | Hledat slovo pod kurzorem zpět |

### Náhrada
| Zkratka | Popis |
|---------|-------|
| `:s/foo/bar/` | Nahradit v řádku |
| `:s/foo/bar/g` | Nahradit všechny v řádku |
| `:%s/foo/bar/` | Nahradit první v každém řádku |
| `:%s/foo/bar/g` | Nahradit všechny v souboru |
| `:%s/foo/bar/gc` | Nahradit se potvrzením |
| `:'<,'>s/foo/bar/g` | Nahradit ve vybraném textu |

### Regex v hledání
| Vzor | Popis |
|------|-------|
| `.` | Libovolný znak |
| `*` | 0 nebo více |
| `\+` | 1 nebo více |
| `\?` | 0 nebo 1 |
| `[abc]` | Jeden z a,b,c |
| `[^abc]` | Cokoliv kromě a,b,c |
| `^` | Začátek řádku |
| `$` | Konec řádku |
| `\<` | Začátek slova |
| `\>` | Konec slova |

---

## Okna a Splitování

### Vytváření splitů
| Zkratka | Popis |
|---------|-------|
| `:split` nebo `:sp` | Horizontální split |
| `:vsplit` nebo `:vsp` | Vertikální split |
| `:new` | Nové okno horizontálně |
| `:vnew` | Nové okno vertikálně |
| `:split <file>` | Split s konkrétním souborem |

### Pohyb mezi okny
| Zkratka | Popis |
|---------|-------|
| `Ctrl + w + h` | Na levé okno |
| `Ctrl + w + j` | Na dolní okno |
| `Ctrl + w + k` | Na horní okno |
| `Ctrl + w + l` | Na pravé okno |
| `Ctrl + w + w` | Na další okno |
| `Ctrl + w + p` | Na předchozí okno |
| `Ctrl + w + t` | Na top-left okno |
| `Ctrl + w + b` | Na bottom-right okno |

### Správa oken
| Zkratka | Popis |
|---------|-------|
| `Ctrl + w + c` | Zavřít okno |
| `Ctrl + w + o` | Zavřít všechna ostatní okna |
| `Ctrl + w + =` | Vyrovnat velikosti |
| `Ctrl + w + _` | Maximalizovat výšku |
| `Ctrl + w + \|` | Maximalizovat šířku |
| `:resize 10` | Nastavit výšku |
| `:vertical resize 20` | Nastavit šířku |

---

## Tagy a Záložky

### Záložky (Marks)
| Zkratka | Popis |
|---------|-------|
| `ma` | Vytvořit záložku "a" |
| `mz` | Vytvořit záložku "z" |
| `` `a `` | Skočit na záložku "a" |
| `'a` | Skočit na řádek záložky "a" |
| `` `< `` | Skočit na začátek výběru |
| `` `> `` | Skočit na konec výběru |
| `` `' `` | Skočit na poslední editovaný řádek |
| `:marks` | Zobrazit všechny záložky |
| `:delmarks a b c` | Smazat záložky |

---

## Buffery

| Zkratka | Popis |
|---------|-------|
| `:enew` | Nový buffer |
| `:badd <file>` | Přidat buffer |
| `:buffer 1` | Skočit na buffer 1 |
| `:bnext` | Další buffer |
| `:bprev` | Předchozí buffer |
| `:buffers` nebo `:ls` | Zobrazit buffery |
| `:bdelete 1` | Smazat buffer 1 |
| `:edit <file>` nebo `:e <file>` | Otevřít soubor |
| `:e!` | Znovunačíst soubor |

---

## Pluginy - Správa Modulů

### Oblíbení správci pluginů

#### 1. **vim-plug** (nejjednodušší)

**Instalace:**
```bash
curl -fLo ~/.config/nvim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

**Konfigurace v `~/.config/nvim/init.vim` nebo `~/.config/nvim/init.lua`:**

```vim
" init.vim
call plug#begin('~/.config/nvim/plugged')

Plug 'neovim/nvim-lspconfig'
Plug 'nvim-treesitter/nvim-treesitter'
Plug 'hrsh7th/nvim-cmp'
Plug 'tpope/vim-surround'

call plug#end()
```

**Příkazy:**
| Příkaz | Popis |
|--------|-------|
| `:PlugInstall` | Instalovat pluginy |
| `:PlugUpdate` | Aktualizovat pluginy |
| `:PlugClean` | Smazat nepoužívané |
| `:PlugStatus` | Stav pluginů |

---

#### 2. **packer.nvim** (pokročilé)

**Instalace:**
```bash
git clone --depth 1 https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim
```

**Konfigurace v `~/.config/nvim/init.lua`:**

```lua
require('packer').startup(function()
  use 'wbthomason/packer.nvim'

  -- LSP
  use 'neovim/nvim-lspconfig'

  -- Treesitter
  use {
    'nvim-treesitter/nvim-treesitter',
    run = ':TSUpdate'
  }

  -- Completion
  use 'hrsh7th/nvim-cmp'
  use 'hrsh7th/cmp-nvim-lsp'

  -- Teme
  use 'folke/tokyonight.nvim'

end)
```

**Příkazy:**
| Příkaz | Popis |
|--------|-------|
| `:PackerInstall` | Instalovat |
| `:PackerUpdate` | Aktualizovat |
| `:PackerSync` | Instalovat + smazat |
| `:PackerStatus` | Stav |

---

#### 3. **lazy.nvim** (nejmodernější)

**Instalace:**
```bash
git clone --filter=blob:none --branch=stable \
  https://github.com/folke/lazy.nvim.git \
  ~/.config/nvim/lua/lazy/lazy.nvim
```

**Konfigurace v `~/.config/nvim/init.lua`:**

```lua
require("lazy").setup({
  "neovim/nvim-lspconfig",

  {
    "nvim-treesitter/nvim-treesitter",
    build = ":TSUpdate"
  },

  {
    "hrsh7th/nvim-cmp",
    dependencies = {
      "hrsh7th/cmp-nvim-lsp",
      "hrsh7th/cmp-buffer",
    }
  },

  "folke/tokyonight.nvim",
})
```

**Příkazy:**
| Příkaz | Popis |
|--------|-------|
| `:Lazy` | Otevřít UI |
| `:Lazy install` | Instalovat |
| `:Lazy update` | Aktualizovat |
| `:Lazy clean` | Smazat nepoužívané |

---

## Konfigurace

### Vytvoření konfigurace

**Místo konfigurace:**
```bash
~/.config/nvim/
├── init.lua          # Hlavní konfigurační soubor
├── init.vim          # Starší přístup (vim script)
└── lua/
    ├── config.lua
    └── plugins.lua
```

### Základní nastavení v `init.lua`

```lua
-- Základní nastavení
vim.opt.number = true              -- Čísla řádků
vim.opt.relativenumber = true      -- Relativní čísla
vim.opt.expandtab = true           -- Mezery místo tabulátorů
vim.opt.tabstop = 2                -- Šířka tabulátoru
vim.opt.shiftwidth = 2             -- Šířka odsazení
vim.opt.smartindent = true         -- Chytré odsazení
vim.opt.hlsearch = true            -- Zvýraznit všechny výsledky
vim.opt.ignorecase = true          -- Case-insensitive hledání
vim.opt.smartcase = true           -- Pokud velké písmeno, case-sensitive
vim.opt.termguicolors = true       -- True color
vim.opt.mouse = 'a'                -- Podpora myši
vim.opt.undofile = true            -- Persistent undo
vim.opt.swapfile = false           -- Bez swapfile
vim.opt.backup = false             -- Bez backup

-- Barva pozadí
vim.cmd('colorscheme tokyonight')
```

### Vlastní klávesové zkratky

```lua
-- Mapování v init.lua
local map = vim.keymap.set
local opts = { noremap = true, silent = true }

-- Normální mód
map('n', '<leader>w', ':w<CR>', opts)           -- <leader>w pro uložení
map('n', '<leader>q', ':q<CR>', opts)           -- <leader>q pro zavření
map('n', '<C-h>', '<C-w>h', opts)              -- Ctrl+h pro pohyb vlevo
map('n', '<C-j>', '<C-w>j', opts)              -- Ctrl+j pro pohyb dolů
map('n', '<C-k>', '<C-w>k', opts)              -- Ctrl+k pro pohyb nahoru
map('n', '<C-l>', '<C-w>l', opts)              -- Ctrl+l pro pohyb vpravo

-- Insert mód
map('i', 'jk', '<Esc>', opts)                  -- jk pro exit z insert módu

-- Visual mód
map('v', '<', '<gv', opts)                     -- Zachovat výběr po odsazení
map('v', '>', '>gv', opts)
```

### Příkazem (`:` režim)

```vim
" V normálním módu
:set number
:set expandtab
:set tabstop=4
:colorscheme tokyonight

" Klávesové zkratky
:map <leader>w :w<CR>
:map <C-h> <C-w>h
```

---

## Užitečné Pluginy

### LSP a Completion (Language Server Protocol)
```lua
use 'neovim/nvim-lspconfig'           -- LSP config
use 'hrsh7th/nvim-cmp'                -- Completion engine
use 'hrsh7th/cmp-nvim-lsp'            -- LSP source
use 'hrsh7th/cmp-buffer'              -- Buffer completions
use 'hrsh7th/cmp-path'                -- Path completions
use 'L3MON4D3/LuaSnip'                -- Snippet engine
```

### Syntax Highlighting
```lua
use {
  'nvim-treesitter/nvim-treesitter',
  run = ':TSUpdate'
}
```

### Fuzzy Finding (Hledání souborů)
```lua
use {
  'nvim-telescope/telescope.nvim',
  requires = { 'nvim-lua/plenary.nvim' }
}
```

**Příkazy:**
```
:Telescope find_files   -- Hledat soubory
:Telescope grep_string  -- Hledat text
:Telescope buffers      -- Hledat buffery
```

### File Explorer
```lua
use 'nvim-tree/nvim-tree.lua'        -- Tree explorer
use 'kyazdani42/nvim-web-devicons'   -- Ikony
```

**Příkazy:**
```
:NvimTreeToggle         -- Otevřít/zavřít
:NvimTreeFocus          -- Fokus na strom
```

### Git Integration
```lua
use 'tpope/vim-fugitive'              -- Git commands
use 'lewis6991/gitsigns.nvim'         -- Git signs
use 'TimUntersberger/neogit'          -- Magit-like
```

### Comments
```lua
use 'numToStr/Comment.nvim'           -- Easy comments
```

**Zkratky:**
```
gc + motion             -- Comment line/selection
gcc                     -- Comment line
```

### Surround (Opravy závorek, uvozovek)
```lua
use 'tpope/vim-surround'
```

**Zkratky:**
```
cs"'                    -- Změnit " na '
ds"                     -- Smazat "
ysw)                    -- Obklopit slovo )
```

### Statusline
```lua
use 'nvim-lualine/lualine.nvim'       -- Stavový řádek
```

### Themes
```lua
use 'folke/tokyonight.nvim'
use 'catppuccin/nvim'
use 'gruvbox-community/gruvbox'
use 'EdenEast/nightfox.nvim'
```

---

## Tipy a Triky

### Makra
```vim
qa              " Začít nahrávat makro 'a'
(akce)
q               " Ukončit nahrávání
@a              " Spustit makro 'a'
@@              " Spustit poslední makro
5@a             " Spustit makro 'a' 5x
```

### Global příkazy
```vim
:g/pattern/d           " Smazat všechny řádky s pattern
:g/pattern/m$          " Přesunout všechny řádky s pattern na konec
:g!/pattern/d          " Smazat řádky BEZ pattern
```

### Substituce v Lua
```lua
vim.fn.system("sed -i 's/foo/bar/g' file.txt")
```

### Leader key
```lua
vim.g.mapleader = ' '  -- Space je leader key
```

### Příkazy přes Command mode
```
:silent !command       " Spustit bez výstupu
:read !command         " Vložit výstup příkazu
:!command              " Spustit shellu příkaz
```

### Vlastní příkazy
```lua
vim.api.nvim_create_user_command('Greet', function()
  print('Ahoj!')
end, {})

-- Spustit :Greet
```

### Diff mode
```
:DiffSplit filename    " Porovnat s jiným souborem
:diffoff               " Vypnout diff
```

---

## Quick Start - Setup od nuly

```bash
# 1. Instalace Neovim
brew install neovim  # macOS
sudo apt install neovim  # Linux

# 2. Vytvoření config adresáře
mkdir -p ~/.config/nvim

# 3. Instalace vim-plug
curl -fLo ~/.config/nvim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim

# 4. Vytvoření init.vim
cat > ~/.config/nvim/init.vim << 'EOF'
call plug#begin('~/.config/nvim/plugged')
Plug 'folke/tokyonight.nvim'
call plug#end()

set number
set expandtab
set tabstop=2
set shiftwidth=2
colorscheme tokyonight
EOF

# 5. Spuštění Neovim a instalace
nvim
:PlugInstall
```

---

**Poslední aktualizace:** 2025-12-12
