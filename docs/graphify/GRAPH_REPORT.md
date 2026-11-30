# Graph Report - Mac-developer-platform-agent  (2026-11-30)

## Corpus Check
- 122 files · ~148,761 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 7 file(s) not represented in the graph (top: (none) 4, .ini 2, .example 1)

## Summary
- 1419 nodes · 2780 edges · 118 communities (51 shown, 67 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 204 edges (avg confidence: 0.93)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- JiraIntegration
- redact()
- WorkflowEngine
- GitHubIntegration
- backend/webhooks/server.py
- cli()
- test_edge_cases.py
- Orchestrator
- integrations
- load_all_workflows()
- IronClawClient
- security/secrets.py
- asyncio
- test_webhook_security.py
- EventBus
- AgentEvent
- test_model_config.py
- test_webhooks_api.py
- package.json
- backend/main.py
- ConversationMemory
- SlackCommandGateway
- SlackIntegration
- api.ts
- compilerOptions
- ToolRegistry
- AgentEvent
- EventBus
- TestWorkflowEngine
- GmailIntegration
- test_ironclaw.py
- ToolRegistry
- test_agent.py
- JenkinsIntegration
- fixture
- patch
- get_secrets()
- args
- json
- _import_main()
- args
- test_deployment_readiness.py
- JiraIntegration
- github_webhook()
- args
- test_webhooks.py
- LLMClient
- Orchestrator
- AgentConversation
- WorkflowRun
- database/models.py
- ConfluenceIntegration
- app/page.tsx
- main.py
- Planner
- backend/database/models.py
- GmailIntegration
- TestModelConfigAPI
- workflows/build_failed.yaml
- workflows/jira_created.yaml
- workflows/pr_opened.yaml
- ConversationMemory
- AgentLog
- ToolSchema
- verify_webhook_signature()
- react
- Event
- TestToolRegistry
- layout.tsx
- asyncio
- backend/integrations/confluence.py
- IronClawAction
- _strip_html()
- ToolOutput
- TestAppWiring
- TestIronClawModelConfig
- logs/page.tsx
- TestGmailIntegration
- TestFastAPIAppImportable
- scripts
- TestGitHubWebhook
- TestWorkflowLoading
- TestAgentMemoryModel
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

## Communities (118 total, 67 thin omitted)

### Community 0 - "JiraIntegration"
Cohesion: 0.06
Nodes (6): ConfluenceIntegration, JiraIntegration, SlackIntegration, TestConfluenceIntegration, TestJiraIntegration, TestSlackIntegration

### Community 1 - "redact()"
Cohesion: 0.07
Nodes (9): redact(), RedactingFilter, TestSecurityEdgeCases, TestRedact, TestRedactingFilter, redact(), RedactingFilter, TestRedact (+1 more)

### Community 2 - "WorkflowEngine"
Cohesion: 0.13
Nodes (6): TestWorkflowEngineEdgeCases, TestWorkflowEngine, TestWorkflowAction, WorkflowEngine, WorkflowAction, WorkflowDefinition

### Community 4 - "GitHubIntegration"
Cohesion: 0.11
Nodes (4): GitHubIntegration, TestGitHubIntegration, GitHubIntegration, TestGitHubIntegration

### Community 5 - "backend/webhooks/server.py"
Cohesion: 0.10
Nodes (13): TestSessionManagement, api_agent_conversations(), api_events(), api_logs(), api_model_config(), api_status(), api_tools(), api_workflow_runs() (+5 more)

### Community 6 - "cli()"
Cohesion: 0.09
Nodes (7): _chat_loop(), _print_banner(), start_chat(), cli(), _setup_logging(), TestCLIChat, TestMainCLI

### Community 8 - "Orchestrator"
Cohesion: 0.13
Nodes (5): Orchestrator, TestOrchestratorEdgeCases, _async_tool(), TestOrchestrator, mock_tool()

### Community 9 - "integrations"
Cohesion: 0.07
Nodes (27): agent, log_file, log_level, name, version, enabled, database, url (+19 more)

### Community 10 - "load_all_workflows()"
Cohesion: 0.12
Nodes (5): TestWorkflowLoader, TestLoadAllWorkflows, TestLoadWorkflow, load_all_workflows(), load_workflow()

### Community 12 - "security/secrets.py"
Cohesion: 0.13
Nodes (4): AppSecrets, get_secrets(), verify_webhook_signature(), health()

### Community 13 - "asyncio"
Cohesion: 0.14
Nodes (3): _mock_response(), TestIronClawEdgeCases, TestSlackGatewayEdgeCases

### Community 14 - "test_webhook_security.py"
Cohesion: 0.10
Nodes (7): _github_signature(), secured_client(), _slack_signature(), TestGitHubWebhookSecurity, TestJenkinsWebhookSecurity, TestJiraWebhookSecurity, TestSlackWebhookSecurity

### Community 15 - "EventBus"
Cohesion: 0.12
Nodes (3): EventBus, TestWorkflowEngineLoad, WorkflowEngine

### Community 16 - "AgentEvent"
Cohesion: 0.16
Nodes (4): TestAgentEvent, AgentEvent, TestAgentEvent, TestEventBus

### Community 17 - "test_model_config.py"
Cohesion: 0.14
Nodes (5): _mock_get_response(), _mock_response(), TestAgentLogTable, TestModelTest, TestOpenRouterFallback

### Community 18 - "test_webhooks_api.py"
Cohesion: 0.10
Nodes (9): client(), TestDashboardAPIStatus, TestDashboardAPITools, TestDashboardAPIWorkflows, TestGitHubWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook (+1 more)

### Community 19 - "package.json"
Cohesion: 0.13
Nodes (19): devDependencies, autoprefixer@^10.4.0, postcss@^8.4.0, tailwindcss@^3.4.0, @types/node@^20.0.0, @types/react@^18.3.0, @types/react-dom@^18.3.0, typescript@^5.4.0 (+11 more)

### Community 20 - "backend/main.py"
Cohesion: 0.16
Nodes (8): _agent_summarize(), _build_orchestrator(), cli(), run(), _setup_logging(), _setup_workflow_engine(), webhook_server(), _wire_app()

### Community 21 - "ConversationMemory"
Cohesion: 0.19
Nodes (3): ConversationMemory, TestConversationMemory, TestConversationMemory

### Community 24 - "api.ts"
Cohesion: 0.16
Nodes (10): connectorColor(), ToolsPage(), statusBadge(), WorkflowRunsPage(), api, ConversationItem, ModelTestResult, ToolItem (+2 more)

### Community 25 - "compilerOptions"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 29 - "TestWorkflowEngine"
Cohesion: 0.16
Nodes (7): TestWorkflowAction, load_all_workflows(), load_workflow(), WorkflowAction, WorkflowDefinition, TestWorkflowDefinition, TestWorkflowEngine

### Community 31 - "test_ironclaw.py"
Cohesion: 0.21
Nodes (4): _mock_get_response(), _mock_response(), TestIronClawAction, TestIronClawClient

### Community 33 - "test_agent.py"
Cohesion: 0.19
Nodes (4): ActionPlan, PlanStep, TestPlanModels, TestToolCallPattern

### Community 35 - "fixture"
Cohesion: 0.13
Nodes (7): async_tool_func(), db_session(), mock_ironclaw_response(), _reset_db_globals(), _reset_secrets_cache(), sample_tool_func(), _tool()

### Community 37 - "get_secrets()"
Cohesion: 0.18
Nodes (4): TestAppSecrets, AppSecrets, get_secrets(), TestAppSecrets

### Community 38 - "args"
Cohesion: 0.12
Nodes (15): actions, args, description, on_failure, tool, body, channel, labels (+7 more)

### Community 39 - "json"
Cohesion: 0.23
Nodes (6): EventSource, TestEventSource, github_webhook(), jenkins_webhook(), jira_webhook(), slack_webhook()

### Community 40 - "_import_main()"
Cohesion: 0.18
Nodes (3): _import_main(), TestCLIEntryPoint, TestOrchestratorWiring

### Community 41 - "args"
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

### Community 50 - "WorkflowRun"
Cohesion: 0.18
Nodes (5): TestAgentConversationModel, TestWorkflowRunModel, TestDashboardAPIWorkflowRuns, WorkflowRun, TestWorkflowRunModel

### Community 51 - "database/models.py"
Cohesion: 0.26
Nodes (3): Base, CachedSummary, TestCachedSummaryModel

### Community 53 - "app/page.tsx"
Cohesion: 0.23
Nodes (6): StatusPage(), ModelSelector(), StatusCard(), StatusCardProps, ModelConfig, SystemStatus

### Community 54 - "main.py"
Cohesion: 0.29
Nodes (5): _build_orchestrator(), chat(), run(), _setup_workflow_engine(), webhook_server()

### Community 57 - "backend/database/models.py"
Cohesion: 0.27
Nodes (7): AgentMemory, Base, Event, get_engine(), get_session(), ToolOutput, WorkflowRun

### Community 61 - "workflows/build_failed.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 62 - "workflows/jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 63 - "workflows/pr_opened.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 67 - "verify_webhook_signature()"
Cohesion: 0.29
Nodes (3): TestVerifyWebhookSignature, verify_webhook_signature(), TestVerifyWebhookSignature

### Community 68 - "react"
Cohesion: 0.22
Nodes (9): dependencies, next@^14.2.0, react@^18.3.0, react-dom@^18.3.0, EventsPage(), sourceBadge(), EventItem, react (+1 more)

### Community 70 - "Event"
Cohesion: 0.25
Nodes (4): TestEventModel, TestDashboardAPIEvents, Event, TestEventModel

### Community 72 - "layout.tsx"
Cohesion: 0.31
Nodes (6): inter, metadata, RootLayout(), nav, Sidebar(), next

### Community 75 - "IronClawAction"
Cohesion: 0.29
Nodes (3): IronClawAction, IronClawResponse, TestIronClawResponse

### Community 78 - "ToolOutput"
Cohesion: 0.40
Nodes (3): TestToolOutputModel, ToolOutput, TestToolOutputModel

### Community 81 - "logs/page.tsx"
Cohesion: 0.33
Nodes (4): LEVEL_COLORS, LEVELS, LogsPage(), LogItem

### Community 84 - "scripts"
Cohesion: 0.40
Nodes (5): scripts, build, dev, lint, start

## Knowledge Gaps
- **67 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `get_secrets()` connect `get_secrets()` to `JiraIntegration`, `logging`, `GitHubIntegration`, `backend/webhooks/server.py`, `IronClawClient`, `security/secrets.py`, `test_webhook_security.py`, `backend/main.py`, `SlackIntegration`, `GmailIntegration`, `test_agent.py`, `JenkinsIntegration`, `patch`, `json`, `test_deployment_readiness.py`, `JiraIntegration`, `github_webhook()`, `test_webhooks.py`, `LLMClient`, `database/models.py`, `ConfluenceIntegration`, `main.py`, `backend/database/models.py`, `GmailIntegration`, `agent/orchestrator.py`, `backend/integrations/confluence.py`, `backend/integrations/github_integration.`?**
  _High betweenness centrality (0.108) - this node is a cross-community bridge._
- **Are the 22 inferred relationships involving `AgentEvent` (e.g. with `SlackCommandGateway` and `EventBus`) actually correct?**
  _`AgentEvent` has 22 INFERRED edges - model-reasoned connections that need verification._
- **Should `JiraIntegration` be split into smaller, more focused modules?**
  _Cohesion score 0.05550416281221091 - nodes in this community are weakly interconnected._
- **Why does `Orchestrator` connect `Orchestrator` to `ToolRegistry`, `test_agent.py`, `agent/orchestrator.py`, `test_edge_cases.py`, `asyncio`, `backend/main.py`, `ConversationMemory`, `main.py`, `.execute_tool()`, `Planner`, `backend/database/models.py`?**
  _High betweenness centrality (0.053) - this node is a cross-community bridge._
- **Should `redact()` be split into smaller, more focused modules?**
  _Cohesion score 0.0728744939271255 - nodes in this community are weakly interconnected._
- **Why does `AgentEvent` connect `AgentEvent` to `WorkflowEngine`, `backend/webhooks/server.py`, `test_edge_cases.py`, `json`, `load_all_workflows()`, `github_webhook()`, `asyncio`, `security/secrets.py`, `SlackCommandGateway`, `EventBus`, `TestWorkflowEngine`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Should `WorkflowEngine` be split into smaller, more focused modules?**
  _Cohesion score 0.12834224598930483 - nodes in this community are weakly interconnected._