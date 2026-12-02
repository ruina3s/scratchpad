---

> 我打算把常用的LATEX语法记录成表方便查看，帮我梳理一下初高中数学会用到的用md格式梳理出来

---

下面按“初高中数学常用”整理成 Markdown 表格。  
说明：源码一般放在 `$...$`（行内）或 `$$...$$`（独立公式）中；表格里的“效果”列需要支持 MathJax/KaTeX 的 Markdown 才能渲染。为避免表格竖线冲突，绝对值等写作 `\lvert...\rvert`，你平时也可直接写 `|...|`。

## 一、公式模式与基本结构

| 用途     | LaTeX 源码                                                  | 效果                                                        |
| -------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| 行内公式 | `$a^2+b^2=c^2$`                                             | $a^2+b^2=c^2$                                               |
| 独立公式 | `$$a^2+b^2=c^2$$`                                           | $$a^2+b^2=c^2$$                                             |
| 多行对齐 | `\begin{aligned} a&=b+c \\ d&=e+f \end{aligned}`            | $\begin{aligned} a&=b+c \\ d&=e+f \end{aligned}$            |
| 分段函数 | `f(x)=\begin{cases} x^2, & x\ge 0 \\ -x, & x<0 \end{cases}` | $f(x)=\begin{cases} x^2, & x\ge 0 \\ -x, & x<0 \end{cases}$ |
| 插入文本 | `\text{当 }x>0\text{ 时}`                                   | $\text{当 }x>0\text{ 时}$                                   |

## 二、上下标、分数、根式

| 用途       | LaTeX 源码             | 效果                   |
| ---------- | ---------------------- | ---------------------- |
| 上标       | `x^2`、`x^{2n}`        | $x^2$、$x^{2n}$        |
| 下标       | `a_1`、`a_{n+1}`       | $a_1$、$a_{n+1}$       |
| 上下标同时 | `x_i^2`、`a_{n+1}^{2}` | $x_i^2$、$a_{n+1}^{2}$ |
| 分数       | `\frac{a}{b}`          | $\frac{a}{b}$          |
| 大型分数   | `\dfrac{a}{b}`         | $\dfrac{a}{b}$         |
| 平方根     | `\sqrt{x}`             | $\sqrt{x}$             |
| n 次根     | `\sqrt[n]{x}`          | $\sqrt[n]{x}$          |
| 乘号       | `\times`、`\cdot`      | $\times$、$\cdot$      |
| 除号       | `\div`                 | $\div$                 |
| 正负号     | `\pm`、`\mp`           | $\pm$、$\mp$           |

## 三、括号、绝对值、取整

| 用途       | LaTeX 源码                                      | 效果                         |
| ---------- | ----------------------------------------------- | ---------------------------- |
| 圆括号     | `(a+b)`                                         | $(a+b)$                      |
| 方括号     | `[a+b]`                                         | $[a+b]$                      |
| 花括号     | `\{a+b\}`                                       | $\{a+b\}$                    |
| 自适应括号 | `\left( \frac{a}{b} \right)`                    | $\left( \frac{a}{b} \right)$ |
| 绝对值     | `\lvert x \rvert` 或 `\left\vert x \right\vert` | $\lvert x \rvert$            |
| 范数       | `\lVert x \rVert`                               | $\lVert x \rVert$            |
| 向下取整   | `\lfloor x \rfloor`                             | $\lfloor x \rfloor$          |
| 向上取整   | `\lceil x \rceil`                               | $\lceil x \rceil$            |
| 区间       | `(a,b)`、`[a,b]`、`[a,b)`                       | $(a,b)$、$[a,b]$、$[a,b)$    |

## 四、集合与逻辑

| 用途                 | LaTeX 源码                               | 效果                                     |
| -------------------- | ---------------------------------------- | ---------------------------------------- |
| 属于 / 不属于        | `\in`、`\notin`                          | $\in$、$\notin$                          |
| 子集 / 真子集        | `\subseteq`、`\subsetneq`                | $\subseteq$、$\subsetneq$                |
| 并集 / 交集          | `\cup`、`\cap`                           | $\cup$、$\cap$                           |
| 空集                 | `\varnothing` 或 `\emptyset`             | $\varnothing$、$\emptyset$               |
| 集合描述             | `\{x \mid x>0\}`                         | $\{x \mid x>0\}$                         |
| 实数 / 整数 / 自然数 | `\mathbb{R}`、`\mathbb{Z}`、`\mathbb{N}` | $\mathbb{R}$、$\mathbb{Z}$、$\mathbb{N}$ |
| 有理数 / 复数        | `\mathbb{Q}`、`\mathbb{C}`               | $\mathbb{Q}$、$\mathbb{C}$               |
| 任意 / 存在          | `\forall`、`\exists`                     | $\forall$、$\exists$                     |
| 且 / 或 / 非         | `\land`、`\lor`、`\neg`                  | $\land$、$\lor$、$\neg$                  |
| 推出 / 等价          | `\Rightarrow`、`\Leftrightarrow`         | $\Rightarrow$、$\Leftrightarrow$         |
| 补集                 | `\complement_U A` 或 `\overline{A}`      | $\complement_U A$、$\overline{A}$        |
| 因为 / 所以          | `\because`、`\therefore`                 | $\because$、$\therefore$                 |

## 五、函数、三角、指数对数

| 用途               | LaTeX 源码                            | 效果                                  |
| ------------------ | ------------------------------------- | ------------------------------------- |
| 函数               | `f(x)`、`f\colon A\to B`              | $f(x)$、$f\colon A\to B$              |
| 正弦 / 余弦 / 正切 | `\sin x`、`\cos x`、`\tan x`          | $\sin x$、$\cos x$、$\tan x$          |
| 余切 / 正割 / 余割 | `\cot x`、`\sec x`、`\csc x`          | $\cot x$、$\sec x$、$\csc x$          |
| 反三角             | `\arcsin x`、`\arccos x`、`\arctan x` | $\arcsin x$、$\arccos x$、$\arctan x$ |
| 角度               | `30^\circ`、`\theta`                  | $30^\circ$、$\theta$                  |
| 对数               | `\log_a b`、`\ln x`、`\lg x`          | $\log_a b$、$\ln x$、$\lg x$          |
| 指数               | `a^x`、`e^x`                          | $a^x$、$e^x$                          |
| 不等号             | `\ne`、`\le`、`\ge`、`\approx`        | $\ne$、$\le$、$\ge$、$\approx$        |
| 恒等               | `\equiv`                              | $\equiv$                              |
| 无穷               | `\infty`                              | $\infty$                              |

## 六、数列、极限、导数、积分

| 用途     | LaTeX 源码                                      | 效果                                            |
| -------- | ----------------------------------------------- | ----------------------------------------------- |
| 数列     | `\{a_n\}`                                       | $\{a_n\}$                                       |
| 通项     | `a_n=a_1+(n-1)d`                                | $a_n=a_1+(n-1)d$                                |
| 求和     | `\sum_{i=1}^n a_i`                              | $\sum_{i=1}^n a_i$                              |
| 连乘     | `\prod_{i=1}^n a_i`                             | $\prod_{i=1}^n a_i$                             |
| 极限     | `\lim_{n\to\infty} a_n`                         | $\lim_{n\to\infty} a_n$                         |
| 导数     | `f'(x)`、`\frac{dy}{dx}`                        | $f'(x)$、$\frac{dy}{dx}$                        |
| 导数定义 | `\lim_{\Delta x\to 0}\frac{\Delta y}{\Delta x}` | $\lim_{\Delta x\to 0}\frac{\Delta y}{\Delta x}$ |
| 定积分   | `\int_a^b f(x)\,\mathrm{d}x`                    | $\int_a^b f(x)\,\mathrm{d}x$                    |
| 微分     | `\mathrm{d}x`、`\Delta x`                       | $\mathrm{d}x$、$\Delta x$                       |

## 七、几何与向量

| 用途        | LaTeX 源码                               | 效果                                   |
| ----------- | ---------------------------------------- | -------------------------------------- |
| 向量        | `\vec{a}`、`\overrightarrow{AB}`         | $\vec{a}$、$\overrightarrow{AB}$       |
| 模          | `\lvert \vec{a} \rvert`                  | $\lvert \vec{a} \rvert$                |
| 点乘        | `\vec{a}\cdot\vec{b}`                    | $\vec{a}\cdot\vec{b}$                  |
| 角          | `\angle ABC`                             | $\angle ABC$                           |
| 三角形      | `\triangle ABC`                          | $\triangle ABC$                        |
| 平行 / 垂直 | `\parallel`、`\perp`                     | $\parallel$、$\perp$                   |
| 相似 / 全等 | `\sim`、`\cong`                          | $\sim$、$\cong$                        |
| 弧          | `\widehat{AB}` 或 `\overset{\frown}{AB}` | $\widehat{AB}$、$\overset{\frown}{AB}$ |
| 点坐标      | `A(x_1,y_1)`                             | $A(x_1,y_1)$                           |

## 八、统计、概率、排列组合

| 用途        | LaTeX 源码                         | 效果                             |
| ----------- | ---------------------------------- | -------------------------------- |
| 组合数      | `\mathrm{C}_n^m` 或 `\binom{n}{m}` | $\mathrm{C}_n^m$、$\binom{n}{m}$ |
| 排列数      | `\mathrm{A}_n^m`                   | $\mathrm{A}_n^m$                 |
| 阶乘        | `n!`                               | $n!$                             |
| 概率        | `P(A)`                             | $P(A)$                           |
| 条件概率    | `P(A\mid B)`                       | $P(A\mid B)$                     |
| 期望 / 方差 | `E(X)`、`D(X)`                     | $E(X)$、$D(X)$                   |
| 平均数      | `\overline{x}`                     | $\overline{x}$                   |
| 正态分布    | `N(\mu,\sigma^2)`                  | $N(\mu,\sigma^2)$                |

## 九、矩阵、方程组

| 用途   | LaTeX 源码                                     | 效果                                           |
| ------ | ---------------------------------------------- | ---------------------------------------------- |
| 矩阵   | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` | $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ |
| 行列式 | `\begin{vmatrix} a & b \\ c & d \end{vmatrix}` | $\begin{vmatrix} a & b \\ c & d \end{vmatrix}$ |
| 方程组 | `\begin{cases} x+y=1 \\ x-y=0 \end{cases}`     | $\begin{cases} x+y=1 \\ x-y=0 \end{cases}$     |

## 十、常用希腊字母

| 源码      | 效果      | 源码      | 效果      |
| --------- | --------- | --------- | --------- |
| `\alpha`  | $\alpha$  | `\beta`   | $\beta$   |
| `\gamma`  | $\gamma$  | `\delta`  | $\delta$  |
| `\theta`  | $\theta$  | `\lambda` | $\lambda$ |
| `\mu`     | $\mu$     | `\pi`     | $\pi$     |
| `\rho`    | $\rho$    | `\sigma`  | $\sigma$  |
| `\varphi` | $\varphi$ | `\omega`  | $\omega$  |
| `\Delta`  | $\Delta$  | `\Omega`  | $\Omega$  |

## 易错点提醒

1. 多字符上下标要加花括号：`x^{10}`、`a_{n+1}`，不要写 `x^10`、`a_n+1`。  
2. 函数名要用 `\sin`、`\cos`、`\log`、`\ln`，否则会显示成斜体变量。  
3. 集合描述用 `\mid`：`\{x \mid x>0\}`，不要直接用竖线。  
4. 绝对值可写 `\lvert x \rvert` 或 `\left| x \right|`，表格中推荐前者。  
5. 换行用 `\\`，对齐用 `&`，常用于 `aligned`、`cases`、矩阵。  
6. 文本要放在 `\text{...}` 中，例如 `\text{当 }x>0\text{ 时}`。  
7. 空集常用 `\varnothing`，也可用 `\emptyset`。





---

> 重新编排顺序，我打算做成一个小册子页数大概8页以内，希望结构合理些，生成每页内容

---

下面按 **8 页以内**重新编排，适合做小册子。每页用 `---` 分隔，可直接复制到 Markdown；打印时若某页偏长，可删去“提示”行或缩小字号。

## 小册子结构总览

| 页   | 主题                             |
| ---- | -------------------------------- |
| 1    | 基础与公式环境                   |
| 2    | 括号、绝对值、取整、区间         |
| 3    | 集合与逻辑                       |
| 4    | 函数、三角、指数对数             |
| 5    | 数列、极限、导数、积分           |
| 6    | 几何、向量、解析几何             |
| 7    | 概率统计、排列组合               |
| 8    | 矩阵、方程组、希腊字母、易错速查 |

---

## 第1页 · 基础与公式环境

| 用途        | LaTeX 源码                                                   |
| ----------- | ------------------------------------------------------------ |
| 行内公式    | `$a^2+b^2=c^2$`                                              |
| 独立公式    | `$$a^2+b^2=c^2$$`                                            |
| 多行对齐    | `\begin{aligned} a&=b+c \\ d&=e+f \end{aligned}`             |
| 分段函数    | `f(x)=\begin{cases} x^2, & x\ge 0 \\ -x, & x<0 \end{cases}`  |
| 插入文本    | `\text{当 }x>0\text{ 时}`                                    |
| 换行        | `\\`                                                         |
| 对齐点      | `&`                                                          |
| 常用空格    | `\,`、`\quad`、`\qquad`                                      |
| 乘号 / 点乘 | `\times`、`\cdot`                                            |
| 除号 / 正负 | `\div`、`\pm`、`\mp`                                         |
| 上标        | `x^2`、`x^{2n}`                                              |
| 下标        | `a_1`、`a_{n+1}`                                             |
| 上下标同时  | `x_i^2`、`a_{n+1}^{2}`                                       |
| 分数        | `\frac{a}{b}`、`\dfrac{a}{b}`                                |
| 根式        | `\sqrt{x}`、`\sqrt[n]{x}`                                    |
| 提示        | 多字符上下标必须加 `{}`；函数名用 `\sin`、`\cos`、`\log`、`\ln` |

---

## 第2页 · 括号、绝对值、取整、区间

| 用途       | LaTeX 源码                                                   |
| ---------- | ------------------------------------------------------------ |
| 圆括号     | `(a+b)`                                                      |
| 方括号     | `[a+b]`                                                      |
| 花括号     | `\{a+b\}`                                                    |
| 自适应括号 | `\left( \frac{a}{b} \right)`                                 |
| 绝对值     | `\lvert x \rvert` 或 `\left\vert x \right\vert`              |
| 范数       | `\lVert x \rVert`                                            |
| 向下取整   | `\lfloor x \rfloor`                                          |
| 向上取整   | `\lceil x \rceil`                                            |
| 区间       | `(a,b)`、`[a,b]`、`[a,b)`                                    |
| 比较符号   | `= \ne < > \le \ge \approx \equiv`                           |
| 无穷       | `\infty`                                                     |
| 正负       | `\pm \mp`                                                    |
| 提示       | 表格中绝对值建议写 `\lvert...\rvert`，避免和 Markdown 表格竖线冲突 |

---

## 第3页 · 集合与逻辑

| 用途                 | LaTeX 源码                               |
| -------------------- | ---------------------------------------- |
| 属于 / 不属于        | `\in`、`\notin`                          |
| 子集 / 真子集        | `\subseteq`、`\subsetneq`                |
| 并集 / 交集          | `\cup`、`\cap`                           |
| 空集                 | `\varnothing`、`\emptyset`               |
| 集合描述             | `\{x \mid x>0\}`                         |
| 实数 / 整数 / 自然数 | `\mathbb{R}`、`\mathbb{Z}`、`\mathbb{N}` |
| 有理数 / 复数        | `\mathbb{Q}`、`\mathbb{C}`               |
| 补集                 | `\complement_U A`、`\overline{A}`        |
| 任意 / 存在          | `\forall`、`\exists`                     |
| 且 / 或 / 非         | `\land`、`\lor`、`\neg`                  |
| 推出 / 等价          | `\Rightarrow`、`\Leftrightarrow`         |
| 因为 / 所以          | `\because`、`\therefore`                 |
| 提示                 | 集合描述用 `\mid`，不要直接写 `|`        |

---

## 第4页 · 函数、三角、指数对数

| 用途               | LaTeX 源码                                                   |
| ------------------ | ------------------------------------------------------------ |
| 函数               | `f(x)`、`f\colon A\to B`                                     |
| 正弦 / 余弦 / 正切 | `\sin x`、`\cos x`、`\tan x`                                 |
| 余切 / 正割 / 余割 | `\cot x`、`\sec x`、`\csc x`                                 |
| 反三角             | `\arcsin x`、`\arccos x`、`\arctan x`                        |
| 角度               | `30^\circ`、`\theta`                                         |
| 对数               | `\log_a b`、`\ln x`、`\lg x`                                 |
| 指数               | `a^x`、`e^x`                                                 |
| 常用常数           | `\pi`、`e`、`\infty`                                         |
| 提示               | 函数名必须用 `\sin`、`\cos`、`\log`、`\ln`，否则会显示成变量斜体 |

---

## 第5页 · 数列、极限、导数、积分

| 用途     | LaTeX 源码                                      |
| -------- | ----------------------------------------------- |
| 数列     | `\{a_n\}`                                       |
| 通项     | `a_n=a_1+(n-1)d`                                |
| 求和     | `\sum_{i=1}^n a_i`                              |
| 连乘     | `\prod_{i=1}^n a_i`                             |
| 极限     | `\lim_{n\to\infty} a_n`                         |
| 导数     | `f'(x)`、`\frac{dy}{dx}`                        |
| 导数定义 | `\lim_{\Delta x\to 0}\frac{\Delta y}{\Delta x}` |
| 定积分   | `\int_a^b f(x)\,\mathrm{d}x`                    |
| 微分     | `\mathrm{d}x`、`\Delta x`                       |
| 提示     | 积分、微分中的 d 常用 `\mathrm{d}` 保持正体     |

---

## 第6页 · 几何、向量、解析几何

| 用途        | LaTeX 源码                                      |
| ----------- | ----------------------------------------------- |
| 向量        | `\vec{a}`、`\overrightarrow{AB}`                |
| 向量模      | `\lvert \vec{a} \rvert`                         |
| 点乘        | `\vec{a}\cdot\vec{b}`                           |
| 角          | `\angle ABC`                                    |
| 三角形      | `\triangle ABC`                                 |
| 平行 / 垂直 | `\parallel`、`\perp`                            |
| 相似 / 全等 | `\sim`、`\cong`                                 |
| 弧          | `\widehat{AB}` 或 `\overset{\frown}{AB}`        |
| 点坐标      | `A(x_1,y_1)`                                    |
| 直线        | `y=kx+b`                                        |
| 圆          | `(x-a)^2+(y-b)^2=r^2`                           |
| 提示        | 向量用 `\vec{}`，有向线段用 `\overrightarrow{}` |

---

## 第7页 · 概率统计、排列组合

| 用途        | LaTeX 源码                         |
| ----------- | ---------------------------------- |
| 组合数      | `\mathrm{C}_n^m` 或 `\binom{n}{m}` |
| 排列数      | `\mathrm{A}_n^m`                   |
| 阶乘        | `n!`                               |
| 概率        | `P(A)`                             |
| 条件概率    | `P(A\mid B)`                       |
| 期望 / 方差 | `E(X)`、`D(X)`                     |
| 平均数      | `\overline{x}`                     |
| 正态分布    | `N(\mu,\sigma^2)`                  |
| 标准差      | `\sigma`、`s`                      |
| 提示        | 条件概率用 `\mid`，避免竖线冲突    |

---

## 第8页 · 矩阵、方程组、希腊字母、易错速查

| 用途         | LaTeX 源码                                                   |
| ------------ | ------------------------------------------------------------ |
| 矩阵         | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}`               |
| 行列式       | `\begin{vmatrix} a & b \\ c & d \end{vmatrix}`               |
| 方程组       | `\begin{cases} x+y=1 \\ x-y=0 \end{cases}`                   |
| 常用希腊字母 | `\alpha \beta \gamma \delta \theta \lambda \mu \pi \rho \sigma \varphi \omega \Delta \Omega` |
| 易错1        | 多字符上下标要加 `{}`：`x^{10}`、`a_{n+1}`                   |
| 易错2        | 函数名用 `\sin`、`\cos`、`\log`、`\ln`                       |
| 易错3        | 集合描述用 `\mid`：`\{x \mid x>0\}`                          |
| 易错4        | 绝对值用 `\lvert x \rvert` 或 `\left\vert x \right\vert`     |
| 易错5        | 换行用 `\\`，对齐用 `&`                                      |
| 易错6        | 文本放 `\text{...}`                                          |
| 易错7        | 空集用 `\varnothing`，也可用 `\emptyset`                     |

---

**打印建议**：每页之间用 `---` 分隔；若用 Pandoc、LaTeX 等生成 PDF，可把每页之间的 `---` 换成 `\newpage`。8 页双面打印正好 4 张纸。