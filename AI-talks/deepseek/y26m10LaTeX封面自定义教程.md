---

> tex的封面如何自定义，我想自己弄的好看点，最后写进.sty文件中，有没有能提供的教程，最好是B站上的

---

想做一个好看又独特的封面，并封装成属于自己的 `.sty` 文件，这个想法很棒。B站上确实有不少相关的教程，同时配合一些代码技巧，就能实现你的目标。

### 📺 B站教程推荐

我把B站上相关的教程分成了两类，你可以根据自己的需求来看：

**1. 基础与思路篇：适合先建立整体概念**
*   **优雅写毕设-10*-论文封面优化**：这个专栏文章非常实用，尤其适合需要严格遵循学校格式的论文封面。它重点讲解了如何**用表格来对齐信息**，以及**用段落间距替代反复回车**来精调版式，能让你的封面立刻规整起来。
*   **入门LaTeX：即刻使用Overleaf优雅书写自己的讲义**：这个视频在 **49:05** 处提到一个很实用的思路：**将封面视作一页独立的PDF**，然后用 `pdfpages` 宏包把它插入到文档最前面。如果你不擅长纯代码绘图，这是一个很好的捷径。

**2. 进阶与设计篇：适合追求视觉美感**
*   **教你用 TikZ 制作好看的封面页**（出自“LaTeX 直播”系列）：这是专门针对封面设计的教程。**TikZ** 是LaTeX中强大的绘图工具，通过它你可以用代码画出各种几何图形、渐变背景和装饰线条，实现高度定制化的封面效果。
*   **LaTeX 直播之六 - TiKZ 绘图基础入门**：如果上面那个视频让你对TikZ产生了兴趣，这个可以作为你的TikZ基础课，系统学习绘图语法，为制作更复杂的封面打下基础。

### 🛠️ 核心技术路径与代码示例

制作封面并封装成 `.sty` 文件，通常有下面几种技术路径，你可以根据喜好选择：

**路径一：使用 `titlepage` 环境（最标准）**
这是LaTeX自带的封面环境，内容会单独成页。你可以在其中使用 `\vspace`、`\hrule`、`\includegraphics` 等命令自由排版。将这段代码定义在一个命令中，就可以在 `.sty` 文件里调用它。

**路径二：使用 TikZ 进行纯代码设计（最灵活，最美观）**
这是实现“好看”效果的核心。TikZ 可以让你精确控制页面上每一个元素的位置、颜色和形状。例如，`beautybook` 宏包的封面就是完全用TikZ绘制的。

**一个TikZ封面的简单示例（可以放入你的 `.sty` 文件）：**
```latex
\NeedsTeXFormat{LaTeX2e}
\ProvidesPackage{mycover}[2026/10/18 My Custom Cover]

\RequirePackage{tikz}
\RequirePackage{graphicx}
\usetikzlibrary{calc}

\newcommand{\makecustomcover}{%
  \begin{titlepage}
    \begin{tikzpicture}[remember picture, overlay]
      % 1. 绘制渐变背景
      \shade[top color=blue!20, bottom color=white] 
        (current page.north west) rectangle (current page.south east);
      
      % 2. 绘制装饰性几何图形
      \fill[blue!60, opacity=0.7] 
        (\((current page.north west)+(2,-2)\)) circle (3cm);
      \draw[line width=2pt, blue!80] 
        (\((current page.south east)+(-3,3)\)) rectangle (2cm,2cm);
      
      % 3. 放置标题信息 (使用绝对坐标定位)
      \node[anchor=center, text width=0.8\paperwidth, align=center] 
        at (\((current page.center)+(0,3)\)) 
        {\Huge\bfseries 你的论文标题\par};
      \node[anchor=center] at (\((current page.center)+(0,1)\)) 
        {\Large 你的名字};
      \node[anchor=center] at (\((current page.center)+(0,-5)\)) 
        {\large \today};
    \end{tikzpicture}
  \end{titlepage}%
}
\endinput
```
**代码说明**：`remember picture, overlay` 是TikZ封面设计的“黄金搭档”，它允许你忽略正常的文本流，将图形直接“画”在页面的任意位置。`current page` 节点代表了整个页面，配合 `calc` 库，你可以方便地以页面边角或中心为基准来定位元素。

**路径三：插入预制PDF图片（最省力）**
如果你会用 Illustrator、Inkscape 或 PPT 设计封面，可以将其导出为A4尺寸的PDF。然后在 `.sty` 文件中加载 `pdfpages` 宏包，并定义一个插入该PDF的命令。
```latex
\RequirePackage{pdfpages}
\newcommand{\insertcover}{\includepdf[pages=1]{my_cover_design.pdf}}
```

### 📦 如何封装进 `.sty` 文件

无论用哪种路径，封装步骤是相通的：

1.  **创建 `.sty` 文件**：新建一个文本文件，命名为 `mycover.sty`（或任何你喜欢的名字）。
2.  **编写文件头**：使用 `\NeedsTeXFormat` 和 `\ProvidesPackage` 声明这是一个LaTeX包。
3.  **加载依赖宏包**：在 `.sty` 文件中用 `\RequirePackage{...}` 加载你需要的宏包，比如 `tikz`、`graphicx`、`pdfpages` 等。
4.  **定义封面命令**：将你的封面代码（比如上面的 `\makecustomcover` 或 `\insertcover`）定义为一个新命令。
5.  **在主文档中使用**：
    *   将 `mycover.sty` 文件放在你的 `.tex` 主文件同一目录下。
    *   在导言区使用 `\usepackage{mycover}` 来调用你的封面包。
    *   在 `\begin{document}` 之后，使用 `\makecustomcover`（或你定义的命令）来生成封面。

### 💡 进阶建议：参考优秀的开源模板

直接阅读优秀宏包的源代码是很好的学习方式。例如，CTAN上的 `beautybook` 宏包，它的封面就是用 TikZ 绘制的，代码结构清晰，包含渐变、阴影、循环绘制装饰图案等高级技巧，是学习TikZ封面设计的绝佳范例。另外，`uni-titlepage` 和 `scientific-thesis-cover` 等宏包也提供了结构化的封面设计思路，可以作为参考。

从B站视频中汲取灵感，再结合代码进行实践，是掌握这项技能的最高效路径。祝你做出一个让自己满意的漂亮封面～





---

> 我已经有针对tex正文部分的.sty文档了，那么我可以把多个封面存到不同.sty中，根据需要加入吗？

---

完全可以。把每个封面做成独立的 `.sty` 文件，再在主文档导言区按需 `\usepackage`，是很清晰、可维护的做法。关键有两点：**每个封面包定义唯一命名的封面命令**，以及**封面包只定义命令、不自动输出内容**。

### 推荐结构

```text
你的项目/
├── main.tex
├── body.sty          % 你已有的正文样式
├── cover-simple.sty  % 封面方案 A
├── cover-tikz.sty    % 封面方案 B
└── figures/
    └── logo.png
```

### 示例：两个独立封面包

`cover-simple.sty`：

```latex
\NeedsTeXFormat{LaTeX2e}
\ProvidesPackage{cover-simple}[2026/10/18 Simple Cover]

\RequirePackage{graphicx}

\newcommand{\makecoversimple}{%
  \begin{titlepage}
    \centering
    \vspace*{2cm}
    {\Huge\bfseries 论文标题\par}
    \vspace{2cm}
    {\Large 作者姓名\par}
    \vfill
    {\large \today\par}
  \end{titlepage}%
}
\endinput
```

`cover-tikz.sty`：

```latex
\NeedsTeXFormat{LaTeX2e}
\ProvidesPackage{cover-tikz}[2026/10/18 TikZ Cover]

\RequirePackage{tikz}
\RequirePackage{graphicx}
\usetikzlibrary{calc}

\newcommand{\makecovertikz}{%
  \begin{titlepage}
    \begin{tikzpicture}[remember picture, overlay]
      \shade[top color=blue!20, bottom color=white]
        (current page.north west) rectangle (current page.south east);
      \node[anchor=center, align=center, text width=0.8\paperwidth]
        at (current page.center)
        {\Huge\bfseries 论文标题\\[1cm]\Large 作者姓名};
    \end{tikzpicture}
  \end{titlepage}%
}
\endinput
```

主文档里按需选择：

```latex
\documentclass{article}

\usepackage{body}        % 你已有的正文样式
\usepackage{cover-tikz}  % 想用哪个封面就加载哪个

\begin{document}
\makecovertikz
% 正文...
\end{document}
```

如果换封面，只改一行：

```latex
%\usepackage{cover-simple}
\usepackage{cover-tikz}
```

然后调用对应命令：

```latex
%\makecoversimple
\makecovertikz
```

### 注意事项

1. **不要多个封面包都定义同一个 `\makecover`**  
   如果都定义 `\makecover`，同时加载会冲突。建议每个包用唯一命令，如 `\makecoversimple`、`\makecovertikz`。  
   或者统一接口但只加载一个包：每个包都定义 `\makecover`，主文档只 `\usepackage` 其中一个。

2. **封面包不要自动输出封面**  
   只在 `.sty` 中定义命令，由主文档调用，避免导言区或加载时意外插页。

3. **图片路径要小心**  
   `\includegraphics{figures/logo.png}` 的路径通常相对于主 `.tex` 文件。建议统一用 `figures/` 目录，或在封面包中设 `\graphicspath{{figures/}}`。

4. **和已有 `body.sty` 的兼容性**  
   一般先加载 `body` 再加载封面包没问题。若封面包修改了字体、颜色、页面尺寸，尽量在 `titlepage` 环境内局部设置，避免影响正文。

5. **可选：用一个封面包带选项**  
   如果不想建很多文件，也可以做一个 `mycover.sty`：

   ```latex
   \DeclareOption{simple}{\newcommand{\makecover}{\makecoversimple}}
   \DeclareOption{tikz}{\newcommand{\makecover}{\makecovertikz}}
   \ProcessOptions\relax
   ```

   主文档写：

   ```latex
   \usepackage[simple]{mycover}
   % 或 \usepackage[tikz]{mycover}
   \makecover
   ```

6. **避免重复加载冲突**  
   多个封面包如果都 `\RequirePackage{tikz}` 没问题，LaTeX 会处理；但自定义命令名、长度变量名最好加前缀，如 `\coversimple@title`。

总结：**可以，而且推荐这么做**。最稳妥的方式是：每个封面一个 `.sty`，每个包定义唯一命名的 `\makecoverxxx` 命令，主文档通过选择 `\usepackage{...}` 和对应命令来切换封面。





---

> 回到最初的问题，请给我封面定制的教程，之前你提到的内容的链接都给我

---

回到封面定制本身。结合你“好看”且“最终写入 `.sty`”的目标，下面把三条最实用的技术路径梳理出来，每条都附上 B 站教程链接和可直接放入封面包的核心代码骨架。

---

### 路径一：`titlepage` 环境（最标准，适合信息规整的封面）

`titlepage` 是 LaTeX 自带环境，会自动清除页眉页脚、不显示页码，结束后把页码重置为 1。它的优势是稳定、兼容性好，适合需要严格对齐信息（标题、作者、学号、导师、日期）的学位论文封面。

**核心骨架**（可直接放入 `.sty`）：

```latex
\newcommand{\makecoversimple}{%
  \begin{titlepage}
    \centering
    \vspace*{2cm}
    {\Huge\bfseries 论文标题\par}
    \vspace{2cm}
    {\Large 作者姓名\par}
    \vfill
    {\large 单位名称\par}
    {\large \today\par}
  \end{titlepage}%
}
```

**B 站教程**：

- **《优雅写毕设-10*-论文封面优化》**：https://www.bilibili.com/opus/885010421169258563 
    这篇的重点不是“画得花哨”，而是**用表格做信息对齐**：插入无框线表格，第一列放项目名（设置为“分散对齐”），第二列逐个设置下框线来填写内容，彻底避免“下划线长短不一、多行对不齐”的高血压问题。另一个技巧是**用段落间距替代反复回车**，在页面设置中打开网格线辅助查行数。如果你的封面有大量“姓名：____”“学号：____”式条目，这套方法会让版式立刻规整。

- 另一个基础视频（约 2 分 20 秒处讲“封面制作”）：https://www.bilibili.com/video/BV12W4y117ak/ 

如果使用 `titlepage`，注意**不要在环境内再调用 `\maketitle`**，否则可能与页码重置机制冲突；如果同时用了 `hyperref` 出现重复页码警告，可以在 `titlepage` 之前设 `\setcounter{page}{0}` 来解决。


### 路径二：TikZ 纯代码绘图（最灵活，最容易做出“好看”的效果）

TikZ 可以让你像画布一样，在页面的任意坐标放置色块、线条、圆形和文字，是实现渐变背景、几何装饰、侧边色带的利器。核心是 `remember picture, overlay` 配合 `current page` 节点，忽略正常文本流，直接把内容“叠”在整页上。

**核心骨架**（放入 `.sty`，需 `\RequirePackage{tikz}` 和 `\usetikzlibrary{calc}`）：

```latex
\newcommand{\makecovertikz}{%
  \begin{titlepage}
    \begin{tikzpicture}[remember picture, overlay]
      % 背景渐变
      \shade[top color=blue!15, bottom color=white]
        (current page.north west) rectangle (current page.south east);
      % 左上装饰圆
      \fill[blue!40, opacity=0.5]
        (\((current page.north west)+(2.5,-2.5)\)) circle (2.5cm);
      % 底部色带
      \fill[blue!70]
        (current page.south west) rectangle ([yshift=1.2cm]current page.south east);
      % 标题与作者（绝对定位）
      \node[anchor=center, align=center, text width=0.8\paperwidth]
        at (\((current page.center)+(0,2)\))
        {\Huge\bfseries 论文标题\par};
      \node[anchor=center] at (\((current page.center)+(0,-1.5)\))
        {\Large 作者姓名};
    \end{tikzpicture}
  \end{titlepage}%
}
```

**B 站教程**：

- **《LaTeX 直播之六 - TiKZ 绘图基础入门》系列**：https://www.bilibili.com/video/BV1U54y167KB/ 
    该系列中直接包含一个分 P：**“教你用 TikZ 制作好看的封面页”**。建议先看“TiKZ 基础绘图入门（lshort 绘图部分）”，掌握坐标、基本图形和节点定位，再跳到封面专题，就能理解封面代码里每一行在做什么。

- **《Unlocking LaTeX Graphics 解密LaTeX绘图（介绍TikZ）》**：https://www.bilibili.com/video/BV1kA411T7kF（搜索结果显示的视频，可作为 TikZ 系统学习的补充）

**代码参考**：GitHub 上有一个**纯 TikZ 浅色手绘风格封面**的完整源码（`cover.tex`），使用 `standalone` 文档类单独编译封面，适合直接对照学习节点定位、装饰线条和配色写法：https://github.com/xlite-dev/lihang-notes/blob/main/cover.tex 


### 路径三：`titlepages` 宏包（“站在巨人肩膀上”，直接借用 24+ 种成熟版式）

如果你不想从零设计，`titlepages` 宏包提供了**超过两打（24+）封面设计的完整 LaTeX 源码**，灵感来自各类已出版的书籍和学位论文，你可以把其中喜欢的版式抽出来，改写后放进自己的 `.sty`。

**使用方式**：

1. 到 CTAN 下载 `titlepages` 的示例文档（`titlepages.pdf` 或示例压缩包），浏览所有封面样式；
2. 找到中意的版式后，把对应的代码段复制到你自己的封面包中；
3. 将示例中的标题、作者、机构等硬编码文字替换为 `\newcommand` 定义的变量，或直接改为你需要的固定内容。

宏包本身不“锁死”你的样式，它本质上是**可复用的代码模板集**，非常适合作为自定义封面的起点。官方页面：https://ctan.org/pkg/titlepages。


### 封装进 `.sty` 的要点（衔接你已有的正文包）

你已经有一个正文 `.sty`，封面包的封装原则保持不变：

**一个封面 = 一个 `.sty` + 一个唯一命名的命令**。例如 `cover-tikz.sty` 定义 `\makecovertikz`，`cover-titlepages.sty` 定义 `\makecovertitlepages`。主文档中按需加载：

```latex
\usepackage{body}          % 你的正文样式
\usepackage{cover-tikz}    % 选择当前需要的封面
\begin{document}
\makecovertikz
% 正文...
```

切换封面时，只改 `\usepackage` 行和对应的封面命令即可，不会影响正文样式。封面包内部用到的 `tikz`、`graphicx` 等依赖，统一用 `\RequirePackage` 加载，保证独立可用。


### 建议的学习顺序

1. **先看《优雅写毕设-10》**（B站专栏），掌握信息对齐的基本功——即便你最终用 TikZ，标题、姓名、日期这些文字节点的内容排布仍然需要规整的间距和对齐意识。
2. **再看《LaTeX 直播之六》中的“教你用 TikZ 制作好看的封面页”**，建立“页面即画布”的坐标思维。
3. **打开 `titlepages` 的示例文档浏览一遍**，找到与你审美方向接近的版式，把源码作为改写起点。
4. **把最终代码抽成命令，放进独立的 `.sty`**，在主文档中按需加载。

如果你确定了想走哪条路径（`titlepage` 规整型 / TikZ 设计型 / `titlepages` 改版型），可以继续把具体代码或报错发来，我帮你调。