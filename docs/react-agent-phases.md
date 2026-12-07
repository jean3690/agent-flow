# ReAct Agent 分阶段实现

## 阶段一：节点内 ReAct Runtime

目标：先让工作流中可以拖入并执行 `react_agent` 节点，不改变现有 `llm`、`openai`、`deepseek` 等确定性 LLM 节点语义。

已落地边界：

- 新增 `react_agent` 节点类型，仍通过现有 `NodeExecutorFactory` 分发。
- 新增 `ReActAgentNodeExecutor`，在单个节点内部执行 `决策 -> 工具 -> 观察 -> 再决策` 循环。
- 新增 `AgentTool`、`AgentToolRegistry` 和首批内置工具：
  - `read_current_input`
  - `load_skill_detail`
  - `load_skill_reference`
- Agent 每轮只接受结构化 JSON 决策：
  - `tool_call`
  - `final_answer`
- 执行结果输出 `output`、`finalAnswer`、`toolTrace`、`steps`、`tokens`。
- 前端节点面板暴露 `ReAct Agent`，复用 LLM 配置面板，并增加 `maxSteps`。

阶段一限制：

- ReAct 循环由 `ReActAgentNodeExecutor` 内部控制，LangGraph 只看到一个普通节点。
- 工具调用轨迹会记录到节点输出中，但每一轮还不是独立的图节点。
- 前端节点面板已支持精细选择内置工具：读取当前输入、知识检索、记忆读写、图片生成、视频生成、视觉质检；联网搜索与网页读取由所选 MCP 工具自动派生。

## 阶段二：LangGraph 原生 Agent 状态机

状态：TypeScript 后端已落地。DAG 引擎仍使用节点内循环；`engineType=langgraph` 的工作流会把 ReAct 节点展开为原生状态图子图。

实现入口：

- `ts-backend/src/engine/executors.ts`：`executeInGraph()` 识别 ReAct 节点并调用 `runReActGraph()`。
- `ts-backend/src/engine/graph.ts`：工作流节点统一通过 `executeInGraph()` 执行，ReAct 节点内部是独立子图。

实际图结构：

```text
START -> agent_decide
agent_decide -- final --> END
agent_decide -- tool --> tool_execute
tool_execute -- max_steps --> END
tool_execute -- continue --> agent_decide
```

状态字段：

- `goal` / `currentInput`
- `stepCount` / `maxSteps`
- `pendingToolCall`
- `toolTrace`
- `finalAnswer` / `stopReason`
- `inputTokens` / `outputTokens` / `totalTokens`

路由原则：

- `agent_decide` 只负责调用模型并解析 `tool_call` / `final_answer`，不执行工具。
- `tool_execute` 只负责执行工具并记录观察结果，不调用模型。
- 达到 `maxSteps` 时先执行完当前工具，再以 `stopReason=max_steps` 结束，行为与阶段一循环保持一致。
- 每一轮决策和工具调用都会通过 `NODE_PROGRESS` SSE 事件回传，前端调试抽屉可逐轮看到执行轨迹。

后续可在此基础上接入 LangGraph checkpointer，实现跨请求的逐轮断点恢复；当前断点续跑仍只覆盖 DAG 引擎。
