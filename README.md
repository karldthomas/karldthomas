# Karl Thomas

**Principal Software Architect | Applied AI | Forward-Deployed Engineering | AWS & Customer Experience**

I’m Karl Thomas, a principal architect and hands-on builder focused on **applied AI**. I help organizations turn real customer and business needs into production systems, from shaping the architecture with stakeholders to building and delivering the solution. My work spans AI agents, grounded knowledge experiences, and modern cloud platforms on AWS. **Amazon Connect is one part of that work**, where AI capabilities meet customer and employee service.

## Projects

### [Amazon Connect + AgentCore RAG Case Management Demo](https://github.com/karldthomas/connect-agentcore-rag-case-management-demo)

A reference implementation of an AI-powered Amazon Connect contact center, using Nova Sonic and Q in Connect for voice conversations and Amazon Bedrock AgentCore Gateway to expose authenticated MCP tools. It grounds resident answers in a Bedrock Knowledge Base and routes confirmed maintenance requests through Connect workflows into Amazon Connect Cases, with authorization checks and human escalation paths.

### [FieldNexis: LangGraph Field Service Dispatch](https://www.miahotel.com https://github.com/karldthomas/fieldnexis-langgraph-dispatch-demo)

A synthetic field-service dispatch application and hands-on LangGraph tutorial demonstrating parts-aware technician dispatch, model-assisted option ranking, durable workflow execution, and human approval on AWS. Deterministic checks validate qualifications, schedules, parts compatibility, and stock; application-controlled transactions enforce authorization and inventory changes. The deployed console uses synthetic records and supports durable, resumable workflows.

### [Railroad Repair and Billing Assistant](https://github.com/karldthomas/railcar-repair-langchain-agentcore-demo)

A LangChain-powered web app for documenting synthetic freight-car repairs, researching rail repair references, and reviewing billing drafts. Its research agent uses RAG over curated eCFR and Railinc sources, with optional public web search through Amazon Bedrock AgentCore Gateway. Optional RAG evaluations use DeepEval and Ragas to assess answer quality and retrieval, alongside deterministic checks for source coverage and abstention on unsupported pricing questions. The app extracts repair facts for review, while application code validates billing codes and calculates totals; approvals and bill submissions are simulated, and no real bills are sent.

### [Agentic IT Service Desk: PydanticAI Demo](https://github.com/karldthomas/pydanticai-service-desk-demo)

A tutorial and web app for an AI-assisted employee help desk, built with FastAPI, Pydantic, and PydanticAI on Amazon Bedrock AgentCore Runtime. The agent searches support articles, checks synthetic VPN status, and looks up employee tickets; ticket creation requires an explicit confirmation flow. Cognito-backed identity scopes requests to the signed-in employee, and the demo uses synthetic data without connecting to real ticketing or remediation systems.

### [OpsFusion: AgentCore Multi-Agent Incident Investigation](https://github.com/karldthomas/opsec-agentcore-multiagent-demo)

A multi-agent orchestration demo for cloud incident investigation, built with Amazon Bedrock AgentCore. An application coordinator runs role-scoped telemetry, change, and data specialists in parallel; an orchestrator then reconciles their cited evidence, identifies gaps, and can request bounded follow-up investigations. The workflow makes the coordination between agents visible, with durable stages, scoped read-only tools, and deterministic evaluation around the agent sessions.

### [Northstar IT Operations Agent Harness Demo](https://github.com/karldthomas/northstar-agent-harness-demo)

A web application demonstrating an AI operations agent investigating incidents in a simulated enterprise environment. Built around Amazon Bedrock AgentCore Harness, it gathers evidence, recommends changes, pauses for human approval, applies approved synthetic remediations, and independently verifies the outcome. The console exposes durable run history and recovery while keeping all infrastructure and company data simulated.

### [Resolve Copilot: Bedrock Response Streaming Demo](https://github.com/karldthomas/resolve-bedrock-streaming-demo)

A serverless customer-support copilot that streams grounded Amazon Bedrock responses into an agent workspace. It combines API Gateway and Lambda response streaming, synthetic order and policy context, and versioned prompt and model configuration to produce a recommended decision, agent rationale, and editable customer reply. Human agents retain control of customer actions, with incomplete streams kept out of the final draft.

### [Meridian: Amplify Generative UI Demo](https://github.com/karldthomas/meridian-amplify-generative-ui-demo)

A synthetic procurement assurance app that evaluates whether a purchase can proceed using supplier, pricing, policy, budget, confidentiality, and approval evidence. Amazon Bedrock returns a conversational answer plus a structured UI composition rendered through AWS Amplify UI; server-side verification checks the facts, citations, and component schema before release. It demonstrates dynamic, evidence-backed interfaces while keeping business facts and rendering behavior under application control.


### [Cloud Operations MCP Server with Strands](https://github.com/karldthomas/cloud-operations-mcp-strands-demo)

A synthetic AWS cloud operations assistant built with Strands and a FastMCP server deployed on Amazon Bedrock AgentCore Runtime. It exposes typed tools for investigating simulated EC2, monitoring, security, cost, and dependency data, with authorization and resource-state checks at the server boundary. The demo illustrates guarded remediation requests while keeping mutation disabled in the deployed environment and never calling real AWS workload services.

### [LedgerFlow: AgentCore Financial Investigation Demo](https://github.com/karldthomas/ledgerflow-agentcore-demo)

A multi-tenant financial incident investigation agent that gathers tenant-scoped evidence from structured records and semantic documentation, then produces a cited report. Built with Amazon Bedrock AgentCore, Step Functions, and hybrid vector and BM25 retrieval, it demonstrates bounded autonomy, durable recovery from interrupted workflows, and read-only access to financial systems.

## Open-source Contributions

### [QnABot on AWS — Core Developer and Contributor](https://github.com/aws-solutions-library-samples/qnabot-on-aws)

Contributed architecture, reusable capabilities, and upstream enhancements to AWS’s open-source, multi-channel conversational AI solution. Separately led statewide self-service deployments integrating QnABot, Amazon Connect, and Amazon Kendra for high-volume citizen inquiries.

## Older Projects

### [Three-Stage Cross-Account Pipeline](https://github.com/karldthomas/service-catalog-framework-with-cross-account-codepipeline/tree/main/three-stage-cross-account-pipeline)

An AWS Service Catalog product demonstrating a three-stage, cross-account infrastructure delivery pipeline with AWS CodePipeline. It shows how a shared-services account can publish infrastructure products for deployment into application accounts, supporting account isolation across delivery environments.
