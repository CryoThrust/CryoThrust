<div align="center">

# Yohanes

尽我所能，尽我所不能

Do what I can, attempt what I cannot

</div>

---

## 开源贡献 / Open Source

**[modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)**

MCP 官方服务器实现。修复 filesystem server 在 POSIX 环境下错误接受 Windows 路径的问题。

Official MCP server implementations. Fixed Windows-path validation in the filesystem server on POSIX systems.

> [#4704](https://github.com/modelcontextprotocol/servers/pull/4704) ✅ 修复 POSIX 下 Windows 路径校验 / Reject Windows paths on POSIX systems

**[volcengine/OpenViking](https://github.com/volcengine/OpenViking)**

面向 Agent 的上下文数据库。修复工作记忆输出语言处理，并保留多行用户输入的自动语言检测结果；修正 Ollama 视觉模型的上下文窗口参数传递方式，避免长提示被静默截断；为知识图谱补齐 `module` 实体类型的可视化样式，使其不再静默回退为 `other`。

Context database for AI agents. Fixed working-memory output-language handling while preserving multiline user content during automatic language detection; corrected how the Ollama vision path passes the context-window option, so long prompts are no longer silently truncated; added a dedicated visualization style for `module` entities so recommended modules no longer fall back to `other`.

> [#4514](https://github.com/volcengine/OpenViking/pull/4514) ✅ 修复工作记忆语言检测 / Fix working-memory language detection
> [#5033](https://github.com/volcengine/OpenViking/pull/5033) ✅ 修正 Ollama `num_ctx` 传参 / Send Ollama `num_ctx` as a top-level option
> [#4435](https://github.com/volcengine/OpenViking/pull/4435) ✅ 修正知识图谱推荐模块样式 / Fix recommended knowledge-graph module styling

**[langchain4j/langchain4j](https://github.com/langchain4j/langchain4j)**

Java LLM 应用框架。改进工具规范与执行链路：补齐 Agent 与 MCP 参数描述传播、工具名称解析和参数元数据继承；支持 MCP 原生图片与嵌入式文本资源；完善资源模板查询的调用上下文与注册中心请求头隔离；为 A2A Agent Card 发现增加动态鉴权请求头，同时覆盖编程式与声明式 API。

Java framework for LLM applications. Improved argument metadata and tool-name resolution; added native MCP images and embedded text resources; preserved invocation context for resource-template queries and isolated registry request headers; enabled dynamic authentication headers for A2A Agent Card discovery through both programmatic and declarative APIs.

> [#6241](https://github.com/langchain4j/langchain4j/pull/6241) ✅ 已合并 / Merged
> [#6268](https://github.com/langchain4j/langchain4j/pull/6268) ✅ 按 ToolSpecification 名称解析工具 / Resolve tools by published ToolSpecification names
> [#6250](https://github.com/langchain4j/langchain4j/pull/6250) ✅ 支持 MCP 原生图片与文本资源 / Preserve native MCP images and embedded text resources
> [#7132](https://github.com/langchain4j/langchain4j/pull/7132) ✅ 支持 A2A Agent Card 发现鉴权 / Authenticate A2A Agent Card discovery
> [#7322](https://github.com/langchain4j/langchain4j/pull/7322) ✅ 保留 MCP 资源模板查询上下文 / Preserve MCP resource-template invocation context
> [#7324](https://github.com/langchain4j/langchain4j/pull/7324) ✅ 保持 Tika 弃用版本标注兼容 / Preserve the published Tika deprecation version
> [#7327](https://github.com/langchain4j/langchain4j/pull/7327) ✅ 隔离注册中心请求头，支持不可变配置 / Isolate registry request headers and support immutable maps
> [#7329](https://github.com/langchain4j/langchain4j/pull/7329) ✅ 修复 MCP 注册中心搜索与分页参数编码 / Encode MCP registry search and pagination parameters

**[quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j)**

Quarkus 的 LangChain4j 扩展。修复 Anthropic 客户端的默认超时与自定义请求头传递，保障模型调用与 API 网关接入。

LangChain4j extension for Quarkus. Fixed the Anthropic client's default timeout and custom-header forwarding for model calls through API gateways.

> [#2800](https://github.com/quarkiverse/quarkus-langchain4j/pull/2800) ✅ 修复 Anthropic 客户端默认超时 / Default the Anthropic client timeout when unset
> [#2920](https://github.com/quarkiverse/quarkus-langchain4j/pull/2920) ✅ 传递 Anthropic 自定义请求头 / Forward custom headers to Anthropic

**[apache/seatunnel](https://github.com/apache/seatunnel)**

Apache SeaTunnel 数据集成平台。增加结构化配置校验结果与 Mem0 平台 sink 连接器；完善 Mem0 响应校验、检查点线程清理及协调器测试；为 AI CLI 增加实时队列压力与下游工作的关联诊断，帮助定位任务积压。

Apache SeaTunnel data integration platform. Added structured configuration validation results, a Mem0 Platform sink connector, and AI CLI diagnostics correlating realtime queue pressure with downstream work. Improved Mem0 response validation, checkpoint executor cleanup and coordinator tests.

> [#12233](https://github.com/apache/seatunnel/pull/12233) ✅ 新增 Mem0 Platform sink 连接器 / Add Mem0 Platform sink connector
> [#12065](https://github.com/apache/seatunnel/pull/12065) ✅ 增加结构化配置校验结果 / Add reusable structured config validation results
> [#12088](https://github.com/apache/seatunnel/pull/12088) ✅ 支持 Confluent-framed Avro payload / Support Confluent-framed Avro payloads
> [#12052](https://github.com/apache/seatunnel/pull/12052) ✅ 传播待处理作业插入中断 / Propagate interrupted pending-job insertion
> [#12992](https://github.com/apache/seatunnel/pull/12992) ✅ 关联实时队列压力与下游工作 / Correlate realtime queue pressure with downstream work
> [#12149](https://github.com/apache/seatunnel/pull/12149) ✅ 终态清理后停止检查点调度线程 / Stop checkpoint scheduler after terminal cleanup
> [#13295](https://github.com/apache/seatunnel/pull/13295) ✅ 校验 Mem0 接收响应 / Validate Mem0 acceptance responses
> [#12051](https://github.com/apache/seatunnel/pull/12051) ✅ 恢复协调器测试覆盖 / Activate coordinator tests after scheduler cleanup
> [#13292](https://github.com/apache/seatunnel/pull/13292) ✅ 完善 DynamicCompile 配置文档 / Rewrite DynamicCompile configuration guide
> [#13291](https://github.com/apache/seatunnel/pull/13291) ✅ 复用建表模板解析器 / Share the create-table template parser
> [#13264](https://github.com/apache/seatunnel/pull/13264) ✅ 支持 Hudi 独立 Kerberos 身份与安全资源回收 / Add per-client Kerberos authentication and safe resource cleanup for Hudi

**[agentscope-ai/agentscope-java](https://github.com/agentscope-ai/agentscope-java)**

面向 Java 的 Agent 应用框架。改进状态生命周期与工具执行链路：修复状态版本缓存泄漏，支持禁用内置 Web 工具，补齐 HITL 拒绝事件；完善模型思考输出、网关并发隔离和消息渠道的可靠性。

Java framework for agent applications. Improved state lifecycle, tool execution and model thinking output; added deterministic async timeout tests, isolated gateway turn leases per subscription and fixed GitLab reply delivery.

> [#3074](https://github.com/agentscope-ai/agentscope-java/pull/3074) ✅ 清理 slot version 缓存 / Evict slot version cache entries
> [#3075](https://github.com/agentscope-ai/agentscope-java/pull/3075) ✅ 支持禁用内置 Web 工具 / Allow disabling built-in web tools
> [#3137](https://github.com/agentscope-ai/agentscope-java/pull/3137) ✅ 解耦 DashScope 流式与思考模式 / Decouple DashScope streaming from thinking mode
> [#3104](https://github.com/agentscope-ai/agentscope-java/pull/3104) ✅ 补齐用户拒绝的 HITL 工具结果事件 / Emit tool result events for user-denied HITL calls
> [#3146](https://github.com/agentscope-ai/agentscope-java/pull/3146) ✅ 暴露 Ollama thinking 输出 / Surface Ollama thinking output as a ThinkingBlock
> [#3529](https://github.com/agentscope-ai/agentscope-java/pull/3529) ✅ 确定性验证异步等待超时 / Make async wait timeout tests deterministic
> [#3550](https://github.com/agentscope-ai/agentscope-java/pull/3550) ✅ 隔离网关订阅的执行租约 / Scope gateway turn leases to each subscription
> [#4356](https://github.com/agentscope-ai/agentscope-java/pull/4356) ✅ 修复 GitLab 回复路径重复编码 / Encode GitLab reply project paths once

---

## 原创项目 / Projects

**[openai-codex-adapter](https://github.com/CryoThrust/openai-codex-adapter)**

OpenAI Chat Completions ↔ Codex Responses API 协议适配层，覆盖流式事件、重试与兼容性处理。

Protocol adapter between OpenAI Chat Completions and Codex Responses API. Streaming events, retry logic, and compatibility handling.

**[codex-claude-executor](https://github.com/CryoThrust/codex-claude-executor)**

Codex 插件：将实现委托给 Claude Code，Codex 独立验证。实现、验证、审查边界清晰。

Codex plugin that delegates implementation to Claude Code with independent verification. Clean boundaries between implementation, verification, and review.

**[Sesh](https://github.com/CryoThrust/Sesh)**

原生 macOS Claude Code 会话管理工具，浏览、搜索、管理开发会话。

Native macOS app for browsing, searching, and managing Claude Code sessions.

**[agent-skills](https://github.com/CryoThrust/agent-skills)**

面向 Agent 研发的可复用工作流与工程化 Skill。

Reusable workflows and engineering skills for AI agent development.

---

> *Reliable AI systems are built at the boundaries: state, protocols, data, and failure recovery.*
