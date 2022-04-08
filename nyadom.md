# nyadom.ts
**网页元素的各种获取、处理、查找、检查**

## 获取 HTML DOM 对象
- `static dom(element: string, parentDOM = document.body): HTMLElement | HTMLElement[] | null`
  - `string` element 对象描述（NyaDom.div,'.divclass','#divid','[value]'）
  - `HTMLElement` parentDOM 要从哪个元素中获取
  - `HTMLElement|HTMLElement[]|null` HTML 对象/对象组/空

## 通过 id 获取网页元素（假设该网页元素一定存在）
- `static byId(id: string): HTMLElement`
  - `string` id 网页元素的 id
  - `HTMLElement` 网页元素对象

## 通过 class 获取网页元素（假设该网页元素一定存在）
- `static byClassFirst(className: string): HTMLElement`
  - `string` className 网页元素的 class
  - `HTMLElement` 网页元素对象

## 通过 class 获取网页元素数组（假设该网页元素一定存在）
- `static byClass(className: string): HTMLElement[]`
  - `string` className 网页元素的 class
  - `HTMLElement` 网页元素对象

## 取出指定 DOM 元素中的所有包含指定属性的元素
- `static getHasAttribute(attributeName: string, parentDOM = document.body): HTMLElement[]`
  - `boolean` attributeName 需要包含的属性
  - `HTMLElement` parentDOM 要检查的元素
  - `HTMLElement[]` 包含该属性的元素列表

## 取出指定 DOM 元素中的所有子元素
- `static getChildrens(parentDOM = document.body, structure = false): HTMLElement[] | HTMLElement[][]`
  - `HTMLElement` parentDOM 要检查的元素
  - `boolean` structure 子元素数组是否需要具有层次结构
  - `HTMLElement[]` 子元素数组（不带有层次结构，一维）
  - `HTMLElement[][]` 子元素多维数组（带有层次结构，不定维度）

## 遍历 DOM 对象
- `static each(selector: string, callback: (el: unknown, i: number) => void): void`
  - `string` selector 要操作的 DOM 对象描述
  - `function` callback 处理遍历对象的函数

## 将 HTML 字符串转换为 DOM
- `static stringToDOM(dom: string): NodeListOf<ChildNode>`
  - `string` dom DOM 字符串
  - `NodeListOf<ChildNode>` DOM

## 将 DOM 转换为 HTML 字符串
- `static domToString(node: globalThis.Node): string`
  - `NodeListOf<ChildNode>` node DOM
  - `string` HTML 字符串

## 从对象中查找属性并返回，并确定每个属性是否存在，否则提供默认值
- `static getProperty(obj: unknown, property: string, defaultVal: unknown = null, showWarn = false):`
  - `unknown` obj 要从哪个元素查找
  - `string` property 属性路径 'obj1.obj2.obj3'
  - `unknown` defaultVal 没有找到时返回的默认值
  - `boolean` showWarn 是否在浏览器控制台显示找不到对象的信息
  - `boolean` isok 是否有拥有此属性
  - `string` path 对象路径
  - `string` type 对象类型
  - `unknown` obj 找到的属性对象或默认值

## 从对象中查找属性并返回，并确定每个属性是否存在，否则提供默认值（只返回精简信息）
- `static getProp(obj: unknown, property: string, defaultVal: unknown = null, showWarn = true): unknown`
  - `unknown` obj 要从哪个元素查找
  - `string` property 属性路径 obj1.obj2.obj3
  - `unknown` defaultVal 没有找到时返回的默认值
  - `boolean` showWarn 是否在浏览器控制台显示找不到对象的信息
  - `any` 找到的属性对象或默认值

## 添加/修改/删除 <meta> 信息
- `static metaSet(name: string, content?: string): number`
  - `string` name meta 标签的 name
  - `string` content meta 标签的 content 值，留空为删除
  - `number` 处理结果： 0删除 1添加 2修改

## 获取 <meta> 信息
- `static metaGet(name: string): string`
  - `string` name meta 标签的 name
  - `string` meta 标签的 content 值

## 对象的长度
- `static count(obj: object): number`
  - `object` obj 要检查的对象 [] 或 ``
  - `number` 对象的长度

## 从对象数组中移除所有长度为 0 的对象 {}
- `static clearEmpty(obj: object[]): object[]`
  - `object[]` obj 要检查的对象数组
  - `object[]` 清理后的对象数组


[返回目录 INDEX](Home.md)
