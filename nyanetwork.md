# nyanetwork.ts
**网络请求和返回信息处理**

## 发送 GET 请求
- `static get<T extends unknown>(url: string, data?: T, callback?: (data: XMLHttpRequest | null, status: number) => void, async = true): void`
  - `string`   url      请求网址
  - `unknown`   data     需要提交的数据
  - `function` callback 回调函数
  - `boolean`  async    是否使用异步请求

## 发送 POST 请求
- `static post<T extends unknown>(url: string, data?: T, callback?: (data: XMLHttpRequest | null, status: number) => void, async = true): void`
  - `string`   url      请求网址
  - `unknown`   data     需要提交的数据
  - `function` callback 回调函数
  - `boolean`  async    是否使用异步请求

## 发送请求
- `static ajax<T extends unknown>(type: string, url: string, data?: T, callback?: (data: XMLHttpRequest | null, status: number) => void, async = true): void`
  - `string`   type     请求方式
  - `string`   url      请求网址
  - `unknown`   data     需要提交的数据
  - `function` callback 回调函数
  - `boolean`  async    是否使用异步请求


[返回目录 INDEX](Home.md)
