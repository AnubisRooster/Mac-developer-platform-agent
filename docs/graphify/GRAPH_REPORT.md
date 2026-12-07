# Graph Report - Mac-developer-platform-agent  (2026-12-07)

## Corpus Check
- 122 files · ~149,597 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 7 file(s) not represented in the graph (top: (none) 4, .ini 2, .example 1)

## Summary
- 1419 nodes · 2780 edges · 112 communities (44 shown, 68 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 204 edges (avg confidence: 0.93)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- logging
- redact()
- JiraIntegration
- api.ts
- package.json
- backend/webhooks/server.py
- cli()
- WorkflowEngine
- Orchestrator
- integrations
- test_edge_cases.py
- IronClawClient
- test_webhook_security.py
- load_all_workflows()
- asyncio
- AgentEvent
- test_model_config.py
- test_webhooks_api.py
- backend/main.py
- ConversationMemory
- SlackCommandGateway
- SlackIntegration
- compilerOptions
- ToolRegistry
- EventBus
- EventBus
- GmailIntegration
- GmailIntegration
- test_ironclaw.py
- ToolRegistry
- test_agent.py
- GitHubIntegration
- SlackIntegration
- fixture
- patch
- args
- json
- _import_main()
- GitHubIntegration
- WorkflowDefinition
- args
- test_deployment_readiness.py
- AgentEvent
- JiraIntegration
- github_webhook()
- args
- test_webhooks.py
- LLMClient
- Orchestrator
- AgentConversation
- ConfluenceIntegration
- database/models.py
- main.py
- Planner
- backend/database/models.py
- TestModelConfigAPI
- workflows/build_failed.yaml
- workflows/jira_created.yaml
- workflows/pr_opened.yaml
- ConversationMemory
- AgentLog
- ToolSchema
- verify_webhook_signature()
- backend/tests/test_database.py
- WorkflowRun
- TestToolRegistry
- asyncio
- TestWorkflowEngine
- IronClawAction
- get_secrets()
- _strip_html()
- Event
- ToolOutput
- TestAppWiring
- TestIronClawModelConfig
- .run_workflow()
- TestFastAPIAppImportable
- TestGitHubWebhook
- TestWorkflowLoading
- TestWorkflowEngineLoad
- TestDatabaseTablesExist
- next.config.js
- db_session()

## God Nodes (most connected - your core abstractions)
1. `get_secrets()` - 67 edges
2. `AgentEvent` - 66 edges
3. `AgentEvent` - 35 edges
4. `Orchestrator` - 33 edges
5. `WorkflowEngine` - 33 edges
6. `ConversationMemory` - 31 edges
7. `EventBus` - 29 edges
8. `get_session()` - 28 edges
9. `IronClawClient` - 27 edges
10. `WorkflowDefinition` - 24 edges

## Surprising Connections (you probably didn't know these)
- `Orchestrator` --uses--> `ConversationMemory`  [INFERRED]
  backend/agent/orchestrator.py → agent/memory.py
- `Orchestrator` --uses--> `ToolOutput`  [INFERRED]
  agent/orchestrator.py → backend/database/models.py
- `TestOrchestrator` --uses--> `Orchestrator`  [INFERRED]
  tests/test_agent.py → agent/orchestrator.py
- `TestPlanner` --uses--> `ActionPlan`  [INFERRED]
  tests/test_agent.py → agent/planner.py
- `db_session()` --uses--> `Base`  [INFERRED]
  tests/test_database.py → backend/database/models.py

## Import Cycles
- None detected.

## Communities (112 total, 68 thin omitted)

### Community 0 - "logging"
Cohesion: 0.05
Nodes (4): _strip_html(), AppSecrets, get_secrets(), verify_webhook_signature()

### Community 1 - "redact()"
Cohesion: 0.06
Nodes (11): redact(), RedactingFilter, TestSecurityEdgeCases, TestRedact, TestRedactingFilter, AppSecrets, redact(), RedactingFilter (+3 more)

### Community 2 - "JiraIntegration"
Cohesion: 0.06
Nodes (6): ConfluenceIntegration, JenkinsIntegration, JiraIntegration, TestConfluenceIntegration, TestJenkinsIntegration, TestJiraIntegration

### Community 3 - "api.ts"
Cohesion: 0.08
Nodes (24): EventsPage(), sourceBadge(), LEVEL_COLORS, LEVELS, LogsPage(), StatusPage(), connectorColor(), ToolsPage() (+16 more)

### Community 4 - "package.json"
Cohesion: 0.07
Nodes (35): dependencies, next@^14.2.0, react@^18.3.0, react-dom@^18.3.0, devDependencies, autoprefixer@^10.4.0, postcss@^8.4.0, tailwindcss@^3.4.0 (+27 more)

### Community 5 - "backend/webhooks/server.py"
Cohesion: 0.10
Nodes (13): TestSessionManagement, api_agent_conversations(), api_events(), api_logs(), api_model_config(), api_status(), api_tools(), api_workflow_runs() (+5 more)

### Community 6 - "cli()"
Cohesion: 0.09
Nodes (7): _chat_loop(), _print_banner(), start_chat(), cli(), _setup_logging(), TestCLIChat, TestMainCLI

### Community 7 - "WorkflowEngine"
Cohesion: 0.16
Nodes (5): TestWorkflowEngineEdgeCases, TestWorkflowEngine, WorkflowEngine, WorkflowAction, WorkflowDefinition

### Community 8 - "Orchestrator"
Cohesion: 0.13
Nodes (5): Orchestrator, TestOrchestratorEdgeCases, _async_tool(), TestOrchestrator, mock_tool()

### Community 9 - "integrations"
Cohesion: 0.07
Nodes (27): agent, log_file, log_level, name, version, enabled, database, url (+19 more)

### Community 12 - "test_webhook_security.py"
Cohesion: 0.11
Nodes (7): _github_signature(), secured_client(), _slack_signature(), TestGitHubWebhookSecurity, TestJenkinsWebhookSecurity, TestJiraWebhookSecurity, TestSlackWebhookSecurity

### Community 13 - "load_all_workflows()"
Cohesion: 0.14
Nodes (5): TestWorkflowLoader, TestLoadAllWorkflows, TestLoadWorkflow, load_all_workflows(), load_workflow()

### Community 14 - "asyncio"
Cohesion: 0.15
Nodes (3): _mock_response(), TestIronClawEdgeCases, TestSlackGatewayEdgeCases

### Community 15 - "AgentEvent"
Cohesion: 0.16
Nodes (4): TestAgentEvent, AgentEvent, TestAgentEvent, TestEventBus

### Community 16 - "test_model_config.py"
Cohesion: 0.14
Nodes (5): _mock_get_response(), _mock_response(), TestAgentLogTable, TestModelTest, TestOpenRouterFallback

### Community 17 - "test_webhooks_api.py"
Cohesion: 0.10
Nodes (9): client(), TestDashboardAPIStatus, TestDashboardAPITools, TestDashboardAPIWorkflows, TestGitHubWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook (+1 more)

### Community 18 - "backend/main.py"
Cohesion: 0.16
Nodes (8): _agent_summarize(), _build_orchestrator(), cli(), run(), _setup_logging(), _setup_workflow_engine(), webhook_server(), _wire_app()

### Community 19 - "ConversationMemory"
Cohesion: 0.19
Nodes (3): ConversationMemory, TestConversationMemory, TestConversationMemory

### Community 22 - "compilerOptions"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 28 - "test_ironclaw.py"
Cohesion: 0.21
Nodes (4): _mock_get_response(), _mock_response(), TestIronClawAction, TestIronClawClient

### Community 30 - "test_agent.py"
Cohesion: 0.19
Nodes (4): ActionPlan, PlanStep, TestPlanModels, TestToolCallPattern

### Community 33 - "fixture"
Cohesion: 0.13
Nodes (7): async_tool_func(), db_session(), mock_ironclaw_response(), _reset_db_globals(), _reset_secrets_cache(), sample_tool_func(), _tool()

### Community 35 - "args"
Cohesion: 0.12
Nodes (15): actions, args, description, on_failure, tool, body, channel, labels (+7 more)

### Community 36 - "json"
Cohesion: 0.27
Nodes (6): EventSource, github_webhook(), health(), jenkins_webhook(), jira_webhook(), slack_webhook()

### Community 37 - "_import_main()"
Cohesion: 0.18
Nodes (3): _import_main(), TestCLIEntryPoint, TestOrchestratorWiring

### Community 39 - "WorkflowDefinition"
Cohesion: 0.20
Nodes (7): TestWorkflowAction, load_all_workflows(), load_workflow(), WorkflowAction, WorkflowDefinition, TestWorkflowAction, TestWorkflowDefinition

### Community 40 - "args"
Cohesion: 0.13
Nodes (14): actions, args, description, on_failure, tool, channel, github_url, pr_number (+6 more)

### Community 44 - "github_webhook()"
Cohesion: 0.26
Nodes (8): github_webhook(), jenkins_webhook(), jira_webhook(), _persist_log(), set_model_config(), set_openrouter_key(), slack_webhook(), test_model()

### Community 45 - "args"
Cohesion: 0.14
Nodes (13): actions, args, description, on_failure, tool, build_number, channel, instruction (+5 more)

### Community 46 - "test_webhooks.py"
Cohesion: 0.14
Nodes (5): client(), TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook, TestSlackWebhook

### Community 47 - "LLMClient"
Cohesion: 0.23
Nodes (3): LLMClient, _agent_summarize(), TestLLMClient

### Community 49 - "AgentConversation"
Cohesion: 0.18
Nodes (3): AgentConversation, TestAPIEndpointEdgeCases, TestDashboardAPIConversations

### Community 51 - "database/models.py"
Cohesion: 0.27
Nodes (3): Base, CachedSummary, TestCachedSummaryModel

### Community 52 - "main.py"
Cohesion: 0.29
Nodes (5): _build_orchestrator(), chat(), run(), _setup_workflow_engine(), webhook_server()

### Community 55 - "backend/database/models.py"
Cohesion: 0.27
Nodes (7): AgentMemory, Base, Event, get_engine(), get_session(), ToolOutput, WorkflowRun

### Community 58 - "workflows/build_failed.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 59 - "workflows/jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 60 - "workflows/pr_opened.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 64 - "verify_webhook_signature()"
Cohesion: 0.29
Nodes (3): TestVerifyWebhookSignature, verify_webhook_signature(), TestVerifyWebhookSignature

### Community 65 - "backend/tests/test_database.py"
Cohesion: 0.22
Nodes (3): TestAgentConversationModel, TestAgentMemoryModel, TestEventModel

### Community 66 - "WorkflowRun"
Cohesion: 0.25
Nodes (4): TestWorkflowRunModel, TestDashboardAPIWorkflowRuns, WorkflowRun, TestWorkflowRunModel

### Community 70 - "IronClawAction"
Cohesion: 0.29
Nodes (3): IronClawAction, IronClawResponse, TestIronClawResponse

### Community 73 - "Event"
Cohesion: 0.33
Nodes (3): TestDashboardAPIEvents, Event, TestEventModel

### Community 74 - "ToolOutput"
Cohesion: 0.40
Nodes (3): TestToolOutputModel, ToolOutput, TestToolOutputModel

## Knowledge Gaps
- **68 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `get_secrets()` connect `get_secrets()` to `logging`, `redact()`, `JiraIntegration`, `backend/webhooks/server.py`, `IronClawClient`, `test_webhook_security.py`, `backend/main.py`, `SlackIntegration`, `GmailIntegration`, `GmailIntegration`, `test_agent.py`, `GitHubIntegration`, `SlackIntegration`, `patch`, `json`, `GitHubIntegration`, `test_deployment_readiness.py`, `JiraIntegration`, `github_webhook()`, `test_webhooks.py`, `LLMClient`, `ConfluenceIntegration`, `database/models.py`, `main.py`, `backend/database/models.py`?**
  _High betweenness centrality (0.108) - this node is a cross-community bridge._
- **Are the 22 inferred relationships involving `AgentEvent` (e.g. with `SlackCommandGateway` and `EventBus`) actually correct?**
  _`AgentEvent` has 22 INFERRED edges - model-reasoned connections that need verification._
- **Should `logging` be split into smaller, more focused modules?**
  _Cohesion score 0.050888286660644384 - nodes in this community are weakly interconnected._
- **Why does `Orchestrator` connect `Orchestrator` to `logging`, `asyncio`, `test_edge_cases.py`, `backend/main.py`, `ConversationMemory`, `main.py`, `.execute_tool()`, `Planner`, `backend/database/models.py`, `ToolRegistry`, `test_agent.py`?**
  _High betweenness centrality (0.053) - this node is a cross-community bridge._
- **Should `redact()` be split into smaller, more focused modules?**
  _Cohesion score 0.05939716312056738 - nodes in this community are weakly interconnected._
- **Why does `AgentEvent` connect `AgentEvent` to `logging`, `json`, `backend/webhooks/server.py`, `TestWorkflowEngine`, `WorkflowEngine`, `test_edge_cases.py`, `github_webhook()`, `load_all_workflows()`, `asyncio`, `SlackCommandGateway`, `EventBus`, `EventBus`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Should `JiraIntegration` be split into smaller, more focused modules?**
  _Cohesion score 0.05550416281221091 - nodes in this community are weakly interconnected._