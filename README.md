# Agentic Documents Assistant — Upgraded for Current AWS Tooling

An LLM assistant that answers complex questions from business documents through natural conversation — combining semantic search (RAG), SQL generation over extracted entities, and an LLM agent that decides which approach a given question needs.

This is a **modified, upgraded fork** of AWS's [`aws-agentic-document-assistant`](https://github.com/aws-samples/aws-agentic-document-assistant) sample repository, updated to deploy successfully against **current Bedrock models, current LangChain APIs, and current CDK/Node/SageMaker tooling** — none of which the original sample runs against unmodified anymore.

## Acknowledgement

This project is a modified version of AWS's [Agentic Documents Assistant](https://github.com/aws-samples/aws-agentic-document-assistant), originally designed by Mohamed Ali Jamaoui, with contributions from Giuseppe Hannen and Laurens ten Cate. The original repository is licensed under MIT-0. All credit for the underlying architecture — the RAG + SQL + ReAct agent design — belongs to the original authors; this fork focuses on bringing the deployment and integration layer forward to current tooling.

## What's different from the original

The original repo's `README` and code assume tooling versions from when it was published. Deploying it unmodified today fails at multiple points. This fork fixes:

- **CDK/Node tooling drift** — Aurora PostgreSQL engine version conflicts, CDK CLI/library version mismatches, Amplify's Node 18 deprecation
- **Bedrock model lifecycle** — the original pins `anthropic.claude-v2`, which (along with `claude-instant-v1` and early `claude-3-haiku`) has since been retired or marked legacy by AWS
- **The completion-to-chat API migration** — Claude 3+ models require LangChain's `BedrockChat` class and the Messages API, not the older completion-style `Bedrock` class the original code uses
- **Cross-region inference profiles** — current high-demand models require inference profile IDs (`us.anthropic...`) rather than bare model IDs, which also required a workaround for an upstream LangChain provider-detection bug
- **A silent agent-bypass default** — the original Lambda handler defaults to a plain conversational mode that never invokes the SQL or semantic search tools at all
- **A subtle SQL-generation bug** — the original SQL chain's output-parsing logic relied on completion-API-style text continuation, which breaks silently under the chat API

Full details of every fix are documented in [`upgrade-guide.md`](./upgrade-guide.md).

## Key features (from the original design)

- Semantic search (RAG) to answer factual questions from documents
- Structured entity extraction and SQL query generation for analytical questions
- A ReAct-pattern LLM agent that determines whether a question needs search, SQL, or both

## Architecture overview

Backend: TypeScript CDK — Lambda, Aurora PostgreSQL Serverless (with `pgvector`), VPC endpoints, Cognito, API Gateway
Frontend: TypeScript CDK — Next.js chat app hosted on AWS Amplify with Cognito authentication
Data pipeline: SageMaker notebook/pipeline — loads entities into SQL and builds the semantic search index

## Getting started

### Prerequisites

- An AWS account with IAM permissions for CloudFormation, Lambda, RDS, IAM, Amplify, and SageMaker
- Bedrock access to a current Anthropic Claude model and Amazon Titan embeddings, in a supported region
- Node.js, npm, Git, AWS CDK CLI, AWS CLI configured
- **Docker Desktop** — required to build the agent Lambda's container image

### Installation

1. Clone this repository
2. **Backend:**
   ```bash
   cd backend
   npm install
   npx cdk bootstrap   # only if this is your first CDK use in this account/region
   npx cdk deploy
   ```
   Note the stack outputs — API endpoint, Cognito User Pool ID/Client ID, and the SageMaker IAM policy ARN.
3. **Frontend:**
   ```bash
   cd ../frontend
   npm install
   npx cdk deploy
   ```
   Trigger the first Amplify build from the console once the CI/CD stack is ready.
4. **Load data:** run the SageMaker pipeline notebook in `data-pipelines/` to populate the SQL entities table and the semantic search index. See `upgrade-guide.md` for the current, working approach if you hit SageMaker SDK v3 or service quota issues.
5. **Update the Bedrock model ID:** set `/AgenticLLMAssistant/llm_model_id` in Parameter Store to a currently active model (check via `bedrock.list_foundation_models()`), using the cross-region inference profile form if required (e.g. `us.anthropic.claude-haiku-4-5-...`).

### Clean up

```bash
cd backend && npx cdk destroy
cd ../frontend && npx cdk destroy
```

## License

This project is licensed under the MIT License — see [`LICENSE`](./LICENSE) for details. The original upstream project remains licensed under MIT-0.
