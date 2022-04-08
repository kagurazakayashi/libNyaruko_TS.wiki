# nyacolors.ts
**色彩转换和调整**

## 16进制颜色转换为 NyaColor
- `static colorHex2Int(hex: string): NyaColor`
  - `string` hex 16进制颜色，输入包括'#'，支持 #RGB, #RRGGBB(推荐), #RRGGBBAA
  - `NyaColor` 10进制颜色 RGB / RGBA （没有 alpha 信道时 alpha 为 -1）

## 调整颜色亮度
- `static colorLight(hex: string, light: number = 20, holdColor = false): string`
  - `string` hex 16进制颜色，输入包括'#'，支持 #RGB, #RRGGBB(推荐), #RRGGBBAA
  - `number` light 亮度调节(正负数字)
  - `boolean` holdColor 保持RGB比例
  - `string` 修改后的16进制颜色


[返回目录 INDEX](Home.md)
