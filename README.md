# 🌟 Aura ADK — 终端智能体应用开发套件（Agent Development Kit）

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Kotlin Multiplatform](https://img.shields.io/badge/KMP-Supported-blue)](https://kotlinlang.org/docs/multiplatform.html)
[![HarmonyOS NEXT](https://img.shights.io/badge/HarmonyOS%20NEXT-Supported-orange)](https://developer.harmonyos.com)

> **一套面向现代终端的 AI-Native 应用开发解决方案，让每个 App 拥有可自主思考、安全执行、持续进化的数字员工。**

Aura ADK（Aura Agent Development Kit）是一套**轻量、安全、跨平台**的智能体开发套件，专为构建下一代 **终端原生智能体应用** 而设计。它不依赖云端大模型黑盒，而是通过 **声明式能力定义 + 本地/远程协同执行 + 策略驱动治理**，帮助开发者将传统 App 升级为能理解用户意图、自动完成复杂任务、并保障数据隐私与操作安全的智能终端。

Aura ADK 不是聊天界面，而是 **App 的智能体操作系统**。

---

## 🎯 项目目标

Aura ADK 致力于解决当前 AI 应用落地终端的三大核心挑战：

- **体验割裂**：用户需在“点击流”与“对话流”间切换  
- **迭代缓慢**：新功能依赖发版，无法快速响应业务变化  
- **安全失控**：AI 能力缺乏细粒度权限控制与审计机制  

为此，Aura ADK 提出全新开发范式：

> **“一次定义，全端运行；自然语言驱动，策略保障安全。”**

---

## 🧱 架构分层

Aura ADK 采用清晰的分层架构，确保核心逻辑与平台能力解耦：

### 1. **核心运行时层（Core Runtime）**
- **纯 Kotlin Multiplatform 实现**，无任何 UI 或平台特定依赖  
- 包含：意图路由引擎、Workflow DAG 执行器、Tool/Agent/Skill 注册中心、内存管理、安全策略引擎  
- 可在 Android、iOS、Web、HarmonyOS、甚至后台服务中独立运行  

### 2. **平台适配层（Platform Adapters）**
- 为各平台提供上下文、权限、存储、网络等基础能力桥接  
- 支持调用系统级 LLM（如 iOS Core ML、HarmonyOS 方舟大模型）或集成 MNN 等推理引擎  
- 自动降级机制：当某平台不支持本地推理时，无缝切换至远程 MCP 模式  

### 3. **UI 交互层（可选模块）**
- **完全可插拔**，核心运行时不强制依赖任何 UI 框架  
- 官方提供 `ui-kuikly` 模块，基于 **腾讯开源的 Kuikly + ovCompose**，实现：
  - 跨平台一致的智能体卡片渲染（Android / iOS / Web / HarmonyOS）
  - 声明式 DSL 描述 Agent 输出（文本、按钮、表单、附件等）
  - 高性能混排与鸿蒙原子化服务支持  
- 开发者可自由选择 Jetpack Compose、Flutter、React Native 等自建 UI

### 4. **生态协同层**
- **MCP（Model Context Protocol）**：标准化远程工具调用，对接企业服务或云端 Agent  
- **多 Agent 协同**：支持复杂任务分解与跨 Agent 协作  
- **Aura Studio（配套工具）**：可视化 Workflow 编排，实现“所见即所得”的智能体配置  

---

## 📦 模块说明

| 模块 | 作用 | 是否必需 |
|------|------|--------|
| `core` | 智能体运行时核心：意图解析、任务调度、安全治理 | ✅ 必需 |
| `llm-mnn` | Android 端本地 LLM 推理支持（Phi-3-mini） | ❌ 可选 |
| `mcp-client` | 远程 Agent 与工具调用协议客户端 | ❌ 可选 |
| `ui-kuikly` | 基于 Kuikly 的跨平台智能体 UI 组件库 | ❌ 可选 |
| `sample` | 全功能示例应用（AuraLife），展示端到端集成 | 示例参考 |

> 所有模块均以 **MIT 协议开源**，可自由用于商业项目。

---

## 🌍 目标平台

Aura ADK 原生支持以下终端平台，实现 **一套智能体逻辑，多端一致体验**：

- **Android**：完整支持本地 LLM + 后台服务  
- **iOS**：通过系统 LLM 或 Core ML 实现端侧智能  
- **Web**：轻量级运行时，适合嵌入网页应用  
- **HarmonyOS NEXT**：国内首个支持纯鸿蒙的智能体框架，深度集成方舟大模型与分布式能力  

> 特别针对中国开发者需求，**优先保障鸿蒙生态兼容性与高性能体验**。

---

## 🚀 典型业务场景

Aura ADK 适用于任何需要 **将自然语言转化为结构化操作** 的终端场景：

| 场景 | 传统方式 | Aura ADK 方式 |
|------|--------|--------------|
| **游戏账号交易** | 用户手动填写表单、上传截图、多次跳转 | 说“卖我的原神60级号” → 自动验证 → 估价 → 上架 |
| **旅行规划** | 分别打开航班、酒店、景点 App | 说“下周五去三亚，预算5000” → 多 Agent 协同生成方案 |
| **客户服务** | 人工坐席或有限 FAQ 机器人 | 智能体自动查订单、退差价、生成工单 |
| **金融操作** | 多步骤确认，易出错 | “转账500给张三” → 策略拦截 → 人脸识别 → 执行 |

> 所有能力均可通过 **可视化编排** 动态更新，无需发版。

---

## 🔐 安全与治理

Aura ADK 将 **安全内建于运行时**：

- **策略驱动**：通过 YAML 定义工具调用权限（如“支付需二次确认”）  
- **操作审计**：所有敏感行为自动记录，支持对接企业日志系统  
- **数据本地优先**：核心逻辑在端侧执行，避免隐私数据上云  
- **能力沙箱**：Agent 仅能调用显式授权的 Tool，防止越权操作  

---

## 🤝 与 AI 生态的关系

Aura ADK 并非替代大模型，而是 **智能体在终端落地的桥梁**：

- **向下兼容**：可集成 MNN、Core ML、方舟大模型等端侧推理引擎  
- **向上协同**：通过 MCP 协议对接云端 Agent 或企业服务  
- **横向扩展**：支持多 Agent 协同、Skill 复用、Workflow 编排  

> 我们相信：**未来的 App，没有首页，只有对话起点。**

---

## 🌐 开源与社区

- **许可证**：[MIT](LICENSE) — 允许自由使用、修改、分发  
- **配套工具**：
  - [Aura Studio](https://github.com/aura-adk/aura-studio)：可视化智能体编排平台
  - [AuraLife](https://github.com/aura-adk/aura-life)：全平台示例应用（含鸿蒙版）
- **贡献欢迎**：Issue、PR、Sample App、文档翻译

---

> **Aura ADK — 让每个终端应用，都拥有一个懂你、帮你、守护你的数字员工。**

---
**GitHub**: https://github.com/aura-adk/aura-adk  
**文档**: https://docs.aura-adk.dev  
**Discord**: [Join Community](https://discord.gg/aura-adk)
