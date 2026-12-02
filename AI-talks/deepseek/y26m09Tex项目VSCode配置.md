---

> 我想在vscode上使用tex，目前安装了latex workshop与LaTeX Utilities插件，我该如何配置才能很好的使用我之前弄好的tex项目。链接如下：
> https://github.com/ruina3s/TEX-doc-style
> https://github.com/ruina3s/TEX-PPT

---

要在 VS Code 中顺畅使用你这两个 LaTeX 项目，核心是为它们分别配置合适的编译引擎与配方，并处理好项目文件的定位。

下面是一份详细的配置指南，你可以参考它来设置工作区。

### 📁 第一步：打开项目与准备文件

1.  **打开项目文件夹**：在 VS Code 中，通过 `File > Open Folder...` 分别打开 `TEX-doc-style` 和 `TEX-PPT` 这两个项目的根目录。
2.  **确认 TeX 发行版**：请确保你的电脑上已安装 TeX Live 或 MiKTeX，并且 `xelatex`、`biber`、`latexmk` 等命令已添加到系统 PATH 中。

### ⚙️ 第二步：配置编译引擎 (Recipes)

为了让两个项目正确编译，需要在 `.vscode/settings.json` 中定义编译配方。

**1. 为 `TEX-doc-style` 项目配置**

此项目使用 `ctexbook` 和 `ctexart` 文档类，推荐使用 `XeLaTeX` 引擎以获得最佳中文支持。

在项目根目录创建 `.vscode` 文件夹，并新建 `settings.json` 文件，写入以下配置：

```json
{
    "latex-workshop.latex.recipes": [
        {
            "name": "XeLaTeX",
            "tools": [
                "xelatex",
                "xelatex" // 编译两次以确保交叉引用正确
            ]
        }
    ],
    "latex-workshop.latex.tools": [
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ]
        }
    ]
}
```

**2. 为 `TEX-PPT` 项目配置**

此项目基于 Beamer，需要 `XeLaTeX` 和 `Biber` 来处理参考文献和字体，且对编译顺序有特定要求。

在 `TEX-PPT` 项目的 `.vscode/settings.json` 中，使用以下配置：

```json
{
    "latex-workshop.latex.recipes": [
        {
            "name": "XeLaTeX -> Biber -> XeLaTeX x2",
            "tools": [
                "xelatex",
                "biber",
                "xelatex",
                "xelatex"
            ]
        }
    ],
    "latex-workshop.latex.tools": [
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ]
        },
        {
            "name": "biber",
            "command": "biber",
            "args": [
                "%DOCFILE%"
            ]
        }
    ]
}
```

> **提示**：你也可以配置一个通用的 `latexmk (xelatex)` 配方，它能自动处理编译次数和依赖关系，更为省心。

### 📂 第三步：处理多文件项目结构

你的两个项目都包含多个 `.tex` 文件，需要让 LaTeX Workshop 知道主文件（Root File）是谁。

**推荐方法**：在每个子文件（如 `sec-introduction.tex`）的**第一行**添加魔法注释，明确指定主文件路径：

```latex
% !TEX root = ../template.tex
```

请根据实际文件层级调整相对路径（`..` 表示上级目录）。

**备选方法**：在 VS Code 中，右键点击主文件，选择 `Set LaTeX Root File`，这会将设置保存到工作区的 `settings.json` 中。

### 🛠️ 第四步：配置 LaTeX Utilities 插件

LaTeX Utilities 提供了字数统计等实用功能。

**配置字数统计**：该功能依赖 `texcount` 脚本。你需要在 `settings.json` 中指定 `texcount` 的路径。例如（请根据你的实际安装路径修改）：

```json
{
    "latex-utilities.countWord.path": "/usr/local/texlive/2025/bin/universal-darwin/texcount",
    "latex-utilities.countWord.args": [
        "-inc",
        "-sum",
        "-total",
        "%DOC%"
    ]
}
```
`-inc` 参数能让 `texcount` 统计被 `\input` 或 `\include` 的子文件。

### 💡 第五步：解决字体与常见问题

*   **字体问题**：`TEX-PPT` 项目默认使用 Windows 的**宋体（SimSun）**和**楷体（KaiTi）**。如果你是 macOS 用户，需要编辑 `extension-r3s.sty` 文件，将字体名称替换为 `Songti SC` 和 `Kaiti SC`。
*   **编译无响应**：首先检查 VS Code 状态栏是否显示 "No root file detected"，若是，请按**第三步**的方法设置主文件。
*   **清理辅助文件**：编译后产生的 `.aux`、`.log` 等文件可能干扰后续编译。你可以通过命令面板（`Ctrl+Shift+P`）运行 `LaTeX Workshop: Clean up auxiliary files` 来清理。

### 🚀 第六步：开始编译与预览

完成配置后：
*   打开主文件（如 `template.tex` 或 `demo.tex`）。
*   按下 `Ctrl+Alt+B`（或 `Cmd+Option+B`）进行编译。
*   编译成功后，`Ctrl+Alt+V` 可以打开 PDF 预览，并支持 SyncTeX 双向跳转。

这样，你的两个项目就都能在 VS Code 中顺利编译了。





---

>  你理解错了我的意思，我的两个项目都是关于tex的模板，我想使用这些.sty主题文件来编写我新的tex文件，而我想知道如何去配置vscode和它的插件

---

要让 LaTeX Workshop 找到你模板项目中的 `.sty` 样式文件，核心是**告诉编译器去哪里搜索**。下面介绍几种方法，你可以根据实际情况选择。

---

## 方案一：通过 TEXINPUTS 环境变量指定搜索路径（推荐）

`TEXINPUTS` 是 TeX 系统的文件搜索路径环境变量。你可以在 LaTeX Workshop 的编译工具配置中，为每个编译命令单独设置这个变量。

假设你把两个模板仓库克隆到了本地目录，例如：

- `D:\LaTeX-Templates\TEX-doc-style`（包含 `R3S-tex-doc.sty`）
- `D:\LaTeX-Templates\TEX-PPT`（包含 `extension-r3s.sty`）

在你的**新项目**的 `.vscode/settings.json` 中，添加 `env` 配置：

```json
{
    "latex-workshop.latex.tools": [
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ],
            "env": {
                "TEXINPUTS": ".;D:/LaTeX-Templates/TEX-doc-style//;D:/LaTeX-Templates/TEX-PPT//;"
            }
        }
    ]
}
```

几个要点：

- **路径末尾的 `//`** 表示在该目录及其所有子目录中递归搜索。
- **Windows 用分号 `;` 分隔路径，macOS/Linux 用冒号 `:`** 分隔。
- 开头的 `.` 表示当前目录，末尾的分隔符表示保留 TeX 默认的系统搜索路径。
- 路径必须使用**正斜杠 `/`** 或**双反斜杠 `\\`**，且整个路径中不能有中文或空格。

> 如果你使用的是 `latexmk` 配方，同样在 `latex-workshop.latex.tools` 中对应的工具配置里添加 `env` 即可。

---

## 方案二：使用 latexmkrc 文件（使用 latexmk 配方时）

如果你使用 `latexmk` 作为编译工具，可以在项目根目录创建 `latexmkrc` 文件，让 latexmk 自动处理搜索路径：

```perl
ensure_path( 'TEXINPUTS', './../TEX-doc-style//', './../TEX-PPT//' );
```

`ensure_path` 会自动把指定路径添加到 `TEXINPUTS` 中。这种方式比在 `settings.json` 中写 `env` 更简洁，且对所有编译命令生效。

---

## 方案三：将 .sty 文件安装到本地 texmf 树（全局可用）

如果你希望在任何项目中都能直接使用这两个样式文件，可以把它们安装到 TeX 发行版的本地 texmf 树中：

1. 找到本地 texmf 目录。TeX Live 通常是 `~/texmf`（Linux/macOS）或 `C:\Users\<用户名>\texmf`（Windows）。
2. 在 `texmf/tex/latex/` 下创建子目录，例如 `texmf/tex/latex/r3s/`。
3. 将 `R3S-tex-doc.sty` 和 `extension-r3s.sty` 复制进去。
4. 运行 `mktexlsr` 刷新文件名数据库。

之后在任何 `.tex` 文件中直接 `\usepackage{R3S-tex-doc}` 即可，无需额外配置。

---

## 在新项目中引用样式文件

**TEX-doc-style** 的用法是在导言区直接引用：

```latex
\documentclass{ctexart}
\usepackage{R3S-tex-doc}
```

**TEX-PPT** 的用法需要注意加载顺序——扩展宏包必须在 `\usetheme{scu}` **之前**加载：

```latex
\documentclass[hyperref, UTF8, CJK, aspectratio=169]{beamer}
\usepackage{extension-r3s}
\usetheme{scu}
```

> **字体提醒**：`TEX-PPT` 默认使用 Windows 的**宋体（SimSun）**和**楷体（KaiTi）**。如果你是 macOS 用户，需要编辑 `extension-r3s.sty`，将字体名替换为 `Songti SC` 和 `Kaiti SC`。

---

## 关于主文件定位

如果你的新项目包含多个 `.tex` 子文件，需要在子文件首行添加：

```latex
% !TEX root = ../main.tex
```

确保 LaTeX Workshop 能正确识别主文件。

---

## 方法选择建议

| 方式                | 适用场景            | 优点                     |
| ------------------- | ------------------- | ------------------------ |
| `TEXINPUTS` + `env` | 每个项目单独配置    | 精确控制，不影响其他项目 |
| `latexmkrc`         | 使用 latexmk 编译时 | 配置简洁，自动生效       |
| 安装到 texmf 树     | 希望全局复用        | 一次安装，随处可用       |

如果你同时使用两个模板，**方案一**最为灵活——在新项目的 `settings.json` 中把两个样式文件所在目录都加入 `TEXINPUTS` 即可。





---

> 我会在每次写新的tex文件时选择是否使用主题文件（使用时我会自己引用），我想知道vscode和它的插件如何配置来帮助我编译并生成对应的pdf文件

---

要配置 VS Code 和 LaTeX Workshop，让它能灵活地编译你的新文件并生成 PDF，关键在于设置好**编译引擎**、**编译配方**和**主文件定位**。这样，当你决定使用主题文件时，LaTeX Workshop 就能自动、正确地完成编译。

### ⚙️ 核心配置：在 `settings.json` 中定义编译工具与配方

你可以通过修改用户设置（User Settings）或工作区设置（Workspace Settings）来配置 LaTeX Workshop。推荐在工作区的 `.vscode/settings.json` 中进行项目级配置。

以下是一个通用的、支持中文和参考文献的配置方案，你可以直接参考：

```json
{
    // ----- 1. 定义编译工具 (Tools) -----
    "latex-workshop.latex.tools": [
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ]
        },
        {
            "name": "biber",
            "command": "biber",
            "args": ["%DOCFILE%"]
        },
        {
            "name": "bibtex",
            "command": "bibtex",
            "args": ["%DOCFILE%"]
        }
    ],

    // ----- 2. 定义编译配方 (Recipes) -----
    "latex-workshop.latex.recipes": [
        {
            "name": "XeLaTeX (简单文档)",
            "tools": ["xelatex", "xelatex"]
        },
        {
            "name": "XeLaTeX → Biber → XeLaTeX x2 (含参考文献)",
            "tools": ["xelatex", "biber", "xelatex", "xelatex"]
        },
        {
            "name": "XeLaTeX → BibTeX → XeLaTeX x2 (含参考文献)",
            "tools": ["xelatex", "bibtex", "xelatex", "xelatex"]
        }
    ],

    // ----- 3. 其他实用设置 -----
    "latex-workshop.latex.recipe.default": "lastUsed", // 记住上次使用的配方
    "latex-workshop.latex.autoBuild.run": "onFileChange", // 文件变化时自动编译
    "latex-workshop.view.pdf.viewer": "tab", // 在编辑器标签页中预览PDF
    "latex-workshop.latex.clean.subfolder.enabled": true // 清理时包含子文件夹
}
```

**配置解读**：
*   **`xelatex` 引擎**：推荐使用 `xelatex`，因为它对中文和自定义字体的支持更好。
*   **`%DOC%` 与 `%DOCFILE%` 占位符**：`%DOC%` 会替换为当前主文件的路径（含扩展名），`%DOCFILE%` 则替换为不含扩展名的路径，供 `biber` 和 `bibtex` 使用。
*   **`recipe.default: "lastUsed"`**：这个设置非常实用，它会让 LaTeX Workshop 记住你上次成功编译时选择的配方，下次编译同一文件时就会自动使用，省去重复选择的麻烦。

### 📄 关键步骤：正确指定主文件（Root File）

对于多文件项目，你必须告诉 LaTeX Workshop 哪个文件是主文件。有两种方法：

**方法一：使用魔法注释（最推荐）**
在你的每个子 `.tex` 文件（如 `chapter1.tex`）的**第一行**，添加以下注释，指定主文件的相对路径：
```latex
% !TEX root = ../main.tex
```
这样，无论你当前编辑哪个子文件，LaTeX Workshop 都能找到正确的 `main.tex` 进行编译。

**方法二：手动设置**
在 VS Code 中打开主文件（如 `main.tex`），然后右键点击编辑器，选择 **"Set LaTeX Root File"**。这会在当前工作区的 `.vscode/settings.json` 中生成 `"latex-workshop.latex.rootFile": "./main.tex"` 的配置。

### 🚀 如何编译并生成 PDF

完成上述配置后，你的工作流程会变得非常简单：

1.  **选择配方**：打开你的 `.tex` 文件，点击 VS Code 右上角的绿色三角形编译按钮，或使用快捷键 `Ctrl+Alt+B`。如果文件包含参考文献，在弹出的配方列表中选择 **"XeLaTeX → Biber → XeLaTeX x2"**；如果只是简单文档，选择 **"XeLaTeX"** 即可。
2.  **自动编译**：由于设置了 `"autoBuild.run": "onFileChange"`，保存文件（`Ctrl+S`）后，LaTeX Workshop 会自动使用你上次选择的配方进行编译。
3.  **预览 PDF**：编译成功后，使用快捷键 `Ctrl+Alt+V` 或点击侧边栏的 PDF 图标，即可在 VS Code 的标签页中预览生成的 PDF 文件。

### 💡 处理主题文件（.sty）的特别提醒

你提到会在需要时自己引用主题文件。这里有两种情况：

*   **如果 `.sty` 文件就在项目文件夹内**：你只需要像上面配置的那样，确保编译引擎是 `xelatex`，并在你的 `.tex` 文件导言区正确使用 `\usepackage{...}` 引用即可。LaTeX Workshop 会自动处理。
*   **如果 `.sty` 文件在项目外部的模板文件夹中**：你需要按照我们上一轮讨论的 **方案一**，在 `settings.json` 的 `latex-workshop.latex.tools` 配置中，为 `xelatex` 工具添加 `env` 变量来指定 `TEXINPUTS` 搜索路径。

总结来说，你的核心配置就是定义好 `xelatex` 工具和包含它的配方，并在需要时通过 `TEXINPUTS` 告知编译器外部主题文件的位置。这样，VS Code 就能完美地支持你灵活选用主题文件的写作流程了。





---

> 目前我的设置如下，请告诉我这部分修改后的完整模样，我好直接复制使用：
> // LaTeX
> "latex-workshop.latex.autoBuild.run": "onSave",
> "latex-workshop.showContextMenu": true,
> "latex-workshop.intellisense.package.enabled": true,
> "latex-workshop.message.error.show": false,
> "latex-workshop.message.warning.show": false,
> "latex-workshop.latex.tools": [
>    {
>        "name": "xelatex",
>        "command": "xelatex",
>        "args": [
>            "-synctex=1",
>            "-interaction=nonstopmode",
>            "-file-line-error",
>            "%DOC%"
>        ]
>    },
>    {
>        "name": "biber",
>        "command": "biber",
>        "args": [
>            "%DOCFILE%"
>        ]
>    },
>    {
>        "name": "pdflatex",
>        "command": "pdflatex",
>        "args": [
>            "-synctex=1",
>            "-interaction=nonstopmode",
>            "-file-line-error",
>            "%DOCFILE%"
>        ]
>    },
>    {
>        "name": "latexmk",
>        "command": "latexmk",
>        "args": [
>            "-synctex=1",
>            "-interaction=nonstopmode",
>            "-file-line-error",
>            "-xelatex",
>            "%DOCFILE%"
>        ]
>    },
>    {
>        "name": "bibtex",
>        "command": "bibtex",
>        "args": [
>            "%DOCFILE%"
>        ]
>    }
> ],
> "latex-workshop.latex.recipes": [
>    {
>        "name": "XeLaTeX",
>        "tools": [
>            "xelatex"
>        ]
>    },
>    {
>        "name": "PDFLaTeX",
>        "tools": [
>            "pdflatex"
>        ]
>    },
>    {
>        "name": "BibTeX",
>        "tools": [
>            "bibtex"
>        ]
>    },
>    {
>        "name": "LaTeXmk",
>        "tools": [
>            "latexmk"
>        ]
>    },
>    {
>        "name": "xelatex -> bibtex -> xelatex*2",
>        "tools": [
>            "xelatex",
>            "bibtex",
>            "xelatex",
>            "xelatex"
>        ]
>    },
>    {
>        "name": "xelatex -> biber -> xelatex",
>        "tools": [
>            "xelatex",
>            "biber",
>            "xelatex"
>        ]
>    },
>    {
>        "name": "pdflatex -> bibtex -> pdflatex*2",
>        "tools": [
>            "pdflatex",
>            "bibtex",
>            "pdflatex",
>            "pdflatex"
>        ]
>    },
>    {
>        "name": "xe->xe->xe",
>        "tools": ["xelatex", "xelatex", "xelatex"]
>    },
> ],
> "latex-workshop.latex.clean.fileTypes": [
>    "*.aux",
>    "*.bbl",
>    "*.blg",
>    "*.idx",
>    "*.ind",
>    "*.lof",
>    "*.lot",
>    "*.out",
>    "*.toc",
>    "*.acn",
>    "*.acr",
>    "*.alg",
>    "*.glg",
>    "*.glo",
>    "*.gls",
>    "*.ist",
>    "*.fls",
>    "*.log",
>    "*.fdb_latexmk"
> ],
> "latex-workshop.latex.autoClean.run": "onFailed",
> "latex-workshop.latex.recipe.default": "LaTeXmk",
> "latex-workshop.view.pdf.internal.synctex.keybinding": "double-click",
> "latex-workshop.view.pdf.viewer": "tab"

---

以下是修改后的完整配置，你可以直接复制替换你现有的 LaTeX 相关设置。

**主要改动**：
1. 修正了 `pdflatex` 与 `latexmk` 的参数（`%DOCFILE%` → `%DOC%`）。
2. 为 `xelatex` 和 `latexmk` 工具添加 `env.TEXINPUTS`，使其能自动搜索你两个模板仓库中的 `.sty` 文件。
3. 删除了末尾多余的逗号（原配置 JSON 无效）。
4. 将 `recipe.default` 改为 `"lastUsed"`，便于你在多个主题间切换时省心。
5. 精简并统一了配方，去掉冗余的重复项。

> ⚠️ **请务必修改下面 `TEXINPUTS` 中的路径为你电脑上实际克隆的模板文件夹路径**。路径必须使用正斜杠 `/`，末尾的 `//` 表示递归子目录，开头和中间的 `;` 分隔符是 Windows 写法（macOS/Linux 请改成 `:`）。

```json
// LaTeX
"latex-workshop.latex.autoBuild.run": "onSave",
"latex-workshop.showContextMenu": true,
"latex-workshop.intellisense.package.enabled": true,
"latex-workshop.message.error.show": false,
"latex-workshop.message.warning.show": false,

"latex-workshop.latex.tools": [
    {
        "name": "xelatex",
        "command": "xelatex",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "%DOC%"
        ],
        "env": {
            "TEXINPUTS": ".;D:/LaTeX-Templates/TEX-doc-style//;D:/LaTeX-Templates/TEX-PPT//;"
        }
    },
    {
        "name": "biber",
        "command": "biber",
        "args": [
            "%DOCFILE%"
        ]
    },
    {
        "name": "pdflatex",
        "command": "pdflatex",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "%DOC%"
        ]
    },
    {
        "name": "latexmk",
        "command": "latexmk",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "-xelatex",
            "%DOC%"
        ],
        "env": {
            "TEXINPUTS": ".;D:/LaTeX-Templates/TEX-doc-style//;D:/LaTeX-Templates/TEX-PPT//;"
        }
    },
    {
        "name": "bibtex",
        "command": "bibtex",
        "args": [
            "%DOCFILE%"
        ]
    }
],

"latex-workshop.latex.recipes": [
    {
        "name": "XeLaTeX",
        "tools": [
            "xelatex"
        ]
    },
    {
        "name": "XeLaTeX x2",
        "tools": [
            "xelatex",
            "xelatex"
        ]
    },
    {
        "name": "PDFLaTeX",
        "tools": [
            "pdflatex"
        ]
    },
    {
        "name": "BibTeX",
        "tools": [
            "bibtex"
        ]
    },
    {
        "name": "LaTeXmk",
        "tools": [
            "latexmk"
        ]
    },
    {
        "name": "xelatex -> bibtex -> xelatex*2",
        "tools": [
            "xelatex",
            "bibtex",
            "xelatex",
            "xelatex"
        ]
    },
    {
        "name": "xelatex -> biber -> xelatex*2",
        "tools": [
            "xelatex",
            "biber",
            "xelatex",
            "xelatex"
        ]
    },
    {
        "name": "pdflatex -> bibtex -> pdflatex*2",
        "tools": [
            "pdflatex",
            "bibtex",
            "pdflatex",
            "pdflatex"
        ]
    }
],

"latex-workshop.latex.clean.fileTypes": [
    "*.aux",
    "*.bbl",
    "*.blg",
    "*.idx",
    "*.ind",
    "*.lof",
    "*.lot",
    "*.out",
    "*.toc",
    "*.acn",
    "*.acr",
    "*.alg",
    "*.glg",
    "*.glo",
    "*.gls",
    "*.ist",
    "*.fls",
    "*.log",
    "*.fdb_latexmk"
],
"latex-workshop.latex.autoClean.run": "onFailed",
"latex-workshop.latex.recipe.default": "lastUsed",
"latex-workshop.view.pdf.internal.synctex.keybinding": "double-click",
"latex-workshop.view.pdf.viewer": "tab"
```

### 📝 关于 TEXINPUTS 中路径的说明

上面配置里的路径只是示例。假设你把两个仓库克隆到：

- `D:\LaTeX-Templates\TEX-doc-style`
- `D:\LaTeX-Templates\TEX-PPT`

那 `TEXINPUTS` 就写成：

```
.;D:/LaTeX-Templates/TEX-doc-style//;D:/LaTeX-Templates/TEX-PPT//;
```

**要点回顾**：
- 开头的 `.` 表示优先搜索当前项目目录（因为你可能把 `.sty` 拷贝到项目里覆盖）。
- 每个路径末尾的 `//` 表示**递归**搜索该目录及子目录。
- 最后的 `;` 表示保留 TeX 默认的系统搜索路径。
- Windows 用 `;`，macOS/Linux 用 `:`。
- **路径中不要有中文或空格**，否则会编译失败。

### 🚀 使用流程

1. 新建一个 `.tex` 文件，例如 `my-doc.tex`。
2. 在导言区按模板要求引用样式，例如：

   ```latex
   \documentclass{ctexart}
   \usepackage{R3S-tex-doc}
   \begin{document}
   ...
   \end{document}
   ```

   或者 Beamer PPT：

   ```latex
   \documentclass[hyperref, UTF8, CJK, aspectratio=169]{beamer}
   \usepackage{extension-r3s}
   \usetheme{scu}
   \begin{document}
   ...
   \end{document}
   ```

3. 按 `Ctrl+Alt+B` 编译。第一次会让你选配方：
   - 简单文档：选 **XeLaTeX** 或 **XeLaTeX x2**。
   - 带参考文献：选 **xelatex -> biber -> xelatex*2**。
4. 以后编译同类文档，由于 `recipe.default` 是 `lastUsed`，直接 `Ctrl+Alt+B` 即可。
5. 按 `Ctrl+Alt+V` 预览 PDF，支持 SyncTeX 双向跳转。

### 🔍 如果编译时提示找不到 `.sty`

说明 `TEXINPUTS` 路径有问题。可以打开 `Ctrl+Shift+P` → `LaTeX Workshop: View Log Messages`，在日志中查看 `xelatex` 命令行是否包含了 `TEXINPUTS` 环境变量，并检查路径拼写。

### 🍎 macOS 用户特别注意

- `TEXINPUTS` 中的分隔符改为 `:`，例如：
  ```
  "TEXINPUTS": ".:/Users/yourname/LaTeX-Templates/TEX-doc-style//:/Users/yourname/LaTeX-Templates/TEX-PPT//:"
  ```
- `TEX-PPT` 默认字体是 **SimSun / KaiTi**（Windows 字体），macOS 下需要打开 `extension-r3s.sty`，将字体名改为 `Songti SC` 和 `Kaiti SC`，否则会报字体找不到的错误。





---

> 我能否不添加：
> "env": {
>        "TEXINPUTS": ".;D:/LaTeX-Templates/TEX-doc-style//;D:/LaTeX-Templates/TEX-PPT//;"
>    }
> 我自己知道怎么用模板。

---

完全可以。`TEXINPUTS` 那段只是**为了让编译器自动找到你放在项目外部的 `.sty` 文件**，如果你有别的办法让编译器找到它们，就完全不需要这段配置。

### ✅ 什么情况下可以不写 `TEXINPUTS`

只要满足下面**任意一条**，编译器就能找到 `.sty` 文件，`env` 配置可以直接删掉：

1. **把 `.sty` 文件拷贝到新项目的根目录**（或与 `.tex` 文件同级）。
   - 这是最简单的做法。每次写新文档时，把需要的 `R3S-tex-doc.sty` / `extension-r3s.sty` 及配套文件复制到项目里即可。

2. **把 `.sty` 文件安装到了 TeX 的本地 texmf 树**。
   - 例如放在 `~/texmf/tex/latex/r3s/`（Windows 是 `C:\Users\<用户名>\texmf\tex\latex\r3s\`），然后运行 `mktexlsr` 刷新。
   - 这样任何项目里 `\usepackage{R3S-tex-doc}` 都能直接用，一劳永逸。

3. **你自己在编译命令里手动指定了搜索路径**（比如用 `latexmkrc`、`-output-directory`、或者命令行参数 `-include-directory=...` 等）。

4. **`.sty` 文件本来就在 TeX 发行版里能搜到的位置**。

### ❌ 什么情况下必须写 `TEXINPUTS`

只有一种情况：你**直接在项目里引用外部模板文件夹中的 `.sty` 文件**，既不拷贝、也不安装到 texmf 树，那么编译器默认找不到它们，就必须通过 `TEXINPUTS` 告诉它去哪里搜。

### 🎯 直接给你一份「不含 env」的干净版本

下面就是你现有配置去掉 `env` 后的完整样子，可以直接复制：

```json
// LaTeX
"latex-workshop.latex.autoBuild.run": "onSave",
"latex-workshop.showContextMenu": true,
"latex-workshop.intellisense.package.enabled": true,
"latex-workshop.message.error.show": false,
"latex-workshop.message.warning.show": false,

"latex-workshop.latex.tools": [
    {
        "name": "xelatex",
        "command": "xelatex",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "%DOC%"
        ]
    },
    {
        "name": "biber",
        "command": "biber",
        "args": [
            "%DOCFILE%"
        ]
    },
    {
        "name": "pdflatex",
        "command": "pdflatex",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "%DOC%"
        ]
    },
    {
        "name": "latexmk",
        "command": "latexmk",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "-xelatex",
            "%DOC%"
        ]
    },
    {
        "name": "bibtex",
        "command": "bibtex",
        "args": [
            "%DOCFILE%"
        ]
    }
],

"latex-workshop.latex.recipes": [
    {
        "name": "XeLaTeX",
        "tools": ["xelatex"]
    },
    {
        "name": "XeLaTeX x2",
        "tools": ["xelatex", "xelatex"]
    },
    {
        "name": "PDFLaTeX",
        "tools": ["pdflatex"]
    },
    {
        "name": "BibTeX",
        "tools": ["bibtex"]
    },
    {
        "name": "LaTeXmk",
        "tools": ["latexmk"]
    },
    {
        "name": "xelatex -> bibtex -> xelatex*2",
        "tools": ["xelatex", "bibtex", "xelatex", "xelatex"]
    },
    {
        "name": "xelatex -> biber -> xelatex*2",
        "tools": ["xelatex", "biber", "xelatex", "xelatex"]
    },
    {
        "name": "pdflatex -> bibtex -> pdflatex*2",
        "tools": ["pdflatex", "bibtex", "pdflatex", "pdflatex"]
    }
],

"latex-workshop.latex.clean.fileTypes": [
    "*.aux",
    "*.bbl",
    "*.blg",
    "*.idx",
    "*.ind",
    "*.lof",
    "*.lot",
    "*.out",
    "*.toc",
    "*.acn",
    "*.acr",
    "*.alg",
    "*.glg",
    "*.glo",
    "*.gls",
    "*.ist",
    "*.fls",
    "*.log",
    "*.fdb_latexmk"
],
"latex-workshop.latex.autoClean.run": "onFailed",
"latex-workshop.latex.recipe.default": "lastUsed",
"latex-workshop.view.pdf.internal.synctex.keybinding": "double-click",
"latex-workshop.view.pdf.viewer": "tab"
```

### 💡 建议

如果你以后经常用这套模板，**推荐做法是「安装到 texmf 树」**（方案 2）。这样既不用每次拷贝 `.sty` 文件，也不用在任何项目的 `settings.json` 里写 `TEXINPUTS`，一劳永逸，编译速度也更快（TeX 有文件名数据库缓存）。

如果你只是偶尔用用，**直接把 `.sty` 拷进项目目录**最省事，删除起来也干净。

这两种方式都比在 `settings.json` 里写死路径更灵活，因为写死路径以后一旦换电脑或移动文件夹，配置就得改。