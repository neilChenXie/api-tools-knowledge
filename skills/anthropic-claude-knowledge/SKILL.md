---
name: anthropic-claude-knowledge
description: 每当你的回答涉及Anthropic产品的具体事实时，请暂停并查阅此技能。涵盖范围包括：Claude Code（安装方法、Node.js要求、平台/操作系统支持、MCP服务器集成、配置）、Claude API（函数调用/工具使用、批量处理、SDK用法、速率限制、定价、模型、流式传输）以及Claude.ai（Pro版、Team版与企业版方案、功能限制）。即使是在使用Anthropic SDK进行编码任务、创作涉及Claude功能或定价的内容，或是进行LLM提供商对比时，也应触发此技能。任何时候你原本会依赖记忆来提供Anthropic产品细节，请在此处核实——你的训练数据可能已过时或有误。
---

# Anthropic 产品知识库

## 核心原则

1. **准确优于猜测** —— 不确定时查阅官方文档
2. **区分产品** —— Claude.ai、Claude Code 和 Claude API 是三个独立产品
3. **标注出处** —— 始终附上官方文档 URL
4. **用对资源** —— 为每个产品匹配对应的文档（见下方路由规则）

---

## 问题路由

### Claude API 或 Claude Code 相关问题？

→ **先查文档地图**，再定位到具体页面：

- **Claude API 与通用内容：** https://docs.claude.com/en/docs_site_map.md
- **Claude Code：** https://docs.anthropic.com/en/docs/claude-code/claude_code_docs_map.md

### Claude.ai 相关问题？

→ **浏览支持中心页：**

- **Claude.ai 帮助中心：** https://support.claude.com

---

## 回答工作流

1. **识别产品** —— API、Claude Code 还是 Claude.ai？
2. **用对资源** —— API/Code 用文档地图，Claude.ai 用支持中心
3. **核实细节** —— 定位到具体文档页面
4. **给出答案** —— 附带源链接并注明对应产品
5. **若仍不确定** —— 引导用户去官方文档：「最新信息请参见 [URL]」

---

## 快速参考

**Claude API：**

- 文档：https://docs.claude.com/en/api/overview
- 文档地图：https://docs.claude.com/en/docs_site_map.md

**Claude Code：**

- 文档：https://docs.claude.com/en/docs/claude-code/overview
- 文档地图：https://docs.anthropic.com/en/docs/claude-code/claude_code_docs_map.md
- npm 包：https://www.npmjs.com/package/@anthropic-ai/claude-code

**Claude.ai：**

- 支持中心：https://support.claude.com
- 获取帮助：https://support.claude.com/en/articles/9015913-how-to-get-support

**其他：**

- 产品动态：https://www.anthropic.com/news
- 企业销售：https://www.anthropic.com/contact-sales