# nyatemplate.ts
**HTML/CSS 模板加载功能**

## 下载模板并部署到指定位置
- `static loadTemplate(templateURL: string, dom?: HTMLElement, callback?: (templateElement: NyaTemplateElement) => void, config: NyaTemplateConfig = NyaTemplateConfigDefault): NyaTemplateElement`
  - `string` templateURL 模板文件的网址（必须以 GET/POST 结尾）
  - `string` dom 要将读入的模板嵌入到哪里（可选，不指定则视为只下载）
  - `function` callback 下载并嵌入完成后调用，可以获得包含数据的 NyaTemplateElement （可选）
  - `NyaTemplateConfig` config 更多可选参数，见 NyaTemplateConfig 的注释
  - `NyaTemplateElement` 本次创建的 NyaTemplateElement 对象。NyaTemplateElement 对象可以使用 loadTo 函数再次部署模板而无需再次下载 。
  - 注：返回的 NyaTemplateElement 还未包含下载后的模板数据，如需完整的 NyaTemplateElement 请使用 callback 获取。

## 读入模板网页
- `static loadTemplateHtml(templateFileCode: string, config: NyaTemplateConfig = NyaTemplateConfigDefault): string`
  - `string` templateFileCode 模板文件内容（示例见 README.md ）
  - `NyaTemplateConfig` config 更多可选参数，见 NyaTemplateConfig 的注释
  - `string` 从模板生成的 HTML

## 读入模板 CSS 样式
- `static loadTemplateCss(templateFileCode: string, config: NyaTemplateConfig = NyaTemplateConfigDefault): string`
  - `string` templateFileCode 模板文件内容（示例见 README.md ）
  - `NyaTemplateConfig` config 更多可选参数，见 NyaTemplateConfig 的注释
  - `string` 从模板生成的 HTML


[返回目录 INDEX](Home)
