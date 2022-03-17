# nyatemplate.ts
**模板网页加载功能，可专门做一个 `html` 文件或 `css` 文件存放一个或多个模板代码。**

## 读入模板网页
- `static loadTemplateHtml(templateFileCode: string, templateID: string = '', replaceList: string[][] = [], replaceAll: boolean = false): string`
  - `string` templateFileCode 模板文件内容（示例见 README.md ）
  - `string` templateID 取出模板文件中的哪个模板ID
  - `string` replaceList [["把哪块","里的内容替换成什么"]]，块名不能重复
  - `boolean` replaceAll 是否全部替换（仅在模板里有同名变量时打开以免浪费性能）
  - `string` 从模板生成的 HTML

## 读入模板 CSS 样式
- `static loadTemplateCss(templateFileCode: string, templateID: string = '', replaceList: string[][] = [], replaceAll: boolean = false): string`
  - `string` templateFileCode 模板文件内容（示例见 README.md ）
  - `string` templateID 取出模板文件中的哪个模板ID
  - `string` replaceList [["把哪块","里的内容替换成什么"]]，块名不能重复
  - `boolean` replaceAll 是否全部替换（仅在模板里有同名变量时打开以免浪费性能）
  - `string` 从模板生成的 HTML

