# awesome-design-md

![类型](https://img.shields.io/badge/%E7%B1%BB%E5%9E%8B-%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90-8b5cf6)
![技术栈](https://img.shields.io/badge/%E6%A0%BC%E5%BC%8F-Markdown%20%2B%20HTML%20Preview-0f766e)
![状态](https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E8%B5%84%E6%BA%90%E9%9B%86-16a34a)
![README](https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-111827)

面向 AI 编程与设计代理的 `DESIGN.md` 资源集合，收录公开网站视觉语言的 Markdown 化设计参考。

## 仓库定位

- 分类：设计资源 / AI UI 参考 / `DESIGN.md` 集合。
- 服务对象：需要给 AI 代理提供品牌风格、配色、排版、组件和布局参考的产品、前端和设计工作流。
- 使用边界：这些文件不是官方品牌设计系统，而是根据公开可见网站整理出的实用参考。

## 内容概览

每个站点目录通常包含：

| 文件 | 说明 |
| --- | --- |
| `DESIGN.md` | 面向 AI 代理的设计系统参考 |
| `README.md` | 单个条目的简短说明 |
| `preview.html` | 浅色模式预览 |
| `preview-dark.html` | 深色模式预览 |

`DESIGN.md` 通常覆盖：

- 视觉主题与整体氛围。
- 色彩、语义色和表面层级。
- 字体、字号、行高和排版规则。
- 组件样式、按钮、卡片、导航和表单。
- 布局原则、间距、密度和响应式行为。
- 阴影、边框、深度和动效倾向。
- 给 AI 代理的提示词建议和禁忌。

## 使用方式

1. 在 `design-md/` 中选择一个站点目录。
2. 将该目录的 `DESIGN.md` 复制到目标项目。
3. 在给 AI 代理的任务中明确要求使用该文件作为视觉参考。

示例：

```text
Use DESIGN.md as the visual reference for this dashboard. Build the page with the same typography, color roles, component density and spacing rules.
```

## 资源分类

仓库按来源网站组织。当前集合覆盖的类型包括：

- AI 与机器学习：`claude`、`cohere`、`elevenlabs`、`mistral.ai`、`ollama`、`replicate`、`together.ai`、`x.ai`。
- 开发者工具与平台：`cursor`、`expo`、`linear.app`、`mintlify`、`posthog`、`raycast`、`sentry`、`supabase`、`vercel`、`warp`。
- 基础设施与云服务：`clickhouse`、`hashicorp`、`mongodb`、`sanity`、`stripe`。
- 设计与生产力：`airtable`、`cal`、`figma`、`framer`、`miro`、`notion`、`pinterest`、`webflow`。
- 金融、消费与品牌：`coinbase`、`kraken`、`revolut`、`wise`、`airbnb`、`apple`、`bmw`、`ibm`、`nvidia`、`spotify`、`uber`。

完整内容请浏览 `design-md/`。

## 项目结构

```text
.
├── design-md/
│   └── <site>/
│       ├── DESIGN.md
│       ├── README.md
│       ├── preview.html
│       └── preview-dark.html
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## 贡献说明

贡献前请阅读 `CONTRIBUTING.md`。简要流程：

1. 新增或大幅调整设计参考前先开 issue 说明目标网站与修改范围。
2. 对照公开网站检查现有 `DESIGN.md`。
3. 修正错误色值、缺失 token 或不清晰的描述。
4. 如果 token 变化会影响示例，请同步更新 `preview.html` 和 `preview-dark.html`。
5. 提交 PR 时说明修改前后的依据。

## 许可证与声明

本仓库使用 MIT License，详见 `LICENSE`。

所有设计参考均按现状提供，不声明拥有任何站点的视觉身份。提取的 token 和描述仅代表公开可见 CSS 值与设计行为。
