# nyacalc.ts
**计算相关**

## 检查数值是否在区间中
- `static scopeCalc(scope: string | number[], value: number, isNewNum = false): number`
  - `string | number[]` scope
  - string:   区间描述文本，如 "(0,10)"
  -     "(,100]"  : ∞ < x ≤ 100
  -     "[0,100)" : 0 ≤ x < 100
  - number[]: 区间数字数组 [最小值,最大值]
  - `number` value 要被测量的数字
  - `boolean` isNewNum 返回符合范围的 ±1 数字 (value 必须输入整数)
  - `number` isNewNum ? 符合范围的 ±1 数字 : (-1小于 0正常 1大于)

## 计算元素铺满（填充）某个容器所需的位置和尺寸（内容铺满屏幕，多出的边被裁去）
- `static sizeFill(width: number, height: number, boxWidth = document.body.clientWidth, boxHeight = document.body.clientHeight): NyaRect`
  - `number` width 元素的宽度
  - `number` height 元素的高度
  - `number` boxWidth 容器的宽度
  - `number` boxHeight 容器的高度
  - `NyaRect` 需要将元素设置为此位置和尺寸

## 将 NyaRect 的位置宽高应用到某个对象
- `static setRect(parentDOM: HTMLElement, rect: NyaRect)`
  - `HTMLElement` parentDOM 指定元素
  - `NyaRect` rect 位置宽高


[返回目录 INDEX](Home.md)
