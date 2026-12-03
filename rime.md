# rime输入引擎

## 输入法基本使用

输入法的切换：

- **Windows**：通常使用 `Win + 空格` 或 `Ctrl + Shift`（取决于系统设置），在任务栏右下角的输入法列表里选中“小狼毫”（Rime 的 Windows 版本）。
- **macOS**：默认是 `Control + 空格`。但 macOS 13 之后，这个快捷键常被聚焦搜索（Spotlight）占用，你需要在“系统设置 > 键盘 > 键盘快捷键 > 输入源”里确认或修改。



输入法内的方案切换：

**默认的通用快捷键是 `Ctrl + ~` `（反引号，通常在 Tab 键上方、数字 1 键的左边）或`F4`**。按下后，屏幕会弹出当前所有已启用方案的列表，用方向键或鼠标点击即可在日语和中文等方案间切换。



 Trime 内置使用 `LanguageKey` ，Trime 的按键文档，`LanguageKey` 的行为是：**短按切换中英文状态，长按则弹出 Rime 的方案选单**。



## 自定义

直接将创建或编辑好的 `trime.custom.yaml` 文件，放到`/storage/emulated/0/Android/data/com.osfans.trime/files/`路径中



## rime可用的日语输入方案

[Rime-Japanese: 使用Rime的日本語入力](https://github.com/DreamAfar/Rime-Japanese)

| 文件名                          | 作用                                                         | 备注                                       |
| :------------------------------ | :----------------------------------------------------------- | :----------------------------------------- |
|**`japanese.schema.yaml`**|整个输入方案的**主配置文件**|必须下载|
|**`japanese.dict.yaml`**|**主词典文件**，负责将假名序列映射到对应的汉字或词语。|必须下载|
| **`japanese.mozc.dict.yaml`**   | 基于 Google **Mozc** 开源词典的词库，是方案的核心词库来源。  | **强烈建议下载**，这是方案宣称的词典基础。 |
| **`japanese.jmdict.dict.yaml`** | 基于 **JMdict** 数据库转换而来的词典，能提供更丰富的词汇覆盖。 | **建议下载**，与 Mozc 词典互补。           |
| **`japanese.kana.dict.yaml`**   | 可能包含**假名**相关的词典或映射表。                         | 通常需要，以完善假名输入体验。             |
| **`japanese.kanji.dict.yaml`**  | 可能包含**汉字**相关的特殊词典或映射表。                     | 通常需要，以完善汉字转换。                 |

还需修改**`default.custom.yaml`**文件

```yaml
patch:
  schema_list:
    - schema: japanese
    # 下面可以保留你已有的其他方案，例如：
    # - schema: luna_pinyin_simp
```



trime对应的**键盘**布局：[HoengSaan/trime-gukwan: 同文輸入法36鍵鍵盤主題 Trime IME 36 Keys Keyboard Theme](https://github.com/HoengSaan/trime-gukwan)（还未正式使用过，还需验证测试）



## 基础设置

### 设置候选词数量（超过默认的5个）

在 `default.custom.yaml` 的 `patch:` 节点下添加或修改 `menu/page_size`。Rime 官方允许的范围通常是 **1～9**，部分发行版可支持到10个。

```yaml
patch:
  "menu/page_size": 9
```



### 按 Shift 键直接输入英文（类似 Windows 自带输入法）

你描述的需求，在 Rime 中通过配置 `ascii_composer/switch_key/Shift_L` 的行为来实现。主要在两个选项中做选择，它们的关键区别在于**输入后是否会自动回到中文状态**：

**方案一：`commit_code`（接近你描述的直接输出）**
按下 Shift 时，会把你**刚刚敲出的原始英文编码原样上屏**，并同时将输入法切换到英文模式。

- 优点：直接输出已输入的字母，不浪费操作。
- 注意：它**不会自动切回中文**，你会停留在英文模式，需要再次按 Shift 或使用其他方式切回。

**方案二：`inline_ascii`（临时英文，自动返回）**
按下 Shift 后进入**临时的英文输入状态**，你继续输入的英文会在回车后上屏，并且**自动复位回到中文状态**。这更适合“只是临时输入几个单词”的场景。

在 `default.custom.yaml` 的 `patch:` 节点下，根据你的偏好二选一：

yaml

```
patch:
  # 方案一：原样上屏已输入的编码，并切换到英文模式
  ascii_composer/switch_key/Shift_L: commit_code
  ascii_composer/switch_key/Shift_R: commit_code  # 也可以只设左Shift

  # 或者方案二：进入临时英文模式，回车后自动回中文
  # ascii_composer/switch_key/Shift_L: inline_ascii
```



（左右 Shift 可以分别设置不同行为，例如实现“左 Shift 切英文，右 Shift 切中文”。）