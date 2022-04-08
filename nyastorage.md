# nyastorage.ts
**本地保存控制器**

## 保存一个字符串
- `static setString(key: string, value: string, persistent = false)`
  - `string` key 名称
  - `string` value 字符串
  - `boolean` persistent 持久保存

## 读取一个字符串
- `static getString(key: string, persistent = false): string`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `string` 字符串

## 保存一个数字
- `static setNumber(key: string, value: number, persistent = false)`
  - `string` key 名称
  - `number` value 数字
  - `boolean` persistent 持久保存

## 读取一个整数
- `static getInt(key: string, persistent = false): number | null`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `number|null` 整数

## 读取一个浮点数
- `static getFloat(key: string, persistent = false): number | null`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `number` 浮点数

## 保存一个布尔值
- `static setBoolean(key: string, value: boolean, persistent = false)`
  - `string` key 名称
  - `boolean` value 布尔值
  - `boolean` persistent 持久保存

## 读取一个布尔值
- `static getBoolean(key: string, persistent = false): boolean | null`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `boolean` 布尔值

## 保存数组/字典
- `static setArray(key: string, value: any, persistent = false)`
  - `string` key 名称
  - `any` value 数组/字典
  - `boolean` persistent 持久保存

## 读取一个数组/字典
- `static getArray(key: string, persistent = false): any`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `any` 数组/字典

## 读取一个字符串数组
- `static getStringArray(key: string, persistent = false): string[] | null`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `string[]` 字符串数组

## 读取一个数字数组
- `static getNumberArray(key: string, persistent = false): number[] | null`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `number[]` 数字数组

## 读取一个布尔值数组
- `static getBooleanArray(key: string, persistent = false): boolean[] | null`
  - `string` key 名称
  - `boolean` persistent 持久保存
  - `boolean[]` 布尔值数组

## 获取保存的键总数或某个键的内容长度
- `static getLength(key?: string, persistent = false): number`
  - `string` key 名称（不提供则获取保存的键总数）
  - `boolean` persistent 持久保存
  - `number` 保存的键总数或某个键的内容长度

## 获取已用保存空间
- `static getSize(unit?: number, persistent = false): number`
  - `string` unit 返回单位
  - 0(null):B, 1:KB, 2:MB, 负数:设该数的整数为保存空间总量估算剩余空间(B)
  - `boolean` persistent 持久保存
  - `number` 已用空间数值

## 获取剩余保存空间
- `static getFree(persistent = false): number`
  - `boolean` persistent 持久保存
  - `number` 剩余空间数值(B)

## 获取保存空间对象
- `static getStorage(isLocal = false): Storage`
  - `boolean` isLocal 是否为 localStorage, 否则 sessionStorage
  - `Storage` 保存空间对象

## 检查浏览器是否支持 sessionStorage 和 localStorage
- `static chkSupport(printLog = true): boolean[]`
  - `boolean` printLog 如果不支持，在控制台输出错误
  - `boolean[]` [是否支持sessionStorage, 是否支持localStorage]


[返回目录 INDEX](Home.md)
