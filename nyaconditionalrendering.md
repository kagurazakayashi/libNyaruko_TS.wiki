# nyaconditionalrendering.ts
**处理嵌入到网页元素属性中的指令**

## 多语言：根据 HTML 元素中的 y-lang 属性将语言文本呈现到该元素，应在 DOM 加载完成后使用。
- `static yLang(language: string, removeAttr = true, parentDOM = document.body): number`
  - 例如： <div y-lang="zh::正在加载::en::Loading"></div>
  - `string` language 语言名称
  - `boolean` removeAttr 操作完成后移除属性
  - `HTMLElement` parentDOM 只处理此指定元素中的内容
  - `number` 已处理的元素数量

## 根据 HTML 元素中的 y-if 或 y-show 属性中的代码决定该元素是否应该存在或显示，应在 DOM 加载完成后使用。
- `static yIfShow(parentDOM = document.body, ...vars: any[]): number`
  -   y-if 或 y-show 中的代码必须能够得出一个布尔值，并且只能使用全局和 vars 输入的变量
  -   例如： <div y-if="vars[0] == 233"></div>
  - `HTMLElement` parentDOM 只处理此指定元素中的内容
  - `boolean` showMode 只控制该对象是否显示，否则条件不成立时该对象会被彻底移除
  - `any[]` 传入任意变量，供 y-if 属性中的代码使用
  - `number` 已处理的元素数量


[返回目录 INDEX](Home.md)
