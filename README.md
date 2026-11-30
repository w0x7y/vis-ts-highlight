# vis-ts-highlight

tree-sitter syntax highlighting for [vis](https://github.com/martanne/vis), formerly vis-treesitter (renamed to tell it apart from [runitclean's](https://codeberg.org/runitclean/vis-treesitter)). loads compiled `.so` parsers and `highlights.scm` queries, and falls back to vis's lpeg lexer for any language without them

![the same c++ with vis's lpeg lexer and with vis-ts-highlight](screenshots/compare.png)

the same c++ with vis's own lexer and with vis-ts-highlight: type names, fields, parameters, builtin types and calls get their own colors

### install

needs vis `0.9` or later, a C compiler, `libtree-sitter` and the Lua headers matching your vis build

```sh
git clone https://github.com/w0x7y/vis-ts-highlight ~/.config/vis/plugins/vis-ts-highlight
make -C ~/.config/vis/plugins/vis-ts-highlight
```

then in `visrc.lua`:

```lua
require("plugins/vis-ts-highlight")
```

### parsers and queries

parsers (`<lang>.so` or `libtree-sitter-<lang>.so`) and queries (`<lang>/highlights.scm`) are looked up in:

~ `$XDG_DATA_HOME/vis/treesitter/` and `$XDG_CONFIG_HOME/vis/treesitter/`\
~ `$XDG_DATA_HOME/nvim/site/` and `$XDG_DATA_HOME/nvim/lazy/nvim-treesitter/` (reuses neovim's installed parsers and queries automatically)\
~ `/usr/lib/tree-sitter` and `/usr/share/tree-sitter/queries`

`; inherits: ...` headers and neovim query predicates (`#eq?`, `#any-of?`, `#lua-match?`, `#match?`, `#has-ancestor?`, `#has-parent?`, `#set! priority`) are supported

### config

```lua
local ts = require("plugins/vis-ts-highlight")
ts.max_size = 512 * 1024 -- fall back to lpeg on bigger files
table.insert(ts.parser_dirs, 1, "/custom/parsers")
table.insert(ts.query_dirs, 1, "/custom/queries")
ts.syntax_map["my_syntax"] = "c"
ts.styles["type.builtin"] = "fore:cyan"
```

every capture falls back to `vis.lexers.STYLE_*` so any existing vis theme works out of the box. themes that also define finer tags (`STYLE_TYPE_BUILTIN`, `STYLE_KEYWORD_CONDITIONAL`, `STYLE_KEYWORD_REPEAT`, `STYLE_KEYWORD_RETURN`, `STYLE_PUNCTUATION`, etc.) are picked up automatically

other plugins can color text outside a buffer, like a popup's code, the same way: `ts.styles_for(text, syntax)` gives `{ from, to, style }` byte ranges (`from` counts from 0, `to` is exclusive), or nil when there's no parser for the language. [vis-peek](https://github.com/w0x7y/vis-peek) uses it

### layout

```text
ts.c       minimal lua C binding for libtree-sitter (lua 5.1 - 5.4)
Makefile   builds ts.so
init.lua   vis plugin and query loader
LICENSE    mit
```

_license: [mit](./LICENSE)_
