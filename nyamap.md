# nyamap.ts
**在 map 不可用的环境下代替 map 的工作**

## 设置字典值
- `set(key: string, value: any): void`
  - `string` key 键
  - `any` value 值

## 取得字典值
- `get(key: string): any`
  - `string` key 键
  - `any` 值

## 是否拥有某个键值
- `has(key: string): boolean`
  - `string` key 键
  - `boolean` 是否拥有

## 移除键值
- `delete(key: string)`
  - `string` key 键
  - `boolean` 是否移除成功（还是本来就没有）

## 获得所有的值
- `values(): any[]`
  - `any[]` 所有值的数组

## 清空字典
- `clear(): void`

## 查找有多少条目
- `size(): number`
  - `number` 条目数量

## 获取所有键值
- `getItems(): any`
  - `any` 所有键值


[返回目录 INDEX](Home.md)
