## Umo Editor Introduction

Umo Editor is an open-source document editor based on Vue3 and Tiptap3, providing an online editing experience similar to Microsoft Word. It provides powerful document editing capabilities and AI-assisted creation features. Umo Editor supports pagination and normal web layout, Markdown syntax, rich text editing, insertion of various node types, page style settings, document export, and printing. Additionally, it supports custom extensions, multi-language settings, and a dark theme. Umo Editor also supports web layout, and you can use it as a regular rich text editor.

Additionally, Umo Editor supports custom extensions, multi-language settings, and dark theme. We also provide a standalone text preview component, [Umo Viewer](https://github.com/umodoc/viewer), which users can integrate into their projects to preview documents.

Umo Editor's largest feature is that its code is completely open source and controllable. It supports private deployment, allowing you to use it in an intranet environment without worrying about data security issues. At the same time, Umo Editor is based on Vue3 and Tiptap3, both of which have rich ecosystems and communities, making it easy to solve problems when needed.

As an independent Vue3 plugin, Umo Editor can be easily integrated into various Vue3 projects with zero configuration. For non-Vue3 projects, you can embed Umo Editor into your project via an iframe.

[Website](https://editor.umodoc.com/en) | [Documentation](https://dev.umodoc.com/products/en/editor) | [Playground](https://editor.umodoc.com/en/demo) | [GitHub](https://github.com/umodoc/editor) | [NPM](https://www.npmjs.com/package/@umoteam/editor)

## Umo Office

Umo Office is an embeddable office component suite built for business applications, with full support for on-premises deployment. Mount the unified entry component or import individual packages on demand to bring ten office apps (**Word, Excel, PPT, PDF, Mind, Draw, Canvas, Markdown, Pix, and Survey**) directly into your existing web pages. Documents are parsed, edited, and saved back to your backend in their native formats (such as DOCX, XLSX, PPTX, and PDF) right in the browser, while authentication, permissions, and file storage remain under your system's control. Vue 3 apps can mount the components directly, and React, Angular, or vanilla JS projects can integrate via the official embed SDK.

Beyond the ten core office apps, Umo Office provides modular extensions that you can adopt as needed:

- **Document Viewer ([Viewer](https://umodoc.com/products/viewer))**: A standalone read-only viewer for previewing 10+ office and project file types with outline navigation, search, password unlock, and printing.
- **Collaboration & Document Server ([Server](https://umodoc.com/server))**: An optional self-hosted companion server for real-time multi-user collaboration, unified document and template services, batch variable filling, and legacy office format conversion.
- **AI Agents ([AI](https://umodoc.com/ai))**: Context-aware in-editor AI sidebar and standalone chat components for drafting, rewriting with diff review, and tool execution across mainstream LLM providers.
- **Command-Line Tool ([CLI](https://umodoc.com/cli))**: A local CLI for inspecting, reading, editing, batch-populating template variables, and converting office documents in terminals and automation pipelines.
- **MCP Server ([MCP](https://umodoc.com/mcp))**: A standard Model Context Protocol server enabling AI clients and coding agents to read, edit, and generate office documents with structured precision.

Links: [Website](https://umodoc.com) | [Online Playground](https://umodoc.com/apps) | [Documentation](https://dev.umodoc.com)

<table>
  <tbody>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/word@2x.png" alt="Umo Word" />
        <br />
        <strong>Umo Word · Documents</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/excel@2x.png" alt="Umo Excel" />
        <br />
        <strong>Umo Excel · Spreadsheets</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/ppt@2x.png" alt="Umo PPT" />
        <br />
        <strong>Umo PPT · Presentations</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pdf@2x.png" alt="Umo PDF" />
        <br />
        <strong>Umo PDF · PDF Editor</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/mind@2x.png" alt="Umo Mind" />
        <br />
        <strong>Umo Mind · Mind Maps</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/draw@2x.png" alt="Umo Draw" />
        <br />
        <strong>Umo Draw · Diagrams</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/canvas@2x.png" alt="Umo Canvas" />
        <br />
        <strong>Umo Canvas · Whiteboard</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/md@2x.png" alt="Umo Markdown" />
        <br />
        <strong>Umo Markdown · Markdown</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pix@2x.png" alt="Umo Pix" />
        <br />
        <strong>Umo Pix · Image Editor</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/survey@2x.png" alt="Umo Survey" />
        <br />
        <strong>Umo Survey · Forms &amp; Surveys</strong>
      </td>
    </tr>
  </tbody>
</table>

## Project Introduction

This project is a simple demo of Umo Editor, showing how to use Umo Editor in a Vue 3 project.

You can also preview and run it online with StackBlitz, CodeSandbox, or Github Pages:

- View and run on [StackBlitz](https://stackblitz.com/~/github.com/umodoc/demo?file=src/app.vue)
- View and run on [CodeSandbox](https://codesandbox.io/p/github/umodoc/demo/main?import=true)
- View and run on [Github Pages](https://umodoc.github.io/demo/)

### Install Dependencies

```bash
npm install
```

### Run the Project

```bash
npm run dev
```

For more information, please refer to the [Umo Editor Documentation](https://dev.umodoc.com/products/en/editor)。