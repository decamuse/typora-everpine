---
title: Everpine 主题示例
author: Decamuse
---

# 一级标题 h1（亮绿）

[TOC]

## 文本样式

正文段落。**加粗暖黄**、***粗斜体***、*斜体不染色*、~~删除线弱化~~、`行内代码泡沫青chip`、[超链接绿色](https://typora.io)、自动链接 <https://typora.io>、[文内锚点](#表格)、<kbd>Ctrl</kbd>+<kbd>D</kbd> 键帽、==mark 高亮暖黄底==、上标 X^2^ 与下标 H~2~O、表情符号 :smile:。

脚注引用 [^note]、长文本脚注 [^long]、含链接与代码的脚注 [^rich]、含公式的脚注 [^math]。



### 三级标题 h3（青）

#### 四级标题 h4（紫）

##### 五级标题 h5（橙）

###### 六级标题 h6（灰绿小标签）

## 列表

- 无序列表一级（青绿符号）
  - 无序列表二级（方块）
    - 无序列表三级（空心圆）
- 第二项：条目文字保持正文色，仅符号着色
- 第三项含行内元素：**加粗**、`代码`、[链接](https://typora.io)、==高亮==、 $a^2 + b^2 = c^2$ 、脚注 [^note]

1. 有序列表一级（橙符号）
2. 第二项
   1. 嵌套有序二级
   2. 嵌套有序二级第二项
3. 第三项下方是嵌套的无序列表
   - 嵌套无序
   - 嵌套无序第二项

1. 有序列表中的待办事项：
   - [ ] 列表内未完成任务
   - [x] 列表内已完成任务

- [ ] 任务列表未完成
- [x] 任务列表已完成（亮绿勾）

## 引用与警告框

> 普通引用：灰绿边条加浅底加圆角加阴影。行内元素：**加粗**、*斜体*、~~删除线~~、`行内代码`、[链接](https://typora.io)、==高亮==、<kbd>Ctrl</kbd>+<kbd>D</kbd>、$E = mc^2$。

> [!NOTE]
> note：蓝色系提示。

> [!TIP]
> tip：主绿提示。警告框内的**加粗**、`行内代码`、[链接](https://typora.io)、==高亮== 换用与框底相配的颜色。

> [!IMPORTANT]
> important：紫色提示。

> [!WARNING]
> warning：暖黄提示，框内含代码块：
>
> ```javascript
> const alert = true;
> ```

> [!CAUTION]
> caution：灰红提示，框内含表格：

> 引用内含代码块：
>
> ```shell
> netstat -ano | findstr :443
> ```

> 引用内含表格：
>
> | 列一         | 列二 |
> | :----------- | ---: |
> | 引用内单元格 |   42 |

安装 typora_plugin 并启用 callouts 插件后，非标准类型的警告框按语义着色。未安装插件时，下面三块显示为普通引用块。

> [!info]
> info：由 callouts 插件渲染，取蓝色系。

> [!success]
> success：由 callouts 插件渲染，取绿色系。

> [!test]
> test：未登记的类型，由 callouts 插件渲染为中性淡染。

## 表格

蓝色系表头，列对齐跟随标记（左对齐、右对齐、居中）：

| 命令 | 说明 | 端口 | 状态 |
|:---|:---|---:|:---:|
| `netstat -ano` | 查看连接与进程映射 | 445 | 启用 |
| `route print` | 查看路由表，说明文字较长时在单元格内换行 | 150 | 禁用 |
| `tasklist /svc` | 服务与进程对照，含 **加粗** 与 [链接](https://typora.io) | 135 | 启用 |

| 序号 | 名称 | 数值 |
|:--:|:--:|:--:|
| 1 | alpha | 12 |
| 2 | bravo | 7 |
| 3 | charlie | 30 |
| 4 | delta | 4 |
| 5 | echo | 19 |
| 6 | foxtrot | 25 |
| 7 | golf | 3 |

## 代码块

JavaScript 代码块（六色族 token）：

```javascript
// 求和函数：返回两数之和
function sum(a, b) {
  const total = a + b;
  return total;
}

const n = 10;
let name = "everpine";
class Theme {}
document.title = name;
if (n > 5) console.log(name);
console.log(sum(n, 20));
```

Mermaid 流程图：

```mermaid
flowchart LR
    A[开始] --> B{端口被占用?}
    B -- 是 --> C[查找 PID]
    C --> D[结束进程]
    B -- 否 --> E[直接启动]
    D --> E
```

Mermaid 时序图：

```mermaid
sequenceDiagram
    participant App as 应用
    participant Collector as 采集器
    App->>Collector: 上报 Span
    Collector-->>App: 确认收到
    Note over Collector: 批量写出
```

bash 代码块（与所有代码块同色同 token）：

```bash
# 查看端口占用（-ano 显示全部连接与 PID）
netstat -ano | findstr :443
tasklist /fi "PID eq 4456"
```

Python 代码块：

```python
def verify(path: str) -> bool:
    """校验文件编码是否为 UTF-8。"""
    with open(path, "rb") as f:
        raw = f.read()
    return raw.decode("utf-8") is not None

COUNT = 42
```

未指定语言的代码块：

```
plain text block
第二行，无语法着色
```

## 数学公式

行内公式 $E = mc^2$ 与块级公式：

$$
\int_{0}^{1} x^2 \, dx = \frac{1}{3}
$$
矩阵与行列式：

$$
A = \begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{pmatrix}
$$
多行推导（按等号对齐）：

$$
\begin{aligned} \nabla \cdot \mathbf{E} &= \frac{\rho}{\varepsilon_0} \\ \nabla \cdot \mathbf{B} &= 0 \\ \nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \end{aligned}
$$
分段函数与极限：

$$
g(x) = \begin{cases} \dfrac{\sin x}{x}, & x \neq 0 \\[2ex] 1, & x = 0 \end{cases} \qquad \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e
$$


## 图片

![]()

带图片的段落，验证图片投影与圆角：

![纯白样张](./assets/white.png)

![纯黑样张](./assets/black.png)

![同底色样张](./assets/samebg.png)

## 分隔线与脚注

分隔线的常见用法有两类：一类在正文中分隔两个不设标题的话题块；另一类放在文末，把正文与脚注定义区隔开。

---

此处是一个独立话题块：提示、备注或与上下文衔接不紧密的内容都可以这样放置。分隔线在这里的作用是划出临时边界，不改变文档的标题层级。

---

文末分隔示例，最后一条分隔线之后的区域属于脚注定义列表：分隔线以上是正文，以下是脚注，两者视觉层级分离，脚注区请勿书写正文。

---

这里是脚注的正文说明 [^note]，同一注释的第二次引用 [^note]。

[^note]: 脚注内容：验证脚注区与回链样式。
[^long]: 长文本脚注：这条脚注的文字足够长，用于验证悬停预览卡在最大宽度处换行的排版效果，纸面上的行距与留白以此为准，再补一段文字让它超过两行，观察换行后的边缘对齐。
[^rich]: 含富文本的脚注：验证 [外部链接](https://typora.io)、`行内代码`、*斜体不染色*、~~删除线弱化~~、<kbd>Ctrl</kbd>+<kbd>D</kbd> 键帽、==mark 高亮暖黄底== 与 **加粗** 在悬停预览卡内的样式。
[^math]: 含公式的脚注：验证悬停预览卡内 $E = mc^2$ 的主题绿渲染。

