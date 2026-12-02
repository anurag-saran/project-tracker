# praxis digest — 2026-12-02

_Since 30d · generated 2026-12-02T10:16:55Z_

## TL;DR for this month

- Release praxis-proxy/policy@v0.6.0
- Release praxis-proxy/policy@v0.7.0
- Release praxis-proxy/grid@v0.3.0-rc.4
- Release praxis-proxy/grid@v0.3.0
- Release praxis-proxy/grid@v0.3.1

## praxis-proxy/ai (core)

### Releases
- [v0.13.0](https://github.com/praxis-proxy/ai/releases/tag/v0.13.0) — 2026-11-27- [v0.12.1](https://github.com/praxis-proxy/ai/releases/tag/v0.12.1) — 2026-11-20- [v0.11.0](https://github.com/praxis-proxy/ai/releases/tag/v0.11.0) — 2026-11-13- [v0.10.0](https://github.com/praxis-proxy/ai/releases/tag/v0.10.0) — 2026-11-06
### apis

Summary unavailable (null LLM). Source items:
- #1937 chore(openai): refresh pinned OpenAPI reference (+79752/-42991) by @leseb files: apis/src/openai/conversations/item_contracts.json, apis/src/openai/responses/contracts.rs, apis/src/openai/responses/responses_to_chat_completions/stream/mod.rs, apis/src/openai/translation/chat_completions.rs, docs/conformance/README.md, docs/conformance/openai-conformance-report.json, docs/conformance/specs/openai-openapi-source.json, docs/conformance/specs/openai-openapi.yaml
- #2193 feat(anthropic): stream Messages MCP connector rounds (+3930/-1683) by @leseb files: apis/src/anthropic/mcp_connector/config.rs, apis/src/anthropic/mcp_connector/mod.rs, apis/src/anthropic/mcp_connector/request.rs, apis/src/anthropic/mcp_connector/response.rs, apis/src/anthropic/mcp_connector/streaming.rs, apis/src/anthropic/mcp_connector/tests.rs, apis/src/anthropic/messages_to_chat_completions_stream/mod.rs, apis/src/anthropic/mod.rs
- #2098 feat(mcp): initialize and reuse backend sessions for broker tools/call (+4962/-65) by @leseb files: apis/src/lib.rs, apis/src/openai/sse/mod.rs, docs/architecture/agentic-protocols.md, docs/architecture/outbound-callouts.md, docs/filters/agents/mcp.md, docs/filters/agents/mcp_broker_backend.md, docs/filters/reference.md, examples/README.md
- #2107 feat(anthropic): execute Messages MCP connector in Praxis [vllm-full-suite] (+4882/-48) by @leseb files: .github/workflows/integration.yaml, .github/workflows/vllm-integration.yaml, Makefile, apis/Cargo.toml, apis/src/anthropic/mcp_connector/config.rs, apis/src/anthropic/mcp_connector/mod.rs, apis/src/anthropic/mcp_connector/request.rs, apis/src/anthropic/mcp_connector/response.rs
- #2241 feat(mcp): discover broker tools from each server's tools/list (+4011/-225) by @leseb files: apis/src/lib.rs, apis/src/mcp_client/listing.rs, apis/src/mcp_client/mod.rs, apis/src/mcp_client/session.rs, apis/src/mcp_client/session/tests.rs, docs/architecture/agentic-protocols.md, docs/filters/agents/mcp.md, examples/README.md
- #2069 chore(deps): track Praxis Core main (+2253/-1862) by @leseb files: .cargo/audit.toml, .github/actions/clone-praxis/action.yml, .github/actions/patch-praxis/action.yml, .github/workflows/bump-pins.yaml, AGENTS.md, Cargo.lock, Cargo.toml, Makefile
- #2064 refactor(mcp): extract a protocol-neutral MCP core (+2128/-1692) by @leseb files: .github/workflows/kuadrant.yaml, .github/workflows/vllm-integration.yaml, apis/src/json_body.rs, apis/src/lib.rs, apis/src/mcp_client/mod.rs, apis/src/mcp_client/sse_adapter.rs, apis/src/mcp_client/subrequest_transport.rs, apis/src/mcp_client/tests.rs
- #2087 feat(openai-files): PostgreSQL file catalog (+3345/-352) by @r-papso files: apis/src/openai/files/contracts.rs, apis/src/openai/files/mapping.rs, apis/src/openai/files/mod.rs, apis/src/openai/files/model.rs, apis/src/openai/files/registry.rs, apis/src/openai/files/service.rs, apis/src/openai/files/service/default.rs, apis/src/openai/files/store.rs
- #2208 refactor(responses): unify MCP discovery and execution in the IRR (+1716/-1937) by @leseb files: .github/prompts/automated-review.md, .github/workflows/kuadrant.yaml, apis/src/mcp_client/session_pool.rs, apis/src/mcp_client/subrequest_transport.rs, apis/src/mcp_core/classify.rs, apis/src/mcp_core/validate.rs, apis/src/openai/mod.rs, apis/src/openai/responses/README.md
- #1980 fix(apis): preserve request field order and enforce body contracts (+3078/-51) by @leseb files: Makefile, apis/src/azure/to_openai/request.rs, apis/src/openai/responses/file_resolve/resolve.rs, apis/src/openai/responses/mcp_tool_resolve/mod.rs, apis/src/openai/responses/mcp_tool_resolve/tests.rs, apis/src/openai/responses/state.rs, tests/integration/fixtures/inference/README.md, tests/integration/fixtures/inference/coverage.yaml
- #1955 feat(openai-files): pin the API contract and route/schema source of truth (+2633/-435) by @r-papso files: apis/Cargo.toml, apis/src/openai/chat_completions/routes/mod.rs, apis/src/openai/conversations/handlers.rs, apis/src/openai/conversations/mod.rs, apis/src/openai/conversations/openapi.rs, apis/src/openai/conversations/rate_limit.rs, apis/src/openai/conversations/routes.rs, apis/src/openai/conversations/tests.rs
- #2225 feat(mcp): run broker backend sessions through mcp_client (+2416/-630) by @leseb files: Cargo.lock, Cargo.toml, Makefile, apis/Cargo.toml, apis/src/json_body.rs, apis/src/lib.rs, apis/src/mcp_client/mod.rs, apis/src/mcp_client/session.rs

**First-time contributors:** liavweiss, praxis-bot-app, tsisodia10
### benchmarks

Summary unavailable (null LLM). Source items:
- #1740 perf(responses): reduce initialization memory amplification (+2614/-306) by @leseb files: Cargo.lock, apis/Cargo.toml, apis/src/openai/conversations/filter.rs, apis/src/openai/conversations/tests.rs, apis/src/openai/mod.rs, apis/src/openai/responses/agentic_loop/controller.rs, apis/src/openai/responses/compact/mod.rs, apis/src/openai/responses/doc_extract/mod.rs
- #2270 fix(vertex): reject strict structured output requests (+280/-27) by @leseb files: AGENTS.md, Cargo.lock, apis/benches/translation_overhead.rs, apis/src/lib.rs, apis/src/lossy_translation.rs, apis/src/vertex/gemini/config.rs, apis/src/vertex/gemini/lossy_feature.rs, apis/src/vertex/gemini/mod.rs

### filters

Summary unavailable (null LLM). Source items:
- #2098 feat(mcp): initialize and reuse backend sessions for broker tools/call (+4962/-65) by @leseb files: apis/src/lib.rs, apis/src/openai/sse/mod.rs, docs/architecture/agentic-protocols.md, docs/architecture/outbound-callouts.md, docs/filters/agents/mcp.md, docs/filters/agents/mcp_broker_backend.md, docs/filters/reference.md, examples/README.md
- #2107 feat(anthropic): execute Messages MCP connector in Praxis [vllm-full-suite] (+4882/-48) by @leseb files: .github/workflows/integration.yaml, .github/workflows/vllm-integration.yaml, Makefile, apis/Cargo.toml, apis/src/anthropic/mcp_connector/config.rs, apis/src/anthropic/mcp_connector/mod.rs, apis/src/anthropic/mcp_connector/request.rs, apis/src/anthropic/mcp_connector/response.rs
- #2241 feat(mcp): discover broker tools from each server's tools/list (+4011/-225) by @leseb files: apis/src/lib.rs, apis/src/mcp_client/listing.rs, apis/src/mcp_client/mod.rs, apis/src/mcp_client/session.rs, apis/src/mcp_client/session/tests.rs, docs/architecture/agentic-protocols.md, docs/filters/agents/mcp.md, examples/README.md
- #2069 chore(deps): track Praxis Core main (+2253/-1862) by @leseb files: .cargo/audit.toml, .github/actions/clone-praxis/action.yml, .github/actions/patch-praxis/action.yml, .github/workflows/bump-pins.yaml, AGENTS.md, Cargo.lock, Cargo.toml, Makefile
- #2208 refactor(responses): unify MCP discovery and execution in the IRR (+1716/-1937) by @leseb files: .github/prompts/automated-review.md, .github/workflows/kuadrant.yaml, apis/src/mcp_client/session_pool.rs, apis/src/mcp_client/subrequest_transport.rs, apis/src/mcp_core/classify.rs, apis/src/mcp_core/validate.rs, apis/src/openai/mod.rs, apis/src/openai/responses/README.md
- #2225 feat(mcp): run broker backend sessions through mcp_client (+2416/-630) by @leseb files: Cargo.lock, Cargo.toml, Makefile, apis/Cargo.toml, apis/src/json_body.rs, apis/src/lib.rs, apis/src/mcp_client/mod.rs, apis/src/mcp_client/session.rs
- #1773 feat(guardrails): add multi-format message extraction (+2282/-301) by @liavweiss files: apis/src/anthropic/messages_to_chat_completions/mod.rs, apis/src/anthropic/routes.rs, apis/src/guardrail_messages.rs, apis/src/lib.rs, apis/src/openai/responses/routes/mod.rs, apis/src/openai/translation/chat_completions.rs, docs/filters/ai_guardrails.md, examples/configs/nemo-guardrails-response.yaml
- Add a shared, operation-aware extractor that converts supported AI request and response bodies into canonical NeMo guardrail messages.
- Require `ai_operation` ide...
- #1969 feat(ai_guardrails): Support NeMo guardrail redaction for OpenAI Responses and Anthropic Messages (+2252/-215) by @liavweiss files: apis/src/guardrail_messages/mod.rs, apis/src/guardrail_messages/redaction.rs, docs/filters/ai_guardrails.md, examples/configs/nemo-guardrails-response.yaml, examples/configs/nemo-guardrails.yaml, filters/src/guardrails/filter.rs, filters/src/guardrails/providers/nemo.rs, filters/src/guardrails/tests.rs
- #1912 feat(filters): enforce model-policy verdicts in the external_metering preflight (+2349/-98) by @Artemon-line files: docs/filters/control/external_metering.md, examples/README.md, examples/configs/external-metering-model-policy.yaml, filters/src/metering/config.rs, filters/src/metering/mod.rs, filters/src/metering/tests.rs, tests/integration/tests/suite/examples/external_metering_file_key.rs, tests/integration/tests/suite/examples/external_metering_model_policy.rs
- #1812 feat(filters): add token-weighted quota formulas [blocked] (+1933/-242) by @mkoushni files: Cargo.lock, Cargo.toml, Makefile, docs/architecture/opentelemetry.md, docs/filters/external_metering.md, docs/filters/token_quota.md, docs/filters/token_rate_limit.md, examples/README.md

**First-time contributors:** guicassolato, liavweiss, praxis-bot-app, tsisodia10
### integrations

Summary unavailable (null LLM). Source items:
- #2079 refactor(fips): use cargo-fips-check for compliance checks (+202/-3643) by @leseb files: .dockerignore, .github/actions/fips-host/action.yaml, .github/workflows/fips.yaml, Cargo.lock, Cargo.toml, Containerfile.fips, Makefile, deny.toml
- #2222 fix(praxis-to-epp): send effective request headers to EPP after gateway policy (+1215/-130) by @liavweiss files: docs/developing/llmd-integration-testing.md, examples/configs/llmd-ext-proc-routing.yaml, integrations/llmd/ext-proc/src/lib.rs, integrations/llmd/ext-proc/src/mutations.rs, integrations/llmd/ext-proc/src/tests.rs, tests/integration/tests/suite/examples/llmd_ext_proc.rs, tests/utils/src/net/ext_proc_mock.rs
- #2103 chore(deps): refresh Praxis Core main pin (+11/-12) by @praxis-bot-app files: Cargo.lock, apis/src/lib.rs, filters/src/lib.rs, integrations/llmd/ext-proc/src/tests.rs
- #2212 chore(deps): refresh Praxis Core main pin (+10/-8) by @praxis-bot-app files: Cargo.lock, apis/src/lib.rs, filters/src/lib.rs, integrations/llmd/ext-proc/src/tests.rs

**First-time contributors:** liavweiss, praxis-bot-app
### server

Summary unavailable (null LLM). Source items:
- #2107 feat(anthropic): execute Messages MCP connector in Praxis [vllm-full-suite] (+4882/-48) by @leseb files: .github/workflows/integration.yaml, .github/workflows/vllm-integration.yaml, Makefile, apis/Cargo.toml, apis/src/anthropic/mcp_connector/config.rs, apis/src/anthropic/mcp_connector/mod.rs, apis/src/anthropic/mcp_connector/request.rs, apis/src/anthropic/mcp_connector/response.rs
- #2208 refactor(responses): unify MCP discovery and execution in the IRR (+1716/-1937) by @leseb files: .github/prompts/automated-review.md, .github/workflows/kuadrant.yaml, apis/src/mcp_client/session_pool.rs, apis/src/mcp_client/subrequest_transport.rs, apis/src/mcp_core/classify.rs, apis/src/mcp_core/validate.rs, apis/src/openai/mod.rs, apis/src/openai/responses/README.md
- #1812 feat(filters): add token-weighted quota formulas [blocked] (+1933/-242) by @mkoushni files: Cargo.lock, Cargo.toml, Makefile, docs/architecture/opentelemetry.md, docs/filters/external_metering.md, docs/filters/token_quota.md, docs/filters/token_rate_limit.md, examples/README.md
- #1931 chore(deps): bump praxis to 0.8.0 and select the Policy crypto backend (+485/-228) by @hexfusion files: Cargo.lock, Cargo.toml, apis/src/anthropic/messages_to_chat_completions/mod.rs, apis/src/anthropic/messages_to_chat_completions_stream/config.rs, apis/src/json_body.rs, apis/src/openai/chat_completions/streaming_selector.rs, apis/src/openai/conversations/filter.rs, apis/src/openai/responses/agentic_loop/controller.rs
- #2190 fix(store): validate within-listener retention before dedup (+626/-66) by @henschwartz files: apis/src/store/plan.rs, docs/architecture/response-store.md, server/src/store_provision.rs, xtask/src/flow_graph.rs
- #1939 fix: intelligent_router 10mb limit (+355/-24) by @shaneutt files: docs/filters/model_to_header.md, examples/configs/intelligent-route-inference.yaml, filters/src/inference/model_to_header.rs, server/src/pipelines.rs, server/src/reload.rs, server/src/subrequest.rs, tests/integration/tests/suite/examples/mod.rs, tests/integration/tests/suite/examples/model_to_header_body_limits.rs
- #2197 chore(deps): refresh Praxis Core main pin (+170/-24) by @praxis-bot-app files: Cargo.lock, examples/configs/openai/responses/full-flow-agentic.visualizer.html, examples/configs/openai/responses/full-flow-agentic.visualizer.yaml, examples/configs/openai/responses/full-flow-agentic.yaml, server/src/commands.rs, server/src/main.rs, server/tests/check_mode_warnings.rs, tests/integration/sdk/openai/test_openai_conversations.py
- #2246 fix(store): defer unselected pair schema collision checks (+109/-6) by @henschwartz files: apis/src/store/plan.rs, server/src/store_provision.rs
- #1960 Include the Conversations API in the FIPS compliance profile (+48/-18) by @rhdedgar files: .github/scripts/release_qualification.py, Makefile, docs/fips.md, docs/release.md, server/src/server.rs, tests/integration/tests/suite/examples/mod.rs, xtask/src/fips/graph.rs

**First-time contributors:** praxis-bot-app
### store

Summary unavailable (null LLM). Source items:
- #2087 feat(openai-files): PostgreSQL file catalog (+3345/-352) by @r-papso files: apis/src/openai/files/contracts.rs, apis/src/openai/files/mapping.rs, apis/src/openai/files/mod.rs, apis/src/openai/files/model.rs, apis/src/openai/files/registry.rs, apis/src/openai/files/service.rs, apis/src/openai/files/service/default.rs, apis/src/openai/files/store.rs
- #1950 fix(conversations): complete exact API contract conformance (+1475/-605) by @leseb files: apis/src/openai/conversations/error.rs, apis/src/openai/conversations/filter.rs, apis/src/openai/conversations/handlers.rs, apis/src/openai/conversations/mod.rs, apis/src/openai/conversations/rate_limit.rs, apis/src/openai/conversations/routes.rs, apis/src/openai/conversations/tests.rs, docs/conformance/README.md
- #2074 ci(pr): adopt shared PR context and queue policy (+24/-338) by @leseb files: .github/workflows/conventions.yaml, .github/workflows/pull-request-assignees.yaml, CONTRIBUTING.md, store/src/retained_payload.rs
- #2076 test(ci): smoke test Bedrock Mantle access (+70/-3) by @leseb files: .github/actions/start-ec2-runner/action.yml, .github/actions/stop-ec2-runner/action.yml, .github/workflows/bedrock-mantle-smoke.yaml, store/src/retained_payload.rs

### store-backends

Summary unavailable (null LLM). Source items:
- #2087 feat(openai-files): PostgreSQL file catalog (+3345/-352) by @r-papso files: apis/src/openai/files/contracts.rs, apis/src/openai/files/mapping.rs, apis/src/openai/files/mod.rs, apis/src/openai/files/model.rs, apis/src/openai/files/registry.rs, apis/src/openai/files/service.rs, apis/src/openai/files/service/default.rs, apis/src/openai/files/store.rs
- #1950 fix(conversations): complete exact API contract conformance (+1475/-605) by @leseb files: apis/src/openai/conversations/error.rs, apis/src/openai/conversations/filter.rs, apis/src/openai/conversations/handlers.rs, apis/src/openai/conversations/mod.rs, apis/src/openai/conversations/rate_limit.rs, apis/src/openai/conversations/routes.rs, apis/src/openai/conversations/tests.rs, docs/conformance/README.md
- #1935 fix(conversations): classify owner-wide item ID conflicts (+315/-3) by @leseb files: store-backends/src/postgres.rs, store-backends/src/sqlite.rs, store-backends/tests/item_id_conflicts.rs, tests/integration/sdk/openai/test_openai_conversations.py
- #1872 perf(store): skip unchanged conversation cache updates (+142/-27) by @r-papso files: docs/architecture/response-store.md, docs/architecture/responses-retained-payload.md, store-backends/src/postgres.rs, store-backends/src/sqlite.rs

### vllm

Summary unavailable (null LLM). Source items:
- #2135 ci(vllm): serve the GPU acceptance lanes from the baked vLLM image (+1210/-291) by @nathan-weinberg files: .github/actions/prepare-vllm-gpu-image/action.yml, .github/actions/resolve-vllm-gpu-image/action.yml, .github/scripts/vllm_qualification.py, .github/workflows/ci-status.yaml, .github/workflows/vllm-integration.yaml, docs/developing/cli-vllm-through-praxis.md, docs/developing/gpu-nightly-suite.md, tests/integration/fixtures/claude-code-cli/pin.toml
- #1977 test(openresponses): add full acceptance and live vision coverage (+824/-21) by @leseb files: .github/workflows/anthropic-vllm-vision.yaml, .github/workflows/openresponses-conformance.yaml, Makefile, docs/conformance/README.md, docs/conformance/openresponses-acceptance.md, docs/conformance/openresponses-translation.md, docs/developing/gpu-nightly-suite.md, tests/conformance/openresponses/managed.yaml
- #1971 chore(deps): stop Dependabot from bumping the /vllm image pin (+17/-17) by @nathan-weinberg files: .github/dependabot.yaml, vllm/README.md

### xtask

Summary unavailable (null LLM). Source items:
- #1937 chore(openai): refresh pinned OpenAPI reference (+79752/-42991) by @leseb files: apis/src/openai/conversations/item_contracts.json, apis/src/openai/responses/contracts.rs, apis/src/openai/responses/responses_to_chat_completions/stream/mod.rs, apis/src/openai/translation/chat_completions.rs, docs/conformance/README.md, docs/conformance/openai-conformance-report.json, docs/conformance/specs/openai-openapi-source.json, docs/conformance/specs/openai-openapi.yaml
- #2098 feat(mcp): initialize and reuse backend sessions for broker tools/call (+4962/-65) by @leseb files: apis/src/lib.rs, apis/src/openai/sse/mod.rs, docs/architecture/agentic-protocols.md, docs/architecture/outbound-callouts.md, docs/filters/agents/mcp.md, docs/filters/agents/mcp_broker_backend.md, docs/filters/reference.md, examples/README.md
- #2107 feat(anthropic): execute Messages MCP connector in Praxis [vllm-full-suite] (+4882/-48) by @leseb files: .github/workflows/integration.yaml, .github/workflows/vllm-integration.yaml, Makefile, apis/Cargo.toml, apis/src/anthropic/mcp_connector/config.rs, apis/src/anthropic/mcp_connector/mod.rs, apis/src/anthropic/mcp_connector/request.rs, apis/src/anthropic/mcp_connector/response.rs
- #2079 refactor(fips): use cargo-fips-check for compliance checks (+202/-3643) by @leseb files: .dockerignore, .github/actions/fips-host/action.yaml, .github/workflows/fips.yaml, Cargo.lock, Cargo.toml, Containerfile.fips, Makefile, deny.toml
- #2064 refactor(mcp): extract a protocol-neutral MCP core (+2128/-1692) by @leseb files: .github/workflows/kuadrant.yaml, .github/workflows/vllm-integration.yaml, apis/src/json_body.rs, apis/src/lib.rs, apis/src/mcp_client/mod.rs, apis/src/mcp_client/sse_adapter.rs, apis/src/mcp_client/subrequest_transport.rs, apis/src/mcp_client/tests.rs
- #2208 refactor(responses): unify MCP discovery and execution in the IRR (+1716/-1937) by @leseb files: .github/prompts/automated-review.md, .github/workflows/kuadrant.yaml, apis/src/mcp_client/session_pool.rs, apis/src/mcp_client/subrequest_transport.rs, apis/src/mcp_core/classify.rs, apis/src/mcp_core/validate.rs, apis/src/openai/mod.rs, apis/src/openai/responses/README.md
- #1941 feat(release): publish a per-release support report (+3049/-27) by @nathan-weinberg files: .github/scripts/support_report.py, .github/scripts/vllm_qualification.py, .github/workflows/release.yaml, Makefile, docs/conformance/openresponses-coverage.json, docs/conformance/translation-matrix.json, docs/release.md, tests/qualification/test_support_report.py
- #1955 feat(openai-files): pin the API contract and route/schema source of truth (+2633/-435) by @r-papso files: apis/Cargo.toml, apis/src/openai/chat_completions/routes/mod.rs, apis/src/openai/conversations/handlers.rs, apis/src/openai/conversations/mod.rs, apis/src/openai/conversations/openapi.rs, apis/src/openai/conversations/rate_limit.rs, apis/src/openai/conversations/routes.rs, apis/src/openai/conversations/tests.rs
- #1812 feat(filters): add token-weighted quota formulas [blocked] (+1933/-242) by @mkoushni files: Cargo.lock, Cargo.toml, Makefile, docs/architecture/opentelemetry.md, docs/filters/external_metering.md, docs/filters/token_quota.md, docs/filters/token_rate_limit.md, examples/README.md
- #1950 fix(conversations): complete exact API contract conformance (+1475/-605) by @leseb files: apis/src/openai/conversations/error.rs, apis/src/openai/conversations/filter.rs, apis/src/openai/conversations/handlers.rs, apis/src/openai/conversations/mod.rs, apis/src/openai/conversations/rate_limit.rs, apis/src/openai/conversations/routes.rs, apis/src/openai/conversations/tests.rs, docs/conformance/README.md
- #2059 fix(conformance): require issue URLs for translation matrix blockers (+1608/-72) by @nathan-weinberg files: .github/scripts/support_report.py, docs/conformance/translation-matrix.json, docs/conformance/translation-matrix.md, docs/conformance/translation-matrix.yaml, tests/qualification/test_support_report.py, tests/qualification/translation-matrix-v0.11.0.fixture.json, xtask/src/translation_matrix.rs
- #2135 ci(vllm): serve the GPU acceptance lanes from the baked vLLM image (+1210/-291) by @nathan-weinberg files: .github/actions/prepare-vllm-gpu-image/action.yml, .github/actions/resolve-vllm-gpu-image/action.yml, .github/scripts/vllm_qualification.py, .github/workflows/ci-status.yaml, .github/workflows/vllm-integration.yaml, docs/developing/cli-vllm-through-praxis.md, docs/developing/gpu-nightly-suite.md, tests/integration/fixtures/claude-code-cli/pin.toml

**First-time contributors:** praxis-bot-app

### Highlights
- New release **v0.13.0**
- New release **v0.12.1**
- New release **v0.11.0**
- New release **v0.10.0**

## praxis-proxy/praxis (core)

### Releases
- [v0.8.0](https://github.com/praxis-proxy/praxis/releases/tag/v0.8.0) — 2026-11-07: v0.8.0
### crates

Summary unavailable (null LLM). Source items:
- #1618 docs: trim padded documentation and add a writing rule (+5361/-8663) by @leseb files: ADOPTERS.md, AGENTS.md, CONTRIBUTING.md, GOVERNANCE.md, MAINTAINERS.md, README.md, SECURITY.md, SUPPORT.md
- #1516 feat(policy): upgrade to PPE 0.6.0 (+10861/-896) by @araujof files: .cargo/audit.toml, .github/workflows/fips-policy.yaml, CHANGELOG.md, Cargo.lock, Cargo.toml, Containerfile.fips, Makefile, crates/filter/Cargo.toml
- #1510 feat(bandwidth): add shared byte-budget runtime (1/2) (+9475/-245) by @rkaplan-hub files: CHANGELOG.md, Cargo.lock, Makefile, crates/core/src/egress/hyper/body.rs, crates/core/src/egress/hyper/session.rs, crates/core/src/egress/session.rs, crates/core/src/subrequest.rs, crates/core/src/subrequest/client.rs
- #1487 feat(overload): add graduated protective actions (+5448/-481) by @abdallahsamabd files: CHANGELOG.md, Cargo.lock, Cargo.toml, Makefile, crates/core/src/config/runtime.rs, crates/core/src/egress/hyper/connection.rs, crates/core/src/egress/hyper/session.rs, crates/core/src/logging/log_level.rs
- #1479 feat(protocol): add HTTP CONNECT forward-proxy runtime [enhancement, area/core] (+4686/-37) by @esnible files: CHANGELOG.md, Makefile, crates/core/Cargo.toml, crates/core/src/config.rs, crates/core/src/connectivity/peer.rs, crates/filter/src/builtins/http/traffic_management/circuit_breaker/mod.rs, crates/filter/src/builtins/http/traffic_management/circuit_breaker/tests.rs, crates/filter/src/builtins/http/transformation/grpc_status/mod.rs
- #1499 feat(shutdown): add readiness-first delayed handoff (+3058/-216) by @cooktheryan files: CHANGELOG.md, Cargo.lock, crates/core/Cargo.toml, crates/core/src/config.rs, crates/core/src/config/admin.rs, crates/core/src/config/validate/rules.rs, crates/core/src/server.rs, crates/core/src/server/contract.rs
- #1563 refactor(policy): admit at the request head before the body is read (+2983/-232) by @araujof files: CHANGELOG.md, crates/filter/src/builtins/http/observability/access_log/mod.rs, crates/filter/src/builtins/http/observability/cloud_events.rs, crates/filter/src/builtins/http/observability/request_id.rs, crates/filter/src/builtins/http/observability/trace_context.rs, crates/filter/src/builtins/http/payload_processing/compression.rs, crates/filter/src/builtins/http/payload_processing/grpc_web/mod.rs, crates/filter/src/builtins/http/payload_processing/json_body/mod.rs
- #1435 fix(filter): enforce cluster max_connections (+2252/-137) by @DaliborD45 files: CHANGELOG.md, crates/core/src/config/cluster.rs, crates/core/src/retry.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/entry.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/mod.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/tests.rs, crates/filter/src/builtins/tcp/traffic_management/tcp_load_balancer.rs, crates/filter/src/context.rs
- #1525 fix(protocol): validate final WebSocket upgrade responses (+1953/-255) by @leseb files: CHANGELOG.md, Cargo.lock, crates/filter/src/builtins/http/observability/access_log/mod.rs, crates/filter/src/builtins/http/observability/access_log/tests.rs, crates/filter/src/context.rs, crates/filter/src/filter.rs, crates/filter/src/filtered_subrequest/context.rs, crates/filter/src/filtered_subrequest/streaming.rs
- #1456 feat(policy): expose metadata-only response context (+2001/-88) by @mkoushni files: CHANGELOG.md, crates/filter/src/builtins/http/mod.rs, crates/filter/src/builtins/http/payload_processing/grpc_web/mod.rs, crates/filter/src/builtins/http/security/mod.rs, crates/filter/src/builtins/http/security/policy/context.rs, crates/filter/src/builtins/http/security/policy/filter.rs, crates/filter/src/builtins/http/security/policy/mod.rs, crates/filter/src/builtins/http/security/policy/request_state.rs
- #1441 fix(protocol): handle oversized buffered uploads (+1814/-129) by @Vaishnav88sk files: CHANGELOG.md, crates/protocol/src/http/body_limit.rs, crates/protocol/src/http/hyper/request.rs, crates/protocol/src/http/hyper/tests.rs, crates/protocol/src/http/mod.rs, crates/protocol/src/http/pingora/context.rs, crates/protocol/src/http/pingora/convert.rs, crates/protocol/src/http/pingora/handler/fail_to_proxy.rs
- #1509 feat(metrics): add opt-in status_code label [area/observability] (+1566/-346) by @DaliborD45 files: CHANGELOG.md, crates/core/src/config/metrics.rs, crates/protocol/src/http/pingora/handler/metrics_util.rs, crates/protocol/src/http/pingora/metrics.rs, crates/server/src/reload_diagnostics.rs, docs/operating/configuration.md, docs/operating/observability.md, examples/README.md

**First-time contributors:** DaliborD45, HQ141, Vaishnav88sk, alexsnaps, averevki, cdoern, cooktheryan, esnible, rkaplan-hub, terylt
### crates-core

Summary unavailable (null LLM). Source items:
- #1510 feat(bandwidth): add shared byte-budget runtime (1/2) (+9475/-245) by @rkaplan-hub files: CHANGELOG.md, Cargo.lock, Makefile, crates/core/src/egress/hyper/body.rs, crates/core/src/egress/hyper/session.rs, crates/core/src/egress/session.rs, crates/core/src/subrequest.rs, crates/core/src/subrequest/client.rs
- #1487 feat(overload): add graduated protective actions (+5448/-481) by @abdallahsamabd files: CHANGELOG.md, Cargo.lock, Cargo.toml, Makefile, crates/core/src/config/runtime.rs, crates/core/src/egress/hyper/connection.rs, crates/core/src/egress/hyper/session.rs, crates/core/src/logging/log_level.rs
- #1479 feat(protocol): add HTTP CONNECT forward-proxy runtime [enhancement, area/core] (+4686/-37) by @esnible files: CHANGELOG.md, Makefile, crates/core/Cargo.toml, crates/core/src/config.rs, crates/core/src/connectivity/peer.rs, crates/filter/src/builtins/http/traffic_management/circuit_breaker/mod.rs, crates/filter/src/builtins/http/traffic_management/circuit_breaker/tests.rs, crates/filter/src/builtins/http/transformation/grpc_status/mod.rs
- #1499 feat(shutdown): add readiness-first delayed handoff (+3058/-216) by @cooktheryan files: CHANGELOG.md, Cargo.lock, crates/core/Cargo.toml, crates/core/src/config.rs, crates/core/src/config/admin.rs, crates/core/src/config/validate/rules.rs, crates/core/src/server.rs, crates/core/src/server/contract.rs
- #1435 fix(filter): enforce cluster max_connections (+2252/-137) by @DaliborD45 files: CHANGELOG.md, crates/core/src/config/cluster.rs, crates/core/src/retry.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/entry.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/mod.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/tests.rs, crates/filter/src/builtins/tcp/traffic_management/tcp_load_balancer.rs, crates/filter/src/context.rs
- #1509 feat(metrics): add opt-in status_code label [area/observability] (+1566/-346) by @DaliborD45 files: CHANGELOG.md, crates/core/src/config/metrics.rs, crates/protocol/src/http/pingora/handler/metrics_util.rs, crates/protocol/src/http/pingora/metrics.rs, crates/server/src/reload_diagnostics.rs, docs/operating/configuration.md, docs/operating/observability.md, examples/README.md
- #1587 feat(filter): stage a named cluster as a callout destination (+1746/-25) by @leseb files: CHANGELOG.md, crates/core/src/config/validate/inline_clusters.rs, crates/core/src/retry.rs, crates/filter/src/binding.rs, crates/filter/src/builtins/http/mod.rs, crates/filter/src/builtins/http/security/credential_injection/filter.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/entry.rs, crates/filter/src/builtins/http/traffic_management/load_balancer/mod.rs
- #1455 feat(overload): publish smoothed pressure gauges (+1550/-5) by @abdallahsamabd files: CHANGELOG.md, crates/core/src/config/runtime.rs, crates/core/src/lib.rs, crates/core/src/overload.rs, crates/protocol/src/connections.rs, crates/protocol/src/http/pingora/metrics.rs, crates/server/src/reload_diagnostics.rs, crates/server/src/server.rs
- #1480 feat(protocol): forward absolute-form requests to their origin (+1508/-45) by @esnible files: CHANGELOG.md, crates/core/src/config/forward_proxy.rs, crates/protocol/src/http/pingora/context.rs, crates/protocol/src/http/pingora/handler/connect.rs, crates/protocol/src/http/pingora/handler/metrics_util.rs, crates/protocol/src/http/pingora/handler/request_filter/hedge.rs, crates/protocol/src/http/pingora/handler/request_filter/mod.rs, crates/protocol/src/http/pingora/handler/request_filter/pipeline.rs
- #1477 feat(config): add forward_proxy block for HTTP listeners (+1466/-4) by @esnible files: CHANGELOG.md, Makefile, crates/core/Cargo.toml, crates/core/src/config.rs, crates/core/src/config/forward_proxy.rs, crates/core/src/config/listener.rs, crates/core/src/config/validate.rs, crates/core/src/config/validate/forward_proxy.rs
- **Behind the experimental `forward-prox...
- #1546 feat(config): added checker for deprecated attributes in filter configs (+1285/-20) by @DaliborD45 files: CHANGELOG.md, Cargo.lock, crates/core/src/config.rs, crates/core/src/config/deprecation.rs, crates/core/src/config/deprecation/outbound.rs, crates/core/src/config/validate.rs, crates/core/src/config/validate/inline_clusters.rs, crates/filter/src/binding.rs

**First-time contributors:** DaliborD45, HQ141, cdoern, cooktheryan, esnible, rkaplan-hub
### xtask

Summary unavailable (null LLM). Source items:
- #1516 feat(policy): upgrade to PPE 0.6.0 (+10861/-896) by @araujof files: .cargo/audit.toml, .github/workflows/fips-policy.yaml, CHANGELOG.md, Cargo.lock, Cargo.toml, Containerfile.fips, Makefile, crates/filter/Cargo.toml
- #1510 feat(bandwidth): add shared byte-budget runtime (1/2) (+9475/-245) by @rkaplan-hub files: CHANGELOG.md, Cargo.lock, Makefile, crates/core/src/egress/hyper/body.rs, crates/core/src/egress/hyper/session.rs, crates/core/src/egress/session.rs, crates/core/src/subrequest.rs, crates/core/src/subrequest/client.rs
- #1487 feat(overload): add graduated protective actions (+5448/-481) by @abdallahsamabd files: CHANGELOG.md, Cargo.lock, Cargo.toml, Makefile, crates/core/src/config/runtime.rs, crates/core/src/egress/hyper/connection.rs, crates/core/src/egress/hyper/session.rs, crates/core/src/logging/log_level.rs
- #1571 refactor(fips): consume cargo-fips-check for the compliance checks (+262/-4131) by @leseb files: .coderabbit.yaml, .dockerignore, .github/actions/fips-host/action.yaml, .github/workflows/fips.yaml, CHANGELOG.md, Cargo.lock, Cargo.toml, Containerfile.fips
- #1494 test(k8s): add rollout acceptance harness (+3398/-2) by @cooktheryan files: .github/workflows/rollout.yaml, CHANGELOG.md, Cargo.lock, Cargo.toml, Makefile, docs/developing/getting-started.md, tests/integration/tests/suite/body_filter_failures.rs, tests/rollout/Cargo.toml
- #1499 feat(shutdown): add readiness-first delayed handoff (+3058/-216) by @cooktheryan files: CHANGELOG.md, Cargo.lock, crates/core/Cargo.toml, crates/core/src/config.rs, crates/core/src/config/admin.rs, crates/core/src/config/validate/rules.rs, crates/core/src/server.rs, crates/core/src/server/contract.rs
- #1456 feat(policy): expose metadata-only response context (+2001/-88) by @mkoushni files: CHANGELOG.md, crates/filter/src/builtins/http/mod.rs, crates/filter/src/builtins/http/payload_processing/grpc_web/mod.rs, crates/filter/src/builtins/http/security/mod.rs, crates/filter/src/builtins/http/security/policy/context.rs, crates/filter/src/builtins/http/security/policy/filter.rs, crates/filter/src/builtins/http/security/policy/mod.rs, crates/filter/src/builtins/http/security/policy/request_state.rs
- #1427 Catch dead doc links and run lint-extra in CI#1391 (+1768/-46) by @aviavissar files: .github/workflows/tests.yaml, .markdownlint.yaml, Makefile, examples/configs/branching/README.md, examples/configs/observability/README.md, examples/configs/payload-processing/README.md, examples/configs/pipeline/README.md, examples/configs/protocols/README.md
- #1477 feat(config): add forward_proxy block for HTTP listeners (+1466/-4) by @esnible files: CHANGELOG.md, Makefile, crates/core/Cargo.toml, crates/core/src/config.rs, crates/core/src/config/forward_proxy.rs, crates/core/src/config/listener.rs, crates/core/src/config/validate.rs, crates/core/src/config/validate/forward_proxy.rs
- **Behind the experimental `forward-prox...
- #1460 feat(config): inline clusters inherit top-level endpoints (+1132/-132) by @dgn files: CHANGELOG.md, crates/core/src/config.rs, crates/core/src/config/cluster.rs, crates/core/src/config/validate.rs, crates/core/src/config/validate/inline_clusters.rs, crates/core/src/config/validate/rules.rs, crates/core/src/subrequest/tests.rs, crates/filter/src/binding.rs
- #1523 feat(filter): track required processing for upgrades (+938/-61) by @leseb files: CHANGELOG.md, crates/core/src/config.rs, crates/core/src/config/listener.rs, crates/core/src/config/validate/listener/rules.rs, crates/filter/Cargo.toml, crates/filter/src/lib.rs, crates/filter/src/pipeline/body.rs, crates/filter/src/pipeline/build.rs

**First-time contributors:** cdoern, cooktheryan, esnible, rkaplan-hub

### Highlights
- New release **v0.8.0** — v0.8.0

## praxis-proxy/.project (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #2 Add aslakknutsen to ai-maintainers (+1/-0) by @aslakknutsen files: maintainers.yaml


## praxis-proxy/conventions (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #44 fix(review-tracker): count an ordinary comment as a response (+278/-83) by @tsanders-rh files: .github/actions/review-tracker/review_tracker/run.py, .github/actions/review-tracker/review_tracker/tests/test_run.py, .github/actions/review-tracker/review_tracker/tests/test_tracking.py, .github/actions/review-tracker/review_tracker/tracking.py, docs/development.md, docs/pr-review-tracker.md
- #47 ci(pr): share PR context and review queue policy (+281/-47) by @leseb files: .github/pull_request_template.md, .github/workflows/pr-assignees.yaml, .github/workflows/pr-conventions.yaml, .github/workflows/tests.yaml, CONTRIBUTING.md, README.md, docs/conventions.md, docs/development.md
- #42 fix(review-tracker): weigh the latest review, not the first (+64/-5) by @tsanders-rh files: .github/actions/review-tracker/review_tracker/tests/test_tracking.py, .github/actions/review-tracker/review_tracker/tracking.py, docs/pr-review-tracker.md
- #49 feat(ci): make draft PR counting configurable (+41/-23) by @leseb files: .github/workflows/pr-assignees.yaml, .github/workflows/pr-conventions.yaml, README.md, docs/development.md
- #58 fix(ci): accept Actions job links in PR descriptions (+15/-6) by @leseb files: .github/workflows/pr-conventions.yaml, CONTRIBUTING.md, docs/conventions.md
- #43 docs(review-tracker): keep dispatch opt-ins honored under a schedule (+13/-2) by @tsanders-rh files: docs/pr-review-tracker.md
- praxis-proxy/praxis#1493
- praxis-proxy/ai#18...
- #64 ci: skip bot-App jobs for callers outside the praxis-proxy org (+12/-1) by @guicassolato files: .github/workflows/pr-review-tracker.yaml, .github/workflows/supply-chain.yaml
- #57 fix(ci): exempt Praxis Bot from PR description checks (+7/-4) by @leseb files: .github/workflows/pr-conventions.yaml, CONTRIBUTING.md, docs/conventions.md
- #55 fix(ci): exempt Dependabot from PR description checks (+6/-4) by @leseb files: .github/workflows/pr-conventions.yaml, CONTRIBUTING.md, docs/conventions.md
- #66 chore(release): prepare conventions v0.8.0 (+5/-4) by @leseb files: Cargo.lock, Cargo.toml, README.md, SECURITY.md


## praxis-proxy/demos (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #27 feat(policy-engine-audit): add the OCSF audit sink + ledger demo (+9755/-0) by @Levaj2000 files: README.md, demos/policy-engine-audit/.gitignore, demos/policy-engine-audit/README.md, demos/policy-engine-audit/SAMPLE-RUN.md, demos/policy-engine-audit/agent/CHAT.md, demos/policy-engine-audit/agent/agent.py, demos/policy-engine-audit/agent/chat.py, demos/policy-engine-audit/agent/demo/README.md
- #41 feat(policy-metadata): add the external metadata demo (+6360/-0) by @araujof files: README.md, demos/policy-metadata/.gitignore, demos/policy-metadata/README.md, demos/policy-metadata/config/keys.yaml, demos/policy-metadata/config/policy.yaml, demos/policy-metadata/config/praxis.yaml, demos/policy-metadata/gateway/Cargo.lock, demos/policy-metadata/gateway/Cargo.toml
- #39 feat(ratelimit-agents-requests): Add rate-limit-an-agent's-requests demo (+1703/-0) by @eguzki files: README.md, demos/ratelimit-agents-requests/README.md, demos/ratelimit-agents-requests/build-praxis.sh, demos/ratelimit-agents-requests/docker-compose.yml, demos/ratelimit-agents-requests/jwt-issuer.py, demos/ratelimit-agents-requests/jwt/.gitignore, demos/ratelimit-agents-requests/jwt/generate.sh, demos/ratelimit-agents-requests/mock-model.py
- #42 feat(grid-llmd-litellm-mtls): add the litellm demo with mTLS from the front door (+1068/-1) by @hexfusion files: README.md, demos/grid-llmd-litellm-mtls/.gitignore, demos/grid-llmd-litellm-mtls/README.md, demos/grid-llmd-litellm-mtls/diagrams/trust.svg, demos/grid-llmd-litellm-mtls/frontdoor-ca.yaml, demos/grid-llmd-litellm-mtls/litellm/litellm.yaml, demos/grid-llmd-litellm-mtls/litellm/start-litellm.sh, demos/grid-llmd-litellm-mtls/up.sh
- #36 feat(grid-llmd-litellm): run the two sites under Local membership on Grid v0.3.0-rc.3 (+220/-114) by @hexfusion files: demos/grid-llmd-litellm/README.md, demos/grid-llmd-litellm/up.sh, demos/grid-llmd-litellm/values/hub-grid-enrollment.yaml, demos/grid-llmd-litellm/values/site-a-consumer-gateway.yaml, demos/grid-llmd-litellm/values/site-a-grid-operator.yaml, demos/grid-llmd-litellm/values/site-a-grid-site.yaml, demos/grid-llmd-litellm/values/site-a-provider-gateway.yaml, demos/grid-llmd-litellm/values/site-b-consumer-gateway.yaml
- #37 feat(grid-llmd-litellm): issue both identities on the hub with cert-manager, no enrollment service (+140/-153) by @hexfusion files: demos/grid-llmd-litellm/README.md, demos/grid-llmd-litellm/up.sh, demos/grid-llmd-litellm/values/hub-grid-enrollment.yaml, demos/grid-llmd-litellm/values/site-a-grid-operator.yaml, demos/grid-llmd-litellm/values/site-b-grid-operator.yaml
- #38 fix(grid-llmd-litellm): drop the overlay routing policy from the site values (+0/-8) by @hexfusion files: demos/grid-llmd-litellm/values/site-a-grid-site.yaml, demos/grid-llmd-litellm/values/site-b-grid-site.yaml


## praxis-proxy/enhancements (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #35 Tokenomics: API + Capabilities (+1030/-1010) by @shaneutt files: proposals/00121_token-rate-limiting.md, proposals/00121_tokenomics.md
- #29 docs(proposals): add bandwidth limiting proposal (+290/-0) by @rkaplan-hub files: proposals/00124_bandwidth-limiting.md
- #36 docs: add background jobs proposal (+155/-0) by @cdoern files: proposals/00807_background-jobs.md
- #39 fix(proposals): 00121 feedback from closed PRs captured in doc (+140/-0) by @alexsnaps files: proposals/00121_tokenomics.md
- #40 docs(proposal): add routing plan (+113/-0) by @yehuditkerido files: proposals/01271_candidate-constraint-routing.md
- #34 docs(proposals): add constraint routing proposal (#1271) (+56/-0) by @yehuditkerido files: proposals/01271_candidate-constraint-routing.md
- #41 build(deps): Bump actions/create-github-app-token from 3.3.0 to 3.4.0 in the actions group [dependencies, github_actions] (+3/-3) by @dependabot files: .github/workflows/proposal-validation.yaml, .github/workflows/stale-proposals.yaml, .github/workflows/status-tracking.yaml
- #26 build(deps): Bump actions/create-github-app-token from 3.2.0 to 3.3.0 in the actions group across 1 directory [dependencies, github_actions] (+3/-3) by @dependabot files: .github/workflows/proposal-validation.yaml, .github/workflows/stale-proposals.yaml, .github/workflows/status-tracking.yaml


## praxis-proxy/experimental (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #66 feat(switchyard): add failure-target fallback (+818/-97) by @yehuditkerido files: Cargo.lock, crates/praxis-experimental-filters/src/lib.rs, crates/praxis-experimental-filters/src/switchyard_failure_target.rs, crates/praxis-experimental-filters/src/switchyard_route.rs, crates/praxis-experimental-filters/src/switchyard_route/config.rs, demos/switchyard-route/README.md, demos/switchyard-route/praxis.yaml.template, demos/switchyard-route/run-demo.sh
- #71 feat(switchyard): add PriceTag budget demo (+543/-0) by @yehuditkerido files: demos/README.md, demos/switchyard-pricetag/.gitignore, demos/switchyard-pricetag/README.md, demos/switchyard-pricetag/bootstrap.sql, demos/switchyard-pricetag/build-metering, demos/switchyard-pricetag/configs/no-fallback.yaml, demos/switchyard-pricetag/configs/with-free-fallback.yaml, demos/switchyard-pricetag/docker-compose.yml
- Add a local Docker Compose demo for Switchyard routing with real PriceTag
- ...
- #68 fix(switchyard): harden failure-target routing (+259/-53) by @yehuditkerido files: Cargo.lock, crates/praxis-experimental-filters/src/switchyard_route.rs, demos/switchyard-route/README.md, demos/switchyard-route/praxis.yaml.template, demos/switchyard-route/run-demo.sh, demos/switchyard-route/upstreams.py, docs/switchyard-route.md
- Reserve time for one failure-target attempt and bound judge calls below the
- Publish `switchyard_route.status=judge_failed` so only judge-or...
- #73 docs(demos): add Grid × Dynamo signals demo (+203/-3) by @nerdalert files: demos/README.md, demos/grid-dynamo-signals/README.md, demos/grid-dynamo-signals/evidence-manifest.json, demos/grid-dynamo-signals/reproduction.yaml
- #80 build(deps): bump 5 Cargo dependencies (+140/-51) by @nerdalert files: .github/workflows/tests.yaml, Cargo.lock
- #74 ci: repair audit and Markdown checks (+14/-13) by @nerdalert files: Cargo.lock, GOVERNANCE.md, MAINTAINERS.md
- #78 fix(deps): update url to 2.5.9 for RUSTSEC-2026-0592 (+9/-4) by @nerdalert files: Cargo.lock, deny.toml
- #67 build(deps): bump docker/login-action from 4.6.0 to 4.8.0 [dependencies, github_actions] (+2/-2) by @dependabot files: .github/workflows/publish.yaml


## praxis-proxy/gateway-controller (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #82 Implement complete Proxy resource reconciliation (+7088/-35) by @philbrookes files: .github/workflows/e2e.yaml, Makefile, README.md, api/proxy/v1alpha1/proxy_types.go, api/proxy/v1alpha1/zz_generated.deepcopy.go, config/crd/bases/praxis.io_proxies.yaml, config/rbac/role.yaml, config/samples/proxy/proxy.yaml
- Render ProxySpec to Praxis-native YAML config with listeners,...
- #1 Add Kubernetes controller boilerplate with Praxis CRDs (+3701/-0) by @philbrookes files: .gitignore, Dockerfile, Makefile, api/aigateway/v1alpha1/groupversion_info.go, api/aigateway/v1alpha1/types.go, api/aigateway/v1alpha1/zz_generated.deepcopy.go, api/proxy/v1alpha1/common_types.go, api/proxy/v1alpha1/filterchain_types.go
- proxy (praxis.io/v1alpha1): PraxisProxy and PraxisPolicy CRDs with full spec/status types from praxis-controlle...
- #96 feat(aigateway): add AIGateway CRD and validation (+1706/-148) by @mikenairn files: api/aigateway/v1alpha1/aigateway_types.go, api/aigateway/v1alpha1/common_types.go, api/aigateway/v1alpha1/conditions.go, api/aigateway/v1alpha1/tenant_types.go, api/aigateway/v1alpha1/types.go, api/aigateway/v1alpha1/zz_generated.deepcopy.go, config/crd/bases/aigateway.praxis.io_aigateways.yaml, config/crd/bases/aigateway.praxis.io_tenants.yaml
- Implement AIGatewaySpec with endpoint, inference, MCP, and governance configuration
- Add CEL validation rules for conditional constraints (inference/MCP selectio...
- #7 Add test setup, deployment config and CI workflows (+1628/-56) by @mikenairn files: .github/dependabot.yaml, .github/workflows/e2e.yaml, .github/workflows/tests.yaml, .golangci.yml, Makefile, README.md, api/aigateway/v1alpha1/groupversion_info.go, api/aigateway/v1alpha1/groupversion_info_test.go
- #104 feat(controller): track policy ProgrammedBy from proxy reconciliation (+1501/-54) by @philbrookes files: internal/controller/helpers.go, internal/controller/policy_controller.go, internal/controller/proxy_config.go, internal/controller/proxy_controller.go, internal/controller/proxy_controller_test.go, internal/controller/proxy_hot_reload_test.go, internal/controller/proxy_programmedby_test.go, internal/controller/proxy_ready_test.go
- #95 revert: restore aigateway scaffolding before reimplementation (+1508/-1) by @mikenairn files: api/aigateway/v1alpha1/common_types.go, api/aigateway/v1alpha1/conditions.go, api/aigateway/v1alpha1/groupversion_info.go, api/aigateway/v1alpha1/groupversion_info_test.go, api/aigateway/v1alpha1/tenant_types.go, api/aigateway/v1alpha1/types.go, api/aigateway/v1alpha1/zz_generated.deepcopy.go, cmd/main.go
- #91 chore: remove aigateway APIs from main (+1/-1508) by @mikenairn files: api/aigateway/v1alpha1/common_types.go, api/aigateway/v1alpha1/conditions.go, api/aigateway/v1alpha1/groupversion_info.go, api/aigateway/v1alpha1/groupversion_info_test.go, api/aigateway/v1alpha1/tenant_types.go, api/aigateway/v1alpha1/types.go, api/aigateway/v1alpha1/zz_generated.deepcopy.go, cmd/main.go
- api/aigateway/ — Tenant, AIGateway and related types


## praxis-proxy/grid (watch)

### Releases
- [v0.3.2](https://github.com/praxis-proxy/grid/releases/tag/v0.3.2) — 2026-11-19: Grid v0.3.2- [v0.3.1](https://github.com/praxis-proxy/grid/releases/tag/v0.3.1) — 2026-11-13: Grid v0.3.1- [v0.3.0](https://github.com/praxis-proxy/grid/releases/tag/v0.3.0) — 2026-11-10: Grid v0.3.0- [v0.3.0-rc.4](https://github.com/praxis-proxy/grid/releases/tag/v0.3.0-rc.4) — 2026-11-04: Grid v0.3.0-rc.4
### Changes

Summary unavailable (null LLM). Source items:
- #552 fix(route): read site saturation from the EPP instead of learned ceilings (+1779/-6350) by @hexfusion files: crates/gateway/crates/ai-grid-filters/src/conformance.rs, crates/gateway/crates/ai-grid-filters/src/conformance/revisions.rs, crates/gateway/crates/ai-grid-filters/src/lib.rs, crates/gateway/crates/ai-grid-filters/src/signals.rs, crates/gateway/crates/ai-grid-filters/src/signals/llm_d.rs, crates/gateway/crates/ai-grid-filters/src/snapshot.rs, crates/gateway/tests/metrics_help.rs, crates/operator/src/signals.rs
- #577 feat(routing): enforce regional affinity and region-lock policies (+5681/-519) by @noalimoy files: charts/grid-operator/templates/crds/gridnetwork.yaml, charts/praxis-gateway/README.md, charts/praxis-gateway/templates/_gateway-config.tpl, charts/praxis-gateway/tests/config_checksum_test.yaml, charts/praxis-gateway/tests/grid_roles_test.yaml, charts/praxis-gateway/tests/provider_file_test.yaml, charts/praxis-gateway/values.schema.json, charts/praxis-gateway/values.yaml
- #613 test(e2e): qualify grid_site_route balancing without pressure signals (+3375/-144) by @nerdalert files: Cargo.lock, charts/grid-operator/templates/crds/inferenceprovider.yaml, crates/gateway/crates/ai-grid-filters/src/route.rs, crates/mock-providers/Cargo.toml, crates/mock-providers/src/anthropic.rs, crates/mock-providers/src/bedrock.rs, crates/mock-providers/src/common.rs, crates/mock-providers/src/lib.rs
- #509 test(operator): qualify derived backend routing and recovery on Kind (+3242/-21) by @nerdalert files: .github/workflows/triggered-integration-test.yaml, crates/xtask/src/env.rs, crates/xtask/src/env/operator_routing_qualification.rs, docs/README.md, docs/release.md, tests/e2e/topologies/grid-operator-routing/README.md, tests/e2e/topologies/grid-operator-routing/forge.yaml, tests/e2e/topologies/grid-operator-routing/resources/mock-providers.yaml
-> Grid operator
-> generated dial.json
-> mounted Grid Gatewa...
- #634 docs: reorganize docs for task-first site navigation (+1342/-1210) by @leseb files: .markdownlint.yaml, AGENTS.md, CONTRIBUTING.md, README.md, charts/grid-operator/README.md, charts/praxis-gateway/README.md, crates/operator/src/controller/grid_network.rs, deploy/README.md
- #366 feat(api): publish AgentToAgentProvider contract and install artifacts (+2055/-96) by @liavweiss files: .github/workflows/tests.yaml, Makefile, charts/grid-operator/README.md, charts/grid-operator/templates/clusterrole-crd.yaml, charts/grid-operator/templates/crds/agenttoagentprovider.yaml, charts/grid-operator/tests/clusterrole-crd_test.yaml, charts/grid-operator/tests/crds_test.yaml, charts/grid-operator/values.schema.json
- #530 feat(route): fence grid_site_route to a request's sovereignty zones (+2007/-34) by @hexfusion files: charts/grid-operator/templates/crds/gridnetwork.yaml, charts/grid-operator/templates/crds/gridsite.yaml, charts/praxis-gateway/README.md, charts/praxis-gateway/templates/_gateway-config.tpl, charts/praxis-gateway/tests/grid_route_clusters_test.yaml, charts/praxis-gateway/values.schema.json, charts/praxis-gateway/values.yaml, crates/gateway/crates/ai-grid-filters/benches/choose.rs
- #539 test(e2e): qualify signed provider scope and recovery on Kind (+1684/-70) by @pazqo files: .github/workflows/helm.yaml, crates/operator/src/controller/grid_network.rs, crates/operator/src/resources/routing_overlay.rs, crates/operator/src/swim_runtime.rs, crates/swim/examples/provider_scope_probe.rs, crates/swim/src/model_inventory.rs, crates/swim/src/node.rs, crates/swim/src/state_broadcast.rs
- #558 fix(gateway): secure gateway metrics scraping with Kubernetes authorization (+1574/-98) by @evacchi files: .github/workflows/helm.yaml, Makefile, charts/praxis-gateway/README.md, charts/praxis-gateway/templates/NOTES.txt, charts/praxis-gateway/templates/_helpers.tpl, charts/praxis-gateway/templates/deployment.yaml, charts/praxis-gateway/templates/metrics-auth.yaml, charts/praxis-gateway/templates/rolebinding.yaml

### Highlights
- New release **v0.3.2** — Grid v0.3.2
- New release **v0.3.1** — Grid v0.3.1
- New release **v0.3.0** — Grid v0.3.0
- New release **v0.3.0-rc.4** — Grid v0.3.0-rc.4

## praxis-proxy/mcp-rust-sdk (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #1 feat(deps): make sha2 optional behind a default feature (+53/-18) by @leseb files: conformance/Cargo.toml, crates/rmcp/Cargo.toml, crates/rmcp/README.md, crates/rmcp/src/model/skill.rs, crates/rmcp/tests/test_skills.rs, examples/clients/Cargo.toml


## praxis-proxy/operator (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #24 feat(k8s): add operator rollout acceptance (+2394/-313) by @cooktheryan files: .github/workflows/conformance.yaml, .github/workflows/integration.yaml, .github/workflows/rollout.yaml, CHANGELOG.md, deploy/rollout-test/backend.yaml, deploy/rollout-test/gateway.yaml, deploy/rollout-test/httproute.yaml, deploy/rollout-test/kustomization.yaml
- Add the operator-owned rollout reference resources consumed by praxis-proxy/praxis#1494.
- Preserve one replica by default; support the `praxis.sh/replicas` annotatio...
- #18 chore(deps): bump the patch-and-minor group across 1 directory with 2 updates [dependencies, rust] (+4/-4) by @dependabot files: Cargo.lock
- #20 Add license scan report and status (+5/-0) by @fossabot files: README.md


## praxis-proxy/pingora (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #7 feat(http): treat 2xx CONNECT responses as tunnel mode (+2129/-35) by @esnible files: pingora-core/src/protocols/http/compression/mod.rs, pingora-core/src/protocols/http/server.rs, pingora-core/src/protocols/http/v1/client.rs, pingora-core/src/protocols/http/v1/server.rs, pingora-proxy/src/lib.rs, pingora-proxy/src/proxy_common.rs, pingora-proxy/src/proxy_custom.rs, pingora-proxy/src/proxy_h1.rs
- #9 feat(server): allow graceful shutdown to exit when idle (+554/-2) by @cooktheryan files: pingora-core/src/server/mod.rs, pingora-core/src/services/listening.rs, pingora-core/src/services/mod.rs, pingora-core/tests/server_idle_gracefulshutdown.rs
- #10 build(deps): upgrade h2 to 0.4.20 (+74/-17) by @esnible files: Cargo.toml, pingora-core/src/protocols/http/v2/server.rs
- #8 fix(h1): close the connection after a refused CONNECT (+29/-0) by @esnible files: pingora-core/src/protocols/http/v1/server.rs


## praxis-proxy/policy (watch)

### Releases
- [v0.7.0](https://github.com/praxis-proxy/policy/releases/tag/v0.7.0) — 2026-11-20: v0.7.0- [v0.6.0](https://github.com/praxis-proxy/policy/releases/tag/v0.6.0) — 2026-11-06: v0.6.0
### Changes

Summary unavailable (null LLM). Source items:
- #340 feat(basic auth): identity resolver, user-name indexed yaml, .httpasswd dir, credential decoding (+16290/-320) by @tedhabeck files: CHANGELOG.md, Cargo.lock, Cargo.toml, Makefile, crates/builtins/Cargo.toml, crates/builtins/src/lib.rs, crates/builtins/src/plugins/identity_basic/config.rs, crates/builtins/src/plugins/identity_basic/credential.rs
**Goal:** A YAML backend c...
- #305 feat(apl): project resource and prompt payloads (+9504/-2014) by @monshri files: CHANGELOG.md, crates/ppe-apl-core/src/evaluator.rs, crates/ppe-apl-core/src/route.rs, crates/ppe-apl-core/src/step.rs, crates/ppe-apl-runtime/src/cmf_invoker.rs, crates/ppe-apl-runtime/src/dispatch_plan.rs, crates/ppe-apl-runtime/src/envelope_checks.rs, crates/ppe-apl-runtime/src/lib.rs
- #291 fix(secrets): apply secret changes without replacing policy [area/security, bug] (+7551/-1298) by @aviavissar files: CHANGELOG.md, crates/builtins/src/plugins/metadata_common/auth.rs, crates/builtins/src/secrets/vault/mod.rs, crates/builtins/tests/metadata_http/main.rs, crates/ppe-apl-runtime/src/visitor.rs, crates/ppe-core/src/engine.rs, crates/ppe-core/src/executor.rs, crates/ppe-core/src/hooks/payload.rs
- #354 feat(revocation): add the revocation.check hook and an RFC 7662 introspection checker [enhancement, area/security] (+6662/-541) by @terylt files: CHANGELOG.md, Makefile, crates/builtins/Cargo.toml, crates/builtins/src/lib.rs, crates/builtins/src/plugins/identity_jwt/resolver.rs, crates/builtins/src/plugins/mod.rs, crates/builtins/src/plugins/oauth_introspection/cache.rs, crates/builtins/src/plugins/oauth_introspection/checker.rs
- #391 feat(jwt): add OIDC Discovery to identity/jwt (+5892/-252) by @guicassolato files: CHANGELOG.md, Makefile, crates/builtins/Cargo.toml, crates/builtins/src/plugins/identity_jwt/config.rs, crates/builtins/src/plugins/identity_jwt/discovery.rs, crates/builtins/src/plugins/identity_jwt/discovery_refresh.rs, crates/builtins/src/plugins/identity_jwt/mod.rs, crates/builtins/src/plugins/identity_jwt/resolver.rs
- #315 feat(policy): verify JWT and DPoP with OpenSSL FIPS [area/security] (+5035/-316) by @araujof files: .github/fips-default.cnf, CHANGELOG.md, Cargo.lock, Cargo.toml, Makefile, README.md, crates/builtins/Cargo.toml, crates/builtins/benches/jwt_verify.rs
- #387 feat(metadata-http): add retries, caching and private destinations (+4719/-231) by @mkoushni files: CHANGELOG.md, crates/builtins/src/plugins/metadata_common/auth.rs, crates/builtins/src/plugins/metadata_common/cache/config.rs, crates/builtins/src/plugins/metadata_common/cache/flight.rs, crates/builtins/src/plugins/metadata_common/cache/key.rs, crates/builtins/src/plugins/metadata_common/cache/mod.rs, crates/builtins/src/plugins/metadata_common/cache/store.rs, crates/builtins/src/plugins/metadata_common/mod.rs
- #306 feat(policy): add FIPS profile (limited to SHA-256 for API keys) [area/security] (+4286/-378) by @evacchi files: .github/fips-no-provider.cnf, .github/fips-provider.cnf, .github/workflows/ci.yml, .github/workflows/integration-live.yml, .github/workflows/msrv.yaml, .github/workflows/release.yaml, AGENTS.md, CHANGELOG.md
- #385 feat(metadata-http): scaffold safe callout and bounded responses [enhancement, area/security] (+4227/-11) by @mkoushni files: CHANGELOG.md, Cargo.lock, Makefile, crates/builtins/Cargo.toml, crates/builtins/src/lib.rs, crates/builtins/src/plugins/metadata_common/auth.rs, crates/builtins/src/plugins/metadata_common/media_type.rs, crates/builtins/src/plugins/metadata_common/mod.rs
- #350 feat(metadata): project acquired facts across policy boundaries (+3888/-216) by @mkoushni files: CHANGELOG.md, Cargo.lock, Cargo.toml, crates/builtins/src/pdps/cedar_direct/request.rs, crates/builtins/src/pdps/cedar_direct/resolver.rs, crates/builtins/src/pdps/cel/activation.rs, crates/builtins/src/pdps/cel/resolver.rs, crates/builtins/src/pdps/opa/input.rs
- project immutable acquired metadata into APL, CEL, OPA, and Cedar with explicit lossless/common conversion rules

### Highlights
- New release **v0.7.0** — v0.7.0
- New release **v0.6.0** — v0.6.0

## praxis-proxy/praxis-proxy.github.io (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #53 feat(website): redesign the site as an AI gateway with curated docs navigation [approved, needs-kind] (+5208/-410) by @leseb files: AGENTS.md, README.md, assets/js/mx-pillars.js, assets/js/mx-proposals.js, assets/js/praxis-code-blocks.js, assets/scss/_control-design.scss, assets/scss/_mintlify.scss, assets/scss/_styles_project.scss
- #37 feat(docs): guide readers from first setup to configuration [approved, needs-kind] (+1118/-500) by @leseb files: README.md, assets/scss/_styles_project.scss, content/ai/container-quickstart.md, content/docs/_index.md, content/guides/_index.md, content/guides/extend/_index.md, content/guides/first-proxy.md, content/guides/install.md
- #60 fix(website): resolve UI audit findings in accessibility, touch targets, and dead code [approved, needs-kind] (+125/-1230) by @leseb files: assets/js/praxis-motion.js, assets/scss/_control-design.scss, assets/scss/_control-motion.scss, assets/scss/_docs_release.scss, assets/scss/_home_projects.scss, assets/scss/_shell.scss, assets/scss/_styles_project.scss, content/_index.md
- #57 fix(website): correct stale release facts and survive upstream doc moves [approved, needs-kind] (+479/-802) by @leseb files: .github/workflows/update-docs.yml, AGENTS.md, Makefile, assets/scss/_shell.scss, content/gateway/_index.md, content/guides/first-proxy.md, content/guides/operate/_index.md, content/policy/_index.md
- #47 feat(website): publish enhancement proposals from the enhancements repo [approved, needs-kind] (+931/-4) by @leseb files: .gitmodules, Makefile, README.md, assets/scss/_styles_project.scss, content/enhancements/_index.md, data/enhancements.json, layouts/_partials/enhancements/criteria-heading.html, layouts/_partials/enhancements/lifecycle.html
- #59 feat(website): add a homepage film introducing the Praxis gateway [approved, needs-kind] (+881/-1) by @leseb files: README.md, assets/js/praxis-motion.js, assets/scss/_home_projects.scss, content/_index.md, layouts/_partials/mx/intro-film.html, layouts/index.html, static/videos/praxis-intro-poster.jpg, static/videos/praxis-intro.mp4
- #42 feat(docs): surface AI APIs, providers, and operator recipes [approved, needs-kind] (+643/-164) by @leseb files: README.md, assets/scss/_styles_project.scss, data/ai_discovery.json, data/docs_navigation.json, data/docs_versions.json, layouts/_partials/ai-discovery.html, layouts/_partials/sidebar-tree.html, layouts/shortcodes/docs-journey.html
- #54 feat(website): follow the reorganized AI and core docs and rename the shell stylesheet [approved, needs-kind] (+705/-29) by @leseb files: AGENTS.md, assets/scss/_shell.scss, assets/scss/_styles_project.scss, data/ai_discovery.json, data/docs_navigation.json, data/docs_versions.json, layouts/_partials/docs-journey-steps.html, layouts/_partials/docs-start.html
- #61 feat(website): fold Grid and Policy into the unified gateway docs [approved, needs-kind] (+257/-241) by @leseb files: README.md, assets/scss/_shell.scss, content/gateway/access-policy.md, content/gateway/configure.md, content/gateway/multi-region.md, content/gateway/operate.md, content/grid/_index.md, content/policy/_index.md
- **One sidebar.** The P...
- #36 fix(docs): align onboarding links and release context [approved, needs-kind] (+217/-50) by @leseb files: Makefile, README.md, assets/json/offline-search-index.json, assets/scss/_styles_project.scss, content/ai/_index.md, content/ai/container-quickstart.md, content/grid/_index.md, data/docs_navigation.json
- #66 ci(website): report failed docs updates and warn on upstream sidebar drift [approved, needs-kind] (+172/-0) by @leseb files: .github/workflows/docs-drift.yml, .github/workflows/update-docs.yml, tools/docs.py, tools/workflow-issue.sh


