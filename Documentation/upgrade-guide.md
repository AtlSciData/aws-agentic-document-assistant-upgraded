# Upgrading AWS's Agentic Document Assistant for Today's Tooling
### A field guide to deploying `aws-samples/aws-agentic-document-assistant` on current AWS, LangChain, and Bedrock versions

---

## Why this guide exists

AWS's [Agentic Documents Assistant](https://github.com/aws-samples/aws-agentic-document-assistant) is a genuinely well-designed reference architecture: a Bedrock-powered agent that reasons over both unstructured documents (via semantic search) and structured data (via generated SQL), choosing the right tool per question. But it was written against a specific snapshot of AWS's tooling and the LangChain ecosystem — both of which have moved substantially since. Deploying it today, unmodified, fails at multiple points: some cosmetic, some architectural.

This guide documents every fix required to bring the repo forward to current tooling, in the order you'll actually hit them. It's written both as a **record of the upgrade** and as a **replicable runbook** — follow it in order and you'll end up with a working deployment on today's AWS, without needing to rediscover each issue independently.

**Two-part structure:**
- **Part 1 — Infrastructure Upgrade**: getting the CDK stacks, database, and frontend hosting deployed on current tooling
- **Part 2 — AI Layer Upgrade**: getting the Bedrock/LangChain-powered agent actually working against today's model catalog and APIs

---

# Part 1 — Infrastructure Upgrade

## 1.1 Prerequisites

- AWS account with IAM permissions for CloudFormation, Lambda, RDS, IAM, Amplify, SageMaker
- Bedrock model access enabled in a supported region (recommend `us-east-1` or `us-west-2` — note: as of late 2025, Bedrock retired the old manual "Model access" grant page; models now activate automatically on first invocation, though **first-time Anthropic model use still requires submitting brief use-case details** through the console)
- Node.js, npm, Git, AWS CDK CLI, AWS CLI configured
- **Docker Desktop** — required for building the Lambda's container image locally; this is non-optional for this repo since one of its Lambda functions deploys as a Docker image, not a zip

## 1.2 Clone and install

```bash
git clone https://github.com/aws-samples/aws-agentic-document-assistant.git
cd aws-agentic-document-assistant/backend
npm install
```

## 1.3 First upgrade needed: align the CDK CLI and `aws-cdk-lib`

**Symptom:** `cdk deploy` fails with an Aurora PostgreSQL version error like:
```
Cannot find upgrade target from 15.10 with requested version 15.3
```

**Root cause:** the repo's CDK code pins an old Aurora PostgreSQL engine version constant. If a prior partial deployment already exists, Aurora may have auto-upgraded past that version, and CDK refuses to "downgrade" it back. Attempting to fix this by editing the version string directly often fails too, because the installed `aws-cdk-lib` may not even have the newer version constant defined.

**Fix:**
```bash
npm install aws-cdk-lib@latest
npm install aws-cdk@latest --save-dev
```
Then confirm the CLI and library are in sync:
```bash
npx cdk --version
```
If `cdk bootstrap` was run under an older CDK library version, you may also see a **cloud assembly schema version mismatch** — resolved by the same upgrade, since `cdk bootstrap` re-runs safely and updates the existing bootstrap stack in place.

## 1.4 Deploy the backend

```bash
npx cdk bootstrap   # only needed once per AWS account/region
npx cdk deploy
```

`cdk bootstrap` creates a one-time, account+region-scoped support stack (`CDKToolkit`) — an S3 staging bucket, an ECR repo, and IAM roles CDK itself needs to deploy anything. It's shared across every CDK project in that account/region, not specific to this repo.

**Save the stack outputs** — you'll need all of them repeatedly:
- API Gateway endpoint
- Cognito User Pool ID and Client ID
- The SageMaker IAM policy ARN (`sageMakerPostgresDBAccessIAMPolicyARN`)

## 1.5 Deploy the frontend

```bash
cd ../frontend
npm install
npx cdk deploy
```

This provisions an **AWS Amplify** app wired to a **CodeCommit** repository as its CI/CD source — it does not upload static files directly. After deploy, go to the Amplify console and trigger the first build manually.

## 1.6 Second upgrade needed: Node.js version in the Amplify build spec

**Symptom (build attempt 1):**
```
# Executing command: nvm use 18
N/A: version "v18" is not yet installed.
!!! Build failed
```

**Symptom (build attempt 2, after a naive fix):**
```
❌ NODE.JS VERSION NOT SUPPORTED
AWS Amplify Console has ended support for Node.js 14, 16, and 18.
```

**Root cause:** the repo's `amplify.yml` build spec pins Node 18. Amplify's build image no longer ships it, and shortly after, Amplify fully deprecated Node 18 support entirely.

**Important gotcha:** editing build settings in the **Amplify console** has no effect if an `amplify.yml` file exists inside the actual source repository — the in-repo file always takes precedence. Since Amplify's source here is CodeCommit (not your local clone or GitHub), the fix must be made **directly in the CodeCommit console**.

**Fix:** open `amplify.yml` in the CodeCommit console, change:
```yaml
nvm use 18
```
to:
```yaml
nvm install 20 && nvm use 20
```
Commit directly to `main` — this auto-triggers a fresh Amplify build.

## 1.7 Verify

Open the Amplify app URL, sign up via the Cognito login screen, and log in. At this point the UI works, but the assistant has no data yet — Part 1 ends here; data loading and the AI layer come next.

---

## Part 1 — Cost management notes

| Resource | Idle cost behavior |
|---|---|
| Aurora Serverless v2 | Bills continuously at its configured minimum ACU — does **not** pause to zero like Serverless v1 did. Stop it via RDS console when not actively working (auto-restarts after 7 days if left stopped) |
| NAT Gateway | CDK's default VPC construct creates one per Availability Zone — often 2 by default. Each bills hourly regardless of traffic. Reduce with `natGateways: 1` in the VPC construct, or eliminate entirely by adding VPC interface endpoints for every AWS service your Lambda calls (Secrets Manager, Bedrock, S3, DynamoDB) |
| VPC interface endpoints | Small continuous hourly charge each — not worth removing individually |
| Amplify hosting, Lambda, API Gateway, Cognito | Effectively free at low/solo usage — pay-per-use or generous free tier |

---

# Part 2 — AI Layer Upgrade

This is the larger, more interesting upgrade: making the actual agent work against current Bedrock models and the current LangChain API surface. The original repo was written when **Claude v2**, the old **completion-style Bedrock API**, and an older LangChain (`langchain`, pre-split) were current. All three have changed.

## 2.1 Loading the underlying data

The repo's intended path is a **SageMaker Pipeline** (`data-pipelines/04-sagemaker-pipeline-for-documents-processing.ipynb`), run inside **SageMaker Studio**. Two upgrade issues surface immediately:

**Issue: SageMaker SDK v3 restructuring**
```
ModuleNotFoundError: `sagemaker.workflow` was removed in the SageMaker Python SDK v3. Use `Pipeline`.
```
**Fix:** pin the SDK to a v2.x release rather than rewriting every import:
```python
!pip install "sagemaker<3" --quiet
```
Restart the kernel after installing.

**Issue: account-level service quota**
```
The account-level service limit 'ml.m5.large for processing job usage' is 0 Instances
```
New/lightly-used accounts often default to a **zero quota** for SageMaker Processing Job instance types. Request an increase via **Service Quotas console → Amazon SageMaker → search the specific quota → Request increase at account level**. Small requests (0→1) are often auto-approved quickly, but if you're testing and don't want to wait:

**Practical alternative used in this upgrade:** bypass Processing Jobs entirely and run the underlying scripts (`load_sql_tables.py`, `prepare_and_load_embeddings.py`, found in `data-pipelines/scripts/`) **directly as notebook cells**, using the notebook's own compute instead of spinning up separate managed jobs. This works because the scripts' actual logic — reading files, connecting to Postgres, calling Bedrock — doesn't inherently require Processing Job orchestration for a small, one-off data load; that layer exists for production-scale repeatability, not because the work needs special hardware.

## 2.2 SageMaker Unified Studio, and its added complexity

As of this writing, AWS's console increasingly defaults new SageMaker domains into **SageMaker Unified Studio** — a heavier, project/blueprint-based experience layered on top of classic SageMaker Studio. This repo's README assumes the classic, simpler flow. Practical notes for anyone hitting Unified Studio instead:

- Use **Standard setup**, not Quick setup, so you can select **your existing backend VPC** rather than a new, disconnected one — the notebook environment needs a network path to your private Aurora cluster
- Choose **VPC only** network access, and select the **specific subnets** where your VPC endpoints already live (check under **VPC console → Endpoints** for the exact subnet IDs)
- Enabling the **Tooling blueprint** is required to get an actual JupyterLab compute environment — a "project profile" (e.g., "All capabilities") must exist and include Tooling before it's selectable during project creation
- Every "role" prompt (Domain Execution role, Provisioning role, Manage Access role, Query Execution role) can safely be "create new" for a first-time, solo setup
- Unified Studio issues its own project-scoped IAM role (named like `datazone_usr_role_...`), **separate** from any role you configure at the domain level — permissions attached to the domain's execution role do not automatically carry over to this role

## 2.3 IAM permissions gaps you will hit, in order

Working through the notebook against Aurora and Bedrock surfaces a predictable sequence of `AccessDeniedException` errors on the Unified Studio project role — each needs an explicit fix:

| Missing permission | Fix |
|---|---|
| `ssm:GetParameter` | Attach the backend stack's own `sageMakerPostgresDBAccessIAMPolicy...` (from the CDK output) to the `datazone_usr_role_...` role |
| `ssm:GetParametersByPath` | Add inline policy granting `ssm:GetParameter`, `ssm:GetParameters`, `ssm:GetParametersByPath` on `arn:aws:ssm:<region>:<account>:parameter/AgenticLLMAssistant/*` |
| `bedrock:InvokeModel` | Add inline policy granting `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` on the foundation-model ARN, scoped to whichever region your `bedrock_region` SSM parameter actually points at |

**A note on regions:** this repo deliberately separates *where your infrastructure runs* (`us-east-1` in this case) from *where Bedrock inference happens* (`config.bedrock_region`, e.g. `us-west-2`) — check the `/AgenticLLMAssistant/bedrock_region` SSM parameter before debugging what looks like a permissions issue; it may actually be a region mismatch.

## 2.4 Network access from SageMaker to Aurora

**Symptom:**
```
OperationalError: connection to server at "...rds.amazonaws.com" ... Connection timed out
```

**Root cause:** Aurora's security group only allows inbound Postgres traffic (port 5432) from specific, pre-approved source security groups (originally: the Lambda function's SG, and a `ProcessingSecurityGroup` the repo's authors anticipated for classic SageMaker Processing Jobs). Unified Studio assigns your notebook environment its **own**, different security group, which Aurora's rules don't recognize.

**Fix:** identify your notebook's actual security group (check its ENI under **EC2 console → Network Interfaces**, filtered by your project name), then add a new inbound rule to Aurora's security group:
- Type: PostgreSQL, Port: 5432, Source: your notebook's security group ID

## 2.5 The `langchain-community` split

**Symptom (Lambda logs):**
```
Unable to import module 'handler': Module langchain_community.llms not found.
```

**Root cause:** newer `langchain` releases split LLM/vectorstore/embeddings integrations into a separate `langchain-community` package. The repo's `requirements.txt` lists `langchain` unpinned, so a fresh Docker build picks up a version expecting the split, without the new package listed.

**Fix — `requirements.txt`:**
```
langchain==0.1.20
langchain-community==0.0.38
```
Pinning both (rather than leaving them open) prevents the same class of break recurring on a future rebuild.

## 2.6 Retired and legacy Bedrock models

Expect to cycle through this sequence, since Bedrock has aggressively sunset older models:

1. `anthropic.claude-v2` → `ResourceNotFoundException: This model version has reached the end of its life`
2. `anthropic.claude-instant-v1` → same error, also retired
3. `anthropic.claude-3-haiku-20240307-v1:0` → different error: `Access denied. This Model is marked by provider as Legacy and you have not been actively using the model`

**Practical fix:** don't guess model IDs one at a time. Query what's genuinely active, directly:
```python
import boto3
bedrock = boto3.client("bedrock", region_name="us-west-2")
for m in bedrock.list_foundation_models()["modelSummaries"]:
    if "claude" in m["modelId"].lower():
        print(m["modelId"], "-", m.get("modelLifecycle", {}).get("status"))
```
Pick one showing `ACTIVE`, and update `/AgenticLLMAssistant/llm_model_id` in Parameter Store — no redeploy needed, this is read at runtime.

**Also expect:** first-time use of an Anthropic model on a given account may prompt a **use-case disclosure form** directly on the model's detail page in the Bedrock console — a one-time requirement, distinct from IAM permissions.

## 2.7 Claude 3+ requires the chat model class, not the legacy LLM class

**Symptom:**
```
ValidationError: 1 validation error for Bedrock
Claude v3 models are not supported by this LLM. Please use `from langchain_community.chat_models import BedrockChat` instead.
```

**Root cause:** the repo's code instantiates the old, completion-API-oriented `Bedrock` LLM class. Claude 3+ models require Bedrock's newer **Messages API**, which only the `BedrockChat` class supports.

**Fix — apply in *every* file that instantiates it** (this repo has it in **two** places: `handler.py` and `tools.py`):
```python
# before
from langchain_community.llms import Bedrock
claude_llm = Bedrock(
    model_id=config.llm_model_id,
    client=bedrock_runtime,
    model_kwargs={"max_tokens_to_sample": 500, "temperature": 0.0},
)

# after
from langchain_community.chat_models import BedrockChat
claude_llm = BedrockChat(
    model_id=config.llm_model_id,
    client=bedrock_runtime,
    model_kwargs={"max_tokens": 500, "temperature": 0.0},
)
```
Note the parameter rename too: `max_tokens_to_sample` (completion API) → `max_tokens` (messages API).

Downstream chains built on standard LangChain constructs (`RetrievalQA`, `ConversationChain`, `LLMChain`) handle either LLM type transparently — no changes needed there.

## 2.8 Cross-region inference profiles break provider auto-detection

**Symptom:**
```
NotImplementedError: Provider us model does not support chat.
```

**Root cause:** many current Claude models require invocation via a **cross-region inference profile ID** (a `us.` or `eu.` prefix on the model ID) rather than the bare model ID, due to on-demand throughput restrictions on newer models:
```
ValidationException: Invocation of model ID ... with on-demand throughput isn't supported. Retry your request with the ID or ARN of an inference profile.
```
Once you switch the SSM parameter to the prefixed form (`us.anthropic.claude-haiku-4-5-...`), a **second**, unrelated bug appears: `BedrockChat`'s internal provider-detection logic naively splits the model ID on `.` and takes the first segment as the "provider" — yielding `us` instead of `anthropic`. This is a [documented upstream bug](https://github.com/langchain-ai/langchain-aws/issues/181).

**Fix:** pass `provider` explicitly to bypass the broken auto-detection, in both files from 2.7:
```python
claude_llm = BedrockChat(
    model_id=config.llm_model_id,
    client=bedrock_runtime,
    model_kwargs={"max_tokens": 500, "temperature": 0.0},
    provider="anthropic",
)
```

## 2.9 AWS Marketplace subscription gate

**Symptom:**
```
AccessDeniedException: Model access is denied due to IAM user or service role is not authorized to perform the required AWS Marketplace actions (aws-marketplace:ViewSubscriptions, aws-marketplace:Subscribe)
```

**Root cause:** some Bedrock models are distributed via AWS Marketplace under the hood; first invocation from a given IAM role triggers an auto-subscribe attempt that fails without explicit permission.

**Fix — add to the Lambda's execution role** (not the SageMaker notebook role — a different role entirely):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["aws-marketplace:ViewSubscriptions", "aws-marketplace:Subscribe"],
    "Resource": "*"
  }]
}
```

## 2.10 A silent default that skips the agent entirely

**Symptom:** the app responds fluently to factual questions, but SQL/analytical questions get generic "I don't have that data" answers with **no tool-use trace at all** in the logs — no `Thought:`/`Action:`/`Observation:` sequence.

**Root cause:** `handler.py` defaults to conversational mode when the frontend doesn't explicitly specify a chat type:
```python
chatbot_type = event.get("chatbot_type", "basic")
```
`"basic"` mode uses a plain `ConversationChain` with **no access to your SQL or semantic search tools at all** — meaning factual answers up to this point may have come from Claude's own general training knowledge (which does genuinely know real, public Amazon financial history), not your actual RAG pipeline.

**Fix:**
```python
chatbot_type = event.get("chatbot_type", "agentic")
```
This single default change is what actually activates tool use — verify by confirming CloudWatch logs now show full agent reasoning traces for every question.

## 2.11 The SQL generation chain silently breaks under the chat API

**Symptom:** the agent correctly selects the `SQLQA` tool, but the resulting query fails:
```
psycopg2.errors.SyntaxError: syntax error at or near "Question"
```
The "SQL query" being executed is actually the **entire raw prompt template text**, unprocessed.

**Root cause — the most subtle issue in this whole upgrade:** the SQL generation chain (`sql_chain.py`) originally relied on `llm.bind(stop=["\nSQLQuery:"])`. With the old completion API, the model *continues typing* from wherever the prompt text ends — so cutting it off right after the literal string `SQLQuery:` worked, because everything after that point in the model's continuation *is* the SQL. With a chat model, the model instead generates a **fresh, complete reply**, and naturally echoes the prompt's own structure (`Question: ... / Initial context: ... / SQLQuery: <actual SQL>`). The stop sequence now cuts the response off **right before** the real SQL appears, leaving only the echoed preamble.

**Fix:** remove the stop sequence; extract the SQL from the model's full response afterward instead:
```python
from langchain_core.output_parsers import StrOutputParser

def _extract_sql(text: str) -> str:
    if "SQLQuery:" in text:
        text = text.split("SQLQuery:")[-1]
    text = text.strip().strip('"').strip("`").strip()
    if not text.endswith(";"):
        text += ";"
    return text

# in create_sql_query_generation_chain:
return (
    RunnableMap(inputs)
    | prompt_to_use
    | llm                          # no .bind(stop=...)
    | StrOutputParser()
    | _extract_sql                 # replaces the old _strip
)
```
Also swap the old `NoOpOutputParser` (built for plain-string completion output) for `StrOutputParser` (correctly unwraps a chat model's `AIMessage.content`) if not already done.

## 2.12 A Docker/CDK caching trap worth knowing about

While applying fixes 2.5–2.11, a real edit sometimes silently fails to reach the deployed Lambda: `cdk deploy` reports `(no changes)` even after a genuine source edit, because CDK's Docker asset hashing doesn't always detect changes in nested subfolders reliably.

**Diagnostic:** confirm the edited file's content is actually correct on disk (`Get-Content <file> | Select-String <keyword>`) before assuming the fix itself is wrong.

**Guaranteed fix:** force the asset hash to change by editing the `Dockerfile` itself — even a harmless trailing comment:
```powershell
Add-Content .\Dockerfile "`n# force rebuild $(Get-Date)"
```
Since CDK's asset hash is computed from the Dockerfile plus its build context together, this guarantees a fresh build regardless of what's happening with the rest of the context's hash.

---

## Summary: full list of files modified from the original repo

| File | Change |
|---|---|
| `backend/lib/assistant-backend-stack.ts` | (implicitly, via Aurora engine version) — no direct edit needed once `aws-cdk-lib` upgraded |
| `frontend` (CodeCommit) `amplify.yml` | `nvm use 18` → `nvm install 20 && nvm use 20` |
| `agent-executor-lambda-container/requirements.txt` | Pin `langchain==0.1.20`, `langchain-community==0.0.38` |
| `.../agent-executor-lambda/handler.py` | `Bedrock` → `BedrockChat`, `max_tokens_to_sample` → `max_tokens`, add `provider="anthropic"`, default `chatbot_type` → `"agentic"` |
| `.../agent-executor-lambda/agent/tools.py` | Same `BedrockChat` migration as `handler.py` |
| `.../agent-executor-lambda/agent/sql_chain.py` | Remove `.bind(stop=...)`, replace `NoOpOutputParser`/`_strip` with `StrOutputParser` + custom `_extract_sql` |
| SSM Parameter `/AgenticLLMAssistant/llm_model_id` | Retired model ID → active cross-region inference profile ID (e.g. `us.anthropic.claude-haiku-4-5-20251001-v1:0`) |
| IAM: Lambda execution role | + inline policy for `aws-marketplace:ViewSubscriptions`/`Subscribe` |
| IAM: SageMaker `datazone_usr_role_...` | + backend stack's SSM policy, + SSM list-access inline policy |
| Aurora security group | + inbound rule for the SageMaker notebook's security group, port 5432 |

## Positioning this work

Every fix here falls into one of three buckets, useful framing if presenting this as an upgrade case study rather than a list of bugs:
1. **Tooling drift** — CDK CLI/library, Node.js runtime, SageMaker SDK versions moving faster than the sample's pinned dependencies
2. **Model lifecycle** — Bedrock's aggressive deprecation of older Claude versions, and the API surface change from completion-style to chat/Messages-style invocation
3. **Platform evolution** — AWS's own consoles changing underneath the repo's assumptions (SageMaker Unified Studio replacing classic Studio, Bedrock's model access page being retired)

None of these reflect a flaw in the original architecture — the RAG + SQL + agent design holds up well. They reflect the ordinary cost of running a two-to-three-year-old reference implementation against a fast-moving AI platform, and this guide closes that gap.
