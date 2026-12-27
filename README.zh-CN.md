
## Umo Editor 介绍

Umo Editor 是一个基于 Vue3 和 Tiptap3 的本土化开源文档编辑器，提供类似于 Microsoft Word 的在线编辑功能和浏览体验，专为国人用户设计。它提供了强大的文档编辑能力和 AI 创作功能，支持分页模式和普通 Web 模式、Markdown 语法、富文本编辑、多种格式的节点插入、页面样式设置、文档导出与打印等功能。

此外，Umo Editor 还支持自定义扩展、多语言设置和暗色主题。同时我们提供了单独的文本预览组件[Umo Viewer](https://github.com/umodoc/viewer)，用户可以在项目中使用该组件来预览文档。

Umo Editor 最大的特点是代码完全开源且自主可控，支持私有部署，您可以内网环境中使用，而无需担心数据安全问题。同时 Umo Editor 基于 Vue3 和 Tiptap3，两者都有丰富的生态系统和社区支持，在遇到问题时可以迅速得到解决。

作为一个独立的 Vue3 插件，Umo Editor 可以轻松集成到各类 Vue3 项目中。对于非 Vue3 项目，您可以通过 Iframe 将 Umo Editor 嵌入到您的项目中。

[官网](https://umodoc.com) | [开发文档](https://dev.umodoc.com/products/cn/editor) | [在线演示](https://editor.umodoc.com/demo) | [GitHub](https://github.com/umodoc/editor) | [码云(国内镜像)](https://gitee.com/umodoc/editor) | [NPM](https://www.npmjs.com/package/@umoteam/editor)

## Umo Office 套件

Umo Office 是面向企业业务系统的可嵌入办公组件套件，支持内网私有化部署。通过统一入口组件或按需引入独立应用包，即可在现有业务页面中嵌入 **Word、Excel、PPT、PDF、思维导图（Mind）、流程绘图（Draw）、自由白板（Canvas）、知识写作（Markdown）、图片处理（Pix）、问卷表单（Survey）** 等十款办公应用。组件在浏览器内直接按 DOCX、XLSX、PPTX、PDF 等原格式解析、编辑并写回业务系统，账号认证、权限控制与文件存储仍由您的业务后端管理；Vue 3 项目可直接以组件方式挂载，React、Angular 等其他前端框架可通过官方嵌入 SDK 集成。

除核心办公应用外，Umo Office 还提供完整的配套扩展包，可按业务场景按需选用：

- **文档预览器（[Viewer](https://umodoc.com/products/viewer)）**：独立轻量挂载，统一只读预览十余类办公文档与工程附件，支持目录导航、全文查找、密码解锁与打印。
- **协作与文档服务端（[Server](https://umodoc.com/server)）**：支持私有部署的配套服务端，提供多人实时协同编辑、统一文档与模板服务、服务端变量批量生成及更多历史办公格式互转。
- **AI 智能体（[AI](https://umodoc.com/ai)）**：内置与当前文档上下文联动的 AI 侧边栏与独立对话组件，支持文档创作、改写对比与工具调用，兼容主流大模型接口。
- **命令行工具（[CLI](https://umodoc.com/cli)）**：面向本地终端与自动化流水线的文档命令行工具，支持在脚本中直接查询结构、读写内容、批量填充变量与转换格式。
- **MCP 服务（[MCP](https://umodoc.com/mcp)）**：基于标准 Model Context Protocol，供各类 AI 客户端与编码智能体安全、结构化地读取、编辑和生成办公文档。

相关链接：[官网](https://umodoc.com) | [在线体验](https://umodoc.com/apps) | [开发文档](https://dev.umodoc.com)

<table>
  <tbody>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/word@2x.png" alt="Umo Word" />
        <br />
        <strong>Umo Word · 文字文档</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/excel@2x.png" alt="Umo Excel" />
        <br />
        <strong>Umo Excel · 电子表格</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/ppt@2x.png" alt="Umo PPT" />
        <br />
        <strong>Umo PPT · 演示文稿</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pdf@2x.png" alt="Umo PDF" />
        <br />
        <strong>Umo PDF · PDF 文档</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/mind@2x.png" alt="Umo Mind" />
        <br />
        <strong>Umo Mind · 思维导图</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/draw@2x.png" alt="Umo Draw" />
        <br />
        <strong>Umo Draw · 流程绘图</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/canvas@2x.png" alt="Umo Canvas" />
        <br />
        <strong>Umo Canvas · 自由白板</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/md@2x.png" alt="Umo Markdown" />
        <br />
        <strong>Umo Markdown · 知识写作</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pix@2x.png" alt="Umo Pix" />
        <br />
        <strong>Umo Pix · 图片处理</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/survey@2x.png" alt="Umo Survey" />
        <br />
        <strong>Umo Survey · 问卷表单</strong>
      </td>
    </tr>
  </tbody>
</table>

## 项目介绍

本项目是 Umo Editor 的一个简单示例，展示了如何在 Vue3 项目中使用 Umo Editor。

您也可以在 StackBlitz、CodeSandbox 和 Github Pages 上快速查看和运行本项目。

- 在 [StackBlitz](https://stackblitz.com/~/github.com/umodoc/demo?file=src/app.vue) 上查看和运行本项目。
- 在 [CodeSandbox](https://codesandbox.io/p/github/umodoc/demo/main?import=true) 上查看和运行本项目。
- 在 [Github Pages](https://umodoc.github.io/demo/) 上查看和运行本项目。

### 安装依赖

```bash
npm install
```

### 运行项目

```bash
npm run dev
```

更多信息请参考 [Umo Editor 在线文档](https://dev.umodoc.com/products/cn/editor)。
