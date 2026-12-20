# torkflow

<!-- orunbase:about:start -->
> **From [Sourceplane](https://sourceplane.ai)**, the team behind [Orunbase](https://orunbase.com), the foundation for your software factory, and [orun](https://orun.dev/), platform discipline as code: standards, guardrails and pipelines written down as intent so coding agents work within them.
>
> [Orunbase baselines](https://orunbase.com/baselines/) · [orun on GitHub](https://github.com/sourceplane/orun)
<!-- orunbase:about:end -->

A thin, portable workflow orchestration runtime with a file-backed state store and pluggable binary action stores.

## Architecture (CNCF-grade, composable)

```
+------------------------------------------------------+
|                  Workflow Engine Core                |
|------------------------------------------------------|
| DAG Scheduler                                       |
| Execution State Machine                             |
| File State Store                                    |
| Expression Resolver ({{ }} + JS runtime)            |
| Provider Registry                                   |
| Binary Executor                                     |
| Retry & Error Manager                               |
+---------------------------+--------------------------+
														|
														v
								+--------------------------+
								|     Provider Binaries    |
								|--------------------------|
								| slack-provider           |
								| http-provider            |
								| js-provider              |
								| datastore-provider       |
								+--------------------------+
```

## File-based state

```
.runs/<workflow-id>/<execution-id>/
	metadata.json
	state.json
	context.json
	steps/
		Step_A.json
		Step_B.json
```

## Action runtime contract

Action store runtimes receive JSON on `stdin` and return JSON on `stdout`.

**STDIN**
```json
{
	"actionRef": "http.request",
	"stepName": "Get_user_by_email",
	"input": {"email": "user@example.com"},
	"credential": {"token": "..."},
	"metadata": {"workflowId": "...", "executionId": "..."}
}
```

**STDOUT**
```json
{
	"status": "success",
	"output": {"user": {"id": "U123"}}
}
```

## Example workflow

```yaml
apiVersion: torkflow/v1
kind: Workflow
metadata:
	name: sre-oncall-change
spec:
	maxParallelSteps: 5
	steps:
		- name: Get_current_on_call
			actionRef: slack.getUserByEmail
			parameters:
				email: "{{ Trigger.slack_email }}"
			outboundEdges:
				- nextStepName: Notify

		- name: Notify
			actionRef: slack.postMessage
			parameters:
				channel: "{{ Trigger.slack_channel }}"
				text: "New on-call is {{ Steps.Get_current_on_call.user.email }}"
```

## Run

```
go run ./cmd/torkflow run --workflow workflow.yaml --action-stores actionStore --connections connections.yaml --secrets secrets.yaml --runs .runs
```

Live DAG during execution:

```bash
go run ./cmd/torkflow run --workflow workflow.yaml --view-dag
```

## View DAG

```bash
go run ./cmd/torkflow view --workflow workflow.yaml
```

If `--execution` / `-e` is not provided, `view` automatically overlays the latest run (if found under `.runs/<workflow-id>/`).

Advanced runtime overlay (status + errors):

```bash
go run ./cmd/torkflow view --workflow workflow.yaml --execution <execution-id> --runs .runs
```

Shorthand:

```bash
go run ./cmd/torkflow view --workflow workflow.yaml -e <execution-id> --runs .runs
```

or pass the run directory directly:

```bash
go run ./cmd/torkflow view --workflow workflow.yaml --run-dir .runs/<workflow-id>/<execution-id>
```

## Connections (local file store)

Connection metadata is stored in [connections.yaml](connections.yaml) and secrets are stored in [secrets.yaml](secrets.yaml).

Workflow steps reference connections by name:

```yaml
- name: Send_To_Slack
	actionRef: http.request.auth
	connection: slack-main
```

At runtime the engine:
- resolves connection name -> type + secretRef
- validates `connection.type` against action `credentialType`
- loads secrets from local file store
- validates credential payload against module-declared connection schema
- injects `credential` into runtime stdin

### HTTP + JS conversion example

1) Build binaries:

```
make provider build
```

2) Run:

```
./bin/torkflow --workflow examples/http-workflow.yaml
```

This workflow:
- calls `http.request` to fetch test JSON
- runs `core.js` to create a lightweight transformed payload
- uses `core.stdout` to emit the final payload to terminal stdout

`core.js` accepts either:
- `script`: inline JavaScript expression
- `scriptFile`: path to a `.js` file containing the JavaScript expression

Example:

```yaml
- name: Build_Gemini_Prompt
	actionRef: core.js
	parameters:
		scriptFile: examples/scripts/gemini-prompt.js
```

### Slack message via HTTP example

Use [examples/slack-http-workflow.yaml](examples/slack-http-workflow.yaml) to:
- build advanced Slack Block Kit payloads using `ai.gemini.chat`
- parse Gemini block JSON and apply a safe fallback block template in `core.js`
- send the message via `http.request` to `chat.postMessage`

Before running, replace placeholders:
- `<SLCK_TOKEN>` (Slack bot token placeholder requested)
- `<SLACK_CHANNEL_ID>`

### AI multi-provider module example

Use [examples/ai-workflow.yaml](examples/ai-workflow.yaml) to run one workflow across:
- `ai.openai.chat`
- `ai.anthropic.chat`
- `ai.bedrock.chat`
- `ai.gemini.chat`

All actions are served by a single runtime binary in [actionStore/ai/actionModule.yaml](actionStore/ai/actionModule.yaml).

Each action keeps provider-specific input parameters while returning a unified output shape:
- `text`
- `toolCalls`
- `usage`
- `providerMetadata`

For a Gemini-only flow, use [examples/gemini-workflow.yaml](examples/gemini-workflow.yaml).

`core.stdout` supports:
- `title` (or `label`)
- `format`: `pretty` (default), `text`/`kv`, or `json`

Aliases are also available for compatibility: `core.print`, `core.stdPrint`.

## Layout

- cmd/torkflow: CLI entry
- internal/engine: scheduler + state machine
- internal/expression: Datadog-style `{{ }}` resolver with Goja
- internal/registry: provider registry loader
- internal/state: file-backed state store
- internal/executor: binary execution contract

## Next steps

- Formal JSON schema for state + context
- Provider SDK + test harness
- OCI packaging for providers

## tinx provider workflow

`torkflow` now includes a tinx provider manifest at `provider.yaml`.

Build/package/install via Make targets:

```bash
make tinx-release
make tinx-init-workspace
```

By default these targets use `../tinx/tinx`; override with `TINX=tinx` if your CLI is on `PATH`.

The repository keeps `provider.yaml` at `v0.0.0`; the release workflow stamps the pushed tag into the manifest before publishing.

Run `view` capability through `tinx`:

```bash
make tinx-view
```

Run `run` capability through `tinx`:

```bash
make tinx-run
```

Run the full package/install/execute smoke test locally:

```bash
make tinx-smoke-test
```

The smoke test is what CI runs through `sourceplane/tinx-action`.

Equivalent direct commands:

```bash
tinx release --manifest provider.yaml --main ./cmd/torkflow --dist dist --output oci
tinx init .tinx-workspace
tinx --workspace .tinx-workspace add ./oci as torkflow
tinx --workspace .tinx-workspace -- torkflow view --workflow "$PWD"/examples/workflow.yaml
tinx --workspace .tinx-workspace -- torkflow run --workflow "$PWD"/examples/workflow.yaml --action-stores "$PWD"/actionStore --connections "$PWD"/connections.yaml --secrets "$PWD"/secrets.yaml --runs "$PWD"/.runs --execution $(date -u +%Y-%m-%dT%H-%M-%S)
```