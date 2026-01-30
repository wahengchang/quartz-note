# Technical Spec: Implicit 2-Column Syntax

## 1. 概要 (Overview)
**目标**: 简化分栏语法，移除显式的 `:::row` 容器。
**核心逻辑**: 插件应自动识别连续的 `:::col` 块，并在渲染时将它们“分组”到一个 CSS Grid 容器中。

## 2. 语法规范 (Syntax Specification)

### 2.1 输入 (Markdown)
用户只需连续书写 `:::col` 即可。

```markdown
普通段落文本...

:::col
### 左侧 (Column A)
内容 A
:::

:::col
### 右侧 (Column B)
内容 B
:::

:::col
### 第三栏 (可选，自动适应)
如果写了三个，会自动变三列（取决于 CSS）。
:::

又回到了普通文本...
```

## 2.2 逻辑转换 (AST Transformation)
转换器必须执行 "Auto-Grouping" 操作：

### Before (Flat Tree):
```
root
 ├─ paragraph
 ├─ containerDirective (name="col")
 ├─ containerDirective (name="col")
 └─ paragraph
 ```

 ### After (Nested Tree):
 ```
 root
 ├─ paragraph
 ├─ div (class="row-auto-wrapper")  <-- 自动插入的父节点
 │   ├─ containerDirective (name="col")
 │   └─ containerDirective (name="col")
 └─ paragraph
 ```

 3. 算法实现 (Algorithm)
3.1 遍历策略
我们需要对 AST 的 children 数组进行一次遍历重组。不能简单地使用 visit() 函数，因为我们需要修改父节点的 children 结构。

文件: quartz/plugins/transformers/smart-columns.ts

核心逻辑 (伪代码):
```
const newChildren = []
let currentRow = null

for (const node of originalChildren) {
  // 1. 判断当前节点是否是 col
  const isCol = node.type === 'containerDirective' && node.name === 'col'

  if (isCol) {
    // 2. 如果这是遇到的第一个 col，创建一个新的 Row 容器
    if (!currentRow) {
      currentRow = {
        type: 'html', // 或者 hast 节点
        data: { hName: 'div', hProperties: { class: 'split-container' } },
        children: []
      }
      newChildren.push(currentRow)
    }
    // 3. 将当前 col 塞入 Row 容器
    // 顺便给 col 加上 class
    node.data = { hName: 'div', hProperties: { class: 'column-content' } }
    currentRow.children.push(node)
  } else {
    // 4. 遇到非 col 节点，且之前有 Row 正在构建 -> 结束当前 Row
    if (currentRow) {
      currentRow = null
    }
    // 5. 保持普通节点原样
    newChildren.push(node)
  }
}
return newChildren
```

3.2 样式定义 (CSS)
自动生成的 wrapper 需要处理布局。

文件: quartz/styles/custom.scss
```
.split-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(0, 1fr)); /* 魔法属性：自动平分 */
  gap: 1.5rem;
  margin: 1.5rem 0;

  /* 移动端处理 */
  @media (max-width: 768px) {
    grid-template-columns: 1fr;
  }
}

.column-content {
  min-width: 0; /* 防止内容撑爆 Grid */
}
```

这是一个非常棒的开发者直觉。作为工程师，我们都追求 API 的极致简洁：如果有两列，为什么要我多写一层容器？

去掉 :::row 实际上提高了对 AST Transformer 的算法要求。你需要编写一个更智能的插件，它能够自动检测连续的 :::col 块，并在 AST 层面将它们隐式包裹 (Implicit Wrapping) 进一个父容器中。

这比单纯的替换要复杂一点（需要 Lookahead/Lookbehind 逻辑），但对于用户来说体验是最好的。

以下是修改后的 Spec 文档，专门针对“无 Row 语法”。

File: specs/01-smart-columns.md
Markdown
# Technical Spec: Implicit 2-Column Syntax

## 1. 概要 (Overview)
**目标**: 简化分栏语法，移除显式的 `:::row` 容器。
**核心逻辑**: 插件应自动识别连续的 `:::col` 块，并在渲染时将它们“分组”到一个 CSS Grid 容器中。

## 2. 语法规范 (Syntax Specification)

### 2.1 输入 (Markdown)
用户只需连续书写 `:::col` 即可。

```markdown
普通段落文本...

:::col
### 左侧 (Column A)
内容 A
:::

:::col
### 右侧 (Column B)
内容 B
:::

:::col
### 第三栏 (可选，自动适应)
如果写了三个，会自动变三列（取决于 CSS）。
:::

又回到了普通文本...
2.2 逻辑转换 (AST Transformation)
转换器必须执行 "Auto-Grouping" 操作：

Before (Flat Tree):

Plaintext
root
 ├─ paragraph
 ├─ containerDirective (name="col")
 ├─ containerDirective (name="col")
 └─ paragraph
After (Nested Tree):

Plaintext
root
 ├─ paragraph
 ├─ div (class="row-auto-wrapper")  <-- 自动插入的父节点
 │   ├─ containerDirective (name="col")
 │   └─ containerDirective (name="col")
 └─ paragraph
3. 算法实现 (Algorithm)
3.1 遍历策略
我们需要对 AST 的 children 数组进行一次遍历重组。不能简单地使用 visit() 函数，因为我们需要修改父节点的 children 结构。

文件: quartz/plugins/transformers/smart-columns.ts

核心逻辑 (伪代码):

TypeScript
const newChildren = []
let currentRow = null

for (const node of originalChildren) {
  // 1. 判断当前节点是否是 col
  const isCol = node.type === 'containerDirective' && node.name === 'col'

  if (isCol) {
    // 2. 如果这是遇到的第一个 col，创建一个新的 Row 容器
    if (!currentRow) {
      currentRow = {
        type: 'html', // 或者 hast 节点
        data: { hName: 'div', hProperties: { class: 'split-container' } },
        children: []
      }
      newChildren.push(currentRow)
    }
    // 3. 将当前 col 塞入 Row 容器
    // 顺便给 col 加上 class
    node.data = { hName: 'div', hProperties: { class: 'column-content' } }
    currentRow.children.push(node)
  } else {
    // 4. 遇到非 col 节点，且之前有 Row 正在构建 -> 结束当前 Row
    if (currentRow) {
      currentRow = null
    }
    // 5. 保持普通节点原样
    newChildren.push(node)
  }
}
return newChildren
3.2 样式定义 (CSS)
自动生成的 wrapper 需要处理布局。

文件: quartz/styles/custom.scss

SCSS
.split-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(0, 1fr)); /* 魔法属性：自动平分 */
  gap: 1.5rem;
  margin: 1.5rem 0;

  /* 移动端处理 */
  @media (max-width: 768px) {
    grid-template-columns: 1fr;
  }
}

.column-content {
  min-width: 0; /* 防止内容撑爆 Grid */
}
4. 验收标准 (Acceptance Criteria)
Test Case 1: 邻接合并
[ ] 输入两个连续的 :::col，输出的 HTML 应该只有一个 .split-container，里面包含两个子 div。

Test Case 2: 打断机制
[ ] 输入 :::col -> 普通文本 -> :::col。

[ ] 结果应该是：Grid(1 col) -> Text -> Grid(1 col)。中间的文本必须打断合并。

Test Case 3: 复杂内容
[ ] 测试 :::col 内部包含很长的代码块 (pre code)，确保不破坏 Grid 宽度（验证 min-width: 0）。