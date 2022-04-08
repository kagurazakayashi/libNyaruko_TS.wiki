# nyastrings.ts
**字符串相关处理，提取、生成等**

## 获取两字符串之间的内容
- `static stringNode(strSource: string, strStart: string, strEnd: string): string`
  - `string` strSource 原始字符串
  - `string` strStart 起始字符串
  - `string` strEnd 结束字符串
  - `string` 两字符串之间的内容

## 取两个字符之间的内容，这两个字符有层级配对的关系
- `static substrPair(str: string, startChar = '{', endChar = '}'): string`
  - 例如： xx`a``b```yy 会取出 a``b``
  - `string` str 要处理的字符串
  - `string` startChar 开始字符（不要输入字符串）
  - `string` endChar 结束字符（不要输入字符串）
  - `string` 取出的字符串

## 替换字符串中的所有指定字符串
- `static replaceAll(str: string, searchValue: string, replaceValue: string): string`
  - `string` str 要处理的字符串
  - `string` searchValue 要查找的字符串
  - `string` replaceValue 要替换成的字符串
  - `string` 修改后的字符串

## 粗略时间差描述文本
- `static timeDiffStr(time: number, timeArr: number[] = [525600, 262080, 43200, 1440, 60, 1, 0], timeUnitStr: string[] = ['年', '半年', '月', '日', '小时', '分钟', '刚刚', '前']): string`
  - `number` time 时间戳（缺省用秒级）
  - `number[]` timeArr 自定义时间分隔
  - `string[]` timeUnitStr 自定义时间分隔文本（s结尾复数需要带上s，输出时会自动增减）
  - `string` 描述文本


[返回目录 INDEX](Home.md)
