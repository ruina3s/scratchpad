---

> tikz怎么画向量

---

TikZ 里“画向量”本质上就是画一条带箭头的线段。核心命令是：

```latex
\draw[->] (起点) -- (终点);
```

### 1. 最小例子

```latex
\documentclass[tikz,border=5pt]{standalone}
\begin{document}
\begin{tikzpicture}
  \draw[->] (0,0) -- (2,1) node[midway, above, sloped] {$\vec{v}$};
\end{tikzpicture}
\end{document}
```

其中：

- `->` 表示终点有箭头；
- `<->` 表示两端都有箭头；
- `node[midway, above]` 把标签放在线段中间上方；
- `sloped` 让标签沿向量方向倾斜；
- `$\vec{v}$` 是数学模式下的向量符号。

### 2. 从点 A 到点 B 画向量

```latex
\begin{tikzpicture}
  \coordinate (A) at (0,0);
  \coordinate (B) at (2,1);
  \draw[->, thick, blue] (A) -- (B)
      node[midway, above, sloped] {$\overrightarrow{AB}$};
  \fill (A) circle (1.5pt) node[below left] {$A$};
  \fill (B) circle (1.5pt) node[above right] {$B$};
\end{tikzpicture}
```

### 3. 设置更好看的箭头

推荐加载 `arrows.meta` 库，并使用 `Stealth` 箭头：

```latex
\documentclass[tikz,border=5pt]{standalone}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[>=Stealth, thick]
  \draw[->, blue] (0,0) -- (2,1) node[midway, above, sloped] {$\vec{u}$};
  \draw[->, red]  (0,0) -- (1.5,-1) node[midway, below, sloped] {$\vec{v}$};
\end{tikzpicture}
\end{document}
```

也可以单独指定箭头样式：

```latex
\draw[-{Latex[length=3mm,width=2mm]}] (0,0) -- (2,1);
```

### 4. 向量分解示例

```latex
\documentclass[tikz,border=10pt]{standalone}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[>=Stealth, thick]
  \coordinate (O) at (0,0);
  \coordinate (A) at (2,1.5);
  \coordinate (B) at (2,0);
  \coordinate (C) at (0,1.5);

  % 原向量
  \draw[->, blue, very thick] (O) -- (A)
      node[midway, above, sloped] {$\vec v$};

  % 分量
  \draw[->, red] (O) -- (B) node[midway, below] {$v_x$};
  \draw[->, red] (O) -- (C) node[midway, left] {$v_y$};

  % 虚线辅助线
  \draw[dashed] (B) -- (A);
  \draw[dashed] (C) -- (A);

  \fill (O) circle (1.5pt) node[below left] {$O$};
\end{tikzpicture}
\end{document}
```

### 5. 相对坐标画连续向量

```latex
\begin{tikzpicture}[>=Stealth]
  \draw[->] (0,0) -- ++(2,1);
  \draw[->] (2,1) -- ++(1,-0.5);
\end{tikzpicture}
```

`++(2,1)` 表示相对于当前点偏移 `(2,1)`。

### 6. 三维向量简述

简单三维投影可以这样写：

```latex
\begin{tikzpicture}[
  x={(1cm,0cm)},
  y={(0.5cm,0.5cm)},
  z={(0cm,1cm)}
]
  \draw[->] (0,0,0) -- (1,2,1) node[above] {$\vec v$};
\end{tikzpicture}
```

复杂三维图建议使用 `tikz-3dplot` 或 `pgfplots`。

### 7. 向量场

如果要在网格上画很多向量：

```latex
\begin{tikzpicture}[>=Stealth]
  \foreach \x in {0,...,4}
    \foreach \y in {0,...,3}
      \draw[->] (\x,\y) -- ++(0.4,0.2);
\end{tikzpicture}
```

总结：  
画单个向量用 `\draw[->] (起点) -- (终点);`；加标签用 `node[midway, above] {$\vec v$}`；多个向量用不同颜色和样式；三维或向量场可结合 `tikz-3dplot`、`pgfplots` 或 `\foreach`。





---

> tikz怎么画向量

---

TikZ 里画“向量”本质上就是画一条**带箭头的线段**，核心命令是：

```latex
\draw[->] (起点) -- (终点);
```

## 1. 最小示例

```latex
\documentclass[tikz,border=5pt]{standalone}
\usepackage{tikz}
\usetikzlibrary{arrows.meta} % 推荐，用于漂亮箭头
\begin{document}
\begin{tikzpicture}[>=Stealth, thick]
  \coordinate (O) at (0,0);
  \coordinate (A) at (2,1);

  \draw[->, red] (O) -- (A) node[midway, above] {$\vec v$};

  \node[below left] at (O) {$O$};
\end{tikzpicture}
\end{document}
```

其中：

- `\draw[->]`：画线并加箭头；
- `(O) -- (A)`：从 `O` 到 `A`；
- `node[midway, above] {$\vec v$}`：在线段中间上方加标签；
- `\coordinate`：定义坐标点。

## 2. 常用箭头样式

```latex
\usetikzlibrary{arrows.meta}

\begin{tikzpicture}[>=Stealth]
  \draw[->] (0,0) -- (2,1);
  \draw[->, thick, blue] (0,0) -- (1,2);
  \draw[-{Latex[length=4mm,width=3mm]}, red] (0,0) -- (2,-1);
\end{tikzpicture}
```

常见参数：

```latex
\draw[->, thick, red] (0,0) -- (2,1);
\draw[->, dashed] (0,0) -- (1,1);
\draw[->, >=Stealth] (0,0) -- (2,0);
```

## 3. 向量加法示意

```latex
\documentclass[tikz,border=5pt]{standalone}
\usepackage{tikz}
\usetikzlibrary{arrows.meta,calc}
\begin{document}
\begin{tikzpicture}[>=Stealth, thick]
  \coordinate (O) at (0,0);
  \coordinate (A) at (3,1);
  \coordinate (B) at (1,2);
  \coordinate (C) at ($(A)+(B)$); % C = A + B

  \draw[->, red] (O) -- (A) node[midway, above] {$\vec a$};
  \draw[->, blue] (O) -- (B) node[midway, left] {$\vec b$};

  \draw[->, green!60!black] (O) -- (C)
      node[midway, above right] {$\vec a+\vec b$};

  \draw[dashed] (A) -- (C);
  \draw[dashed] (B) -- (C);
\end{tikzpicture}
\end{document}
```

这里用了 `calc` 库：

```latex
\usetikzlibrary{calc}
\coordinate (C) at ($(A)+(B)$);
```

## 4. 三维向量

简单三维坐标可以直接写 `(x,y,z)`，但更推荐用 `tikz-3dplot`：

```latex
\documentclass[tikz,border=5pt]{standalone}
\usepackage{tikz}
\usepackage{tikz-3dplot}
\usetikzlibrary{arrows.meta}
\begin{document}
\tdplotsetmaincoords{70}{110}
\begin{tikzpicture}[tdplot_main_coords,>=Stealth,thick]
  \draw[->] (0,0,0) -- (2,0,0) node[below] {$x$};
  \draw[->] (0,0,0) -- (0,2,0) node[right] {$y$};
  \draw[->] (0,0,0) -- (0,0,2) node[above] {$z$};

  \draw[->, red] (0,0,0) -- (1,1,1)
      node[above right] {$\vec v$};
\end{tikzpicture}
\end{document}
```

## 5. 小技巧

- 标签位置：`above`、`below`、`left`、`right`、`above right`，或用 `pos=0.7` 控制位置。
- 相对坐标：

```latex
\draw[->] (0,0) -- ++(2,1); % 从当前点出发，画到偏移位置
```

- 极坐标：

```latex
\draw[->] (0,0) -- (30:2); % 角度30，长度2
```

- 如果箭头样式不生效，记得加：

```latex
\usetikzlibrary{arrows.meta}
```

总结：画向量就是：

```latex
\draw[->] (起点) -- (终点) node[midway, above] {$\vec v$};
```

掌握这一句，再加上坐标、颜色、线宽和箭头样式，就能画绝大多数向量图。





---

> 我只需要加粗向量怎么写

---

如果你说的是 **TikZ 里把向量箭头线加粗**，直接在 `\draw` 选项里加 `thick`、`very thick`、`ultra thick` 或 `line width=...`：

```latex
\draw[->, thick] (0,0) -- (2,1);        % 加粗一点
\draw[->, very thick] (0,0) -- (2,1);   % 更粗
\draw[->, ultra thick] (0,0) -- (2,1);  % 很粗
\draw[->, line width=2pt] (0,0) -- (2,1); % 自定义粗细
```

如果你想让整张图里的向量都加粗，可以这样：

```latex
\begin{tikzpicture}[>=Stealth, thick]
  \draw[->] (0,0) -- (2,1);
  \draw[->] (0,0) -- (1,2);
\end{tikzpicture}
```

或者：

```latex
\begin{tikzpicture}[>=Stealth, very thick]
  ...
\end{tikzpicture}
```

如果你说的是 **向量符号本身加粗**，比如 `v` 上面的箭头和字母都加粗，用 `bm` 宏包：

```latex
\usepackage{bm}
...
node[midway, above] {$\bm{\vec{v}}$}
```

或者：

```latex
\usepackage{amsmath}
node[midway, above] {$\boldsymbol{\vec{v}}$}
```

最简单记法：

```latex
\draw[->, very thick] (起点) -- (终点);
```

这就只加粗箭头线，不改别的。





---

> 线条粗了，但箭头不明显怎么改

---

线条加粗后箭头显得小，是因为 **箭头大小和线宽是分开控制的**，`thick` 只加粗线，不会自动放大箭头。需要手动调箭头尺寸。

## 方法 1：用 `arrows.meta` 指定箭头大小（推荐）

```latex
\usetikzlibrary{arrows.meta}

\draw[->, very thick, >={Stealth[length=4mm, width=3mm]}]
  (0,0) -- (2,1);
```

- `length`：箭头长度
- `width`：箭头宽度（张开程度）

线越粗，这两个值就调大一点。

## 方法 2：加 `scale` 整体放大箭头

```latex
\usetikzlibrary{arrows.meta}

\draw[->, very thick, >={Stealth[scale=1.8]}]
  (0,0) -- (2,1);
```

`scale=1.5`～`2` 一般就够明显了。

## 方法 3：直接选更大的箭头样式

```latex
\usetikzlibrary{arrows.meta}

\draw[->, very thick, >={Latex[length=5mm, width=4mm]}] (0,0) -- (2,1);
\draw[->, very thick, >={Triangle[length=5mm, width=4mm]}] (0,0) -- (2,1);
```

常见样式：`Stealth`、`Latex`、`Triangle`、`Triangle[open]`、`Classical TikZ Rightarrow`。

## 方法 4：全局统一设置（图里所有向量都用同一箭头）

```latex
\begin{tikzpicture}[
  >=Stealth,
  every path/.style={very thick},
  >={Stealth[length=4mm, width=3mm]}  % 注意：这样写不合法，见下方说明
]
```

更规范的做法是定义一个样式：

```latex
\tikzset{
  vec/.style={
    ->,
    very thick,
    >={Stealth[length=4mm, width=3mm]}
  }
}

\begin{tikzpicture}
  \draw[vec] (0,0) -- (2,1);
  \draw[vec, red] (0,0) -- (1,2);
\end{tikzpicture}
```

这样所有向量都统一是「粗线 + 大箭头」。

## 推荐组合

线宽和箭头大小的常见搭配：

| 线宽          | 箭头设置                             |
| ------------- | ------------------------------------ |
| `thick`       | `>={Stealth[length=3mm, width=2mm]}` |
| `very thick`  | `>={Stealth[length=4mm, width=3mm]}` |
| `ultra thick` | `>={Stealth[length=5mm, width=4mm]}` |

## 完整例子

```latex
\documentclass[tikz,border=5pt]{standalone}
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}
  \draw[->, very thick, >={Stealth[length=4mm, width=3mm]}, red]
    (0,0) -- (2,1) node[midway, above] {$\vec v$};
\end{tikzpicture}
\end{document}
```

一句话记法：

```latex
\draw[->, very thick, >={Stealth[length=4mm, width=3mm]}] (起点) -- (终点);
```

线加粗的同时，箭头也调大，就不会再“头小身子粗”了。