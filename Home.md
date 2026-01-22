# ☄️ markview.nvim

<div align="center">
    <img src="https://github.com/OXY2DEV/markview.nvim/blob/images/v27/markview.nvim-splitview.png">
</div>

<p align="center">
   A hackable <b>Markdown</b>, <b>HTML</b>, <b>LaTeX</b>, <b>Typst</b> & <b>YAML</b> previewer for Neovim.
</p>

```mermaid
flowchart LR
  H[Home]
  C[Configuration]

  H --> U
  H --> C
  H --> P
  H --> E
  
  H --> IN
  H --> DEV
  H --> AUC
  H --> HI
  
  C --> AD
  C --> ADI
  C --> CO
  C --> EX
  C --> HL
  C --> L
  C --> MD
  C --> MDI
  C --> PR
  C --> T
  C --> Y

  subgraph Developers
    IN[Integrations]
    DEV[Development]
    AUC[Autocmds]
    HI[Highlight groups]
  end
  
  subgraph Recipes
    U[Usage]
    C[Configuration]
    P[Presets]
    E[Extras]
  end
  
  subgraph "Configratuon options"
    AD[Asciidoc]
    ADI[Asciidoc inline]
    PR[Preview]
    EX[Experimental]
    CO[Fancy comment]
    HL[HTML]
    L[LaTeX]
    MD[Markdown]
    MDI[Markdown inline]
    T[Typst]
    Y[YAML]
  end
```

- [📞 Autocmds](https://github.com/OXY2DEV/markview.nvim/wiki/Autocmds)
- [🔩Configuration](https://github.com/OXY2DEV/markview.nvim/wiki/Configuration)
    - [💻 Renderers](https://github.com/OXY2DEV/markview.nvim/wiki/Renderers)
    - [🧩 Asciidoc](https://github.com/OXY2DEV/markview.nvim/wiki/Asciidoc)
    - [🧩 Asciidoc inline](https://github.com/OXY2DEV/markview.nvim/wiki/Asciidoc-inline)
    - [🧩 Comment](https://github.com/OXY2DEV/markview.nvim/wiki/Comment)
    - [🧩 Experimental](https://github.com/OXY2DEV/markview.nvim/wiki/Experimental)
    - [🧩 HTML](https://github.com/OXY2DEV/markview.nvim/wiki/HTML)
    - [🧩 LaTeX](https://github.com/OXY2DEV/markview.nvim/wiki/LaTeX)
    - [🧩 Markdown inline](https://github.com/OXY2DEV/markview.nvim/wiki/Markdown-inline)
    - [🧩 Markdown](https://github.com/OXY2DEV/markview.nvim/wiki/Markdown)
    - [🧩 Preview](https://github.com/OXY2DEV/markview.nvim/wiki/Preview)
    - [🧩 Typst](https://github.com/OXY2DEV/markview.nvim/wiki/Typst)
    - [🧩 YAML](https://github.com/OXY2DEV/markview.nvim/wiki/YAML)
- [💻 Development](https://github.com/OXY2DEV/markview.nvim/wiki/Development)
- [📦 Extras](https://github.com/OXY2DEV/markview.nvim/wiki/Extras)
- [🎨 Highlight groups](https://github.com/OXY2DEV/markview.nvim/wiki/Highlight-groups)
- [🎇 Integrations](https://github.com/OXY2DEV/markview.nvim/wiki/Integrations)
- [💡 Presets](https://github.com/OXY2DEV/markview.nvim/wiki/Presets)
- [🪄 Usage](https://github.com/OXY2DEV/markview.nvim/wiki/Usage)

------

>[!TIP]
> You can `toggle` the preview using a keymap!
> ```lua
> vim.api.nvim_set_keymap("n", "<leader>m", "<CMD>Markview<CR>", { desc = "Toggle `markview` globally" });
> ```

