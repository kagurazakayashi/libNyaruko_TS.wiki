# animation.ts
**动画相关**

## 逐渐显示
- `static fadeIn(obj: HTMLElement, speed = 1, callback?: () => void): void`
  - `HTMLElement` obj      要操作的 DOM 对象
  - `number`      speed    动画速度(毫秒)
  - `function`    callback 动画完成之后的回调

## 逐渐隐藏
- `static fadeOut(obj: HTMLElement, speed: number = 1000, callback?: (obj?: HTMLElement) => void): void`
  - `HTMLElement` obj      要操作的 DOM 对象
  - `number`      speed    动画速度(毫秒)
  - `function`    callback 动画完成之后的回调

## 运行自定义动画
- `static animate(obj: HTMLElement, params: object, speed: number = 1000, callback?: (obj?: HTMLElement) => void, rmTransition: boolean = true): void`
  - 不建议连续运行。连续运行不会产生动画串行。
  - `HTMLElement` obj 要操作的 DOM 对象
  - `object` params （字典）要运行哪些动画
  - key 和 val 和 CSS 对应。（示例见 README.md ）
  - `number` speed 需要用多长时间来播放这个动画（毫秒）
  - `Function` callback 动画完成后的回调
  - `boolean` rmTransition 动画完成后移除该对象 CSS 的 transition 样式

## 运行自定义动画串行
- `static animateList(list: (number | HTMLElement |})[][], callback?: () => void, step?: (obj?: HTMLElement, stepi?: number, total?: number) => void): void`
  - `Array` list 动画串行二维数组
  - 每个设置对象包括 [网页元素,动画字典,动画时长] （示例见 README.md ）
  - `Function` callback 动画完成之后的回调
  - `Function` step 每个步骤动画完成之后的回调

## 通用动画回调，无需外部调用
- `static animateCallback(obj: HTMLElement, rmTransition: boolean = true, callback?: (obj?: HTMLElement) => void): void`
  - `HTMLElement` obj 要操作的 DOM 对象
  - `boolean` rmTransition 动画完成后移除该对象 CSS 的 transition 样式
  - `callback` callback 动画完成之后的回调


[返回目录 INDEX](Home.md)
