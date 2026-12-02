# vllm digest — 2026-12-02

_Since 30d · generated 2026-12-02T10:16:55Z_

## TL;DR for this month

- Release vllm-project/router@v0.1.17
- Release vllm-project/router@v0.1.18
- Release vllm-project/production-stack@vllm-stack-0.1.14
- Release vllm-project/llm-compressor@0.10.0.5
- Release vllm-project/llm-compressor@0.9.0.6

## vllm-project/semantic-router (core)


### bench

Summary unavailable (null LLM). Source items:
- #5886 [Feature] Make the decision model the first-class model for intelligent routing [wg/mom-routing] (+171268/-319578) by @Xunzhuo files: .dockerignore, .github/workflows/check-generated.yml, .github/workflows/ci.yml, .github/workflows/operator-ci.yml, .github/workflows/test-and-build.yml, .pre-commit-config.yaml, bench/README.md, bench/agent_crew/README.md
**Proposal:** [Decision Model as the First-Class Model](https://github.com/vllm-project/semantic-router/blob/xunzhuo/decision-model-first-class/web...
- #5853 [Feature] One catalog for the models the Router asks [wg/mom-routing] (+20862/-8236) by @Xunzhuo files: bench/agent_crew/configs/crew.yaml, bench/router_flow/configs/amd_auto_gpqa_omni.yaml, bench/router_flow/configs/amd_auto_hle_closed.yaml, bench/router_flow/configs/amd_auto_hle_glm52.yaml, bench/router_flow/configs/amd_auto_hle_hybrid.yaml, bench/router_flow/configs/amd_auto_livecode_glm52_omni.yaml, bench/router_flow/configs/amd_auto_livecode_kimi_k27_code_omni.yaml, bench/router_flow/configs/amd_auto_livecode_omni.yaml
- #5471 [Feature] Run scripted agent tasks through sr-bench [wg/evaluation-quality] (+4190/-1921) by @1fanwang files: bench/README.md, bench/agent_task_live_benchmark.py, bench/test_agent_task_live_benchmark.py, e2e/testing/vllm-sr-cli/README.md, e2e/testing/vllm-sr-cli/test_integration_agent_task_bench.py, e2e/testing/vllm-sr-cli/test_unit_agent_task_bench.py, src/vllm-sr/cli/sr_bench/adapters.py, src/vllm-sr/cli/sr_bench/agent_task.py
- #6507 [Feature] Serve a listener's rules to the vSR agent plugins (+1547/-29) by @subin9 files: bench/grounded_fusion/make_configs.py, config/config.yaml, dashboard/frontend/src/pages/ConfigPageListenerVSRPanel.test.tsx, dashboard/frontend/src/pages/ConfigPageListenerVSRPanel.tsx, dashboard/frontend/src/pages/configPageListenerVSRSupport.ts, dashboard/frontend/src/types/config.ts, e2e/pkg/fixtures/http.go, e2e/profiles/standalone/profile.go
- #5372 [Research] Add the agent KV tier and replica placement study [wg/data-plane-networking] (+796/-2) by @subin9 files: bench/README.md, bench/agent_kv_tier/README.md, bench/agent_kv_tier/__init__.py, bench/agent_kv_tier/common.sh, bench/agent_kv_tier/placement_proxy.py, bench/agent_kv_tier/prefix_ttft.py, bench/agent_kv_tier/prepare_traces.py, bench/agent_kv_tier/report.py
- #6160 [Bug] Refuse empty global sections and align the CLI with the Router [wg/developer-experience-ecosystem] (+211/-57) by @subin9 files: bench/agent_crew/configs/crew.yaml, dashboard/backend/handlers/setup_candidate_test.go, dashboard/frontend/src/lib/dslAlgorithmSchemas.ts, e2e/config/config.memory-user-valkey.yaml, src/semantic-router/pkg/config/api_routing_preview_test.go, src/semantic-router/pkg/config/canonical_global.go, src/semantic-router/pkg/config/loader.go, src/semantic-router/pkg/config/validator_dispatch_test.go
- An empty value under `global`, such as `router:` with nothing below it or a bare `global:`, is refused with `global.router is empty: remove it to keep its defaults...
- #5265 [Bug] Accept DeepSeek prompt cache token usage extensions [wg/data-plane-networking] (+184/-4) by @ZireaelK files: bench/agent_crew/check_provider.py, src/semantic-router/pkg/protocolcodec/codec_openai_chat_response.go, src/semantic-router/pkg/protocolcodec/codec_openai_chat_response_wire.go, src/semantic-router/pkg/protocolcodec/deepseek_prompt_cache_tokens_test.go, src/semantic-router/pkg/protocolcodec/official_schema_inventory_test.go, tools/test/services/provider-mocker/provider_mocker/schema_contract.json
- #6986 [Bug] Exclude sentinel-skipped rows from detector confusion matrix [wg/evaluation-quality] (+103/-2) by @Sanchar127 files: bench/hallucination/evaluate_halugate.py, bench/hallucination/test_evaluate_halugate_metrics.py
- #5985 [Bug] Define the router_flow configs' reasoning inline [wg/evaluation-quality] (+78/-26) by @Xunzhuo files: bench/router_flow/configs/amd_auto_gpqa_omni.yaml, bench/router_flow/configs/amd_auto_hle_closed.yaml, bench/router_flow/configs/amd_auto_hle_glm52.yaml, bench/router_flow/configs/amd_auto_hle_hybrid.yaml, bench/router_flow/configs/amd_auto_livecode_omni.yaml, bench/router_flow/configs/amd_auto_scicode_omni.yaml, bench/router_flow/configs/amd_auto_swe_glm52.yaml
- #5433 [Test] Register retained bench checks and owners [wg/evaluation-quality] (+72/-4) by @1fanwang files: bench/README.md, tools/agent/domains.yaml, tools/agent/scripts/tests/test_changed_files_path.py, tools/ci/tests/test_pr_change_classifier.py, tools/ci/verification_catalog.yaml, tools/make/soak.mk, tools/make/tooling.mk

**First-time contributors:** ZireaelK
### config

Summary unavailable (null LLM). Source items:
- #5886 [Feature] Make the decision model the first-class model for intelligent routing [wg/mom-routing] (+171268/-319578) by @Xunzhuo files: .dockerignore, .github/workflows/check-generated.yml, .github/workflows/ci.yml, .github/workflows/operator-ci.yml, .github/workflows/test-and-build.yml, .pre-commit-config.yaml, bench/README.md, bench/agent_crew/README.md
**Proposal:** [Decision Model as the First-Class Model](https://github.com/vllm-project/semantic-router/blob/xunzhuo/decision-model-first-class/web...
- #6867 [Feature] Redesign the Dashboard around a design system, a sidebar shell and task-first pages [wg/developer-experience-ecosystem] (+112863/-101545) by @Xunzhuo files: config/README.md, config/recipes/README.md, config/recipes/built-in/README.md, dashboard/README.md, dashboard/backend/auth/admin_audit_handler_test.go, dashboard/backend/auth/admin_meta_handlers.go, dashboard/backend/auth/admin_user_handlers.go, dashboard/backend/auth/audit_handler_support.go
- #6101 [Docs] Refresh the website after System Duo: homepage, latest docs, docs structure and content [wg/developer-experience-ecosystem] (+32327/-17309) by @Xunzhuo files: .gitattributes, README.md, config/README.md, config/config.yaml, config/recipes/built-in/latest/catalog.yaml, config/recipes/built-in/latest/mom-v1/README.md, config/recipes/vela-amd/README.md, dashboard/frontend/index.html
- #5853 [Feature] One catalog for the models the Router asks [wg/mom-routing] (+20862/-8236) by @Xunzhuo files: bench/agent_crew/configs/crew.yaml, bench/router_flow/configs/amd_auto_gpqa_omni.yaml, bench/router_flow/configs/amd_auto_hle_closed.yaml, bench/router_flow/configs/amd_auto_hle_glm52.yaml, bench/router_flow/configs/amd_auto_hle_hybrid.yaml, bench/router_flow/configs/amd_auto_livecode_glm52_omni.yaml, bench/router_flow/configs/amd_auto_livecode_kimi_k27_code_omni.yaml, bench/router_flow/configs/amd_auto_livecode_omni.yaml
- #6192 [Feature] Versioned System One API schemas: an API registry, one codec layer, systemone/0.2 and vllm-sr/5.0 [wg/router-models-inference-runtime] (+18807/-905) by @Xunzhuo files: .github/workflows/check-generated.yml, config/config.yaml, config/schemas/systemone/README.md, config/schemas/systemone/implicit-roles.json, config/schemas/systemone/no-valid-question.json, config/schemas/systemone/systemone-0.2.schema.yaml, config/schemas/systemone/vllm-sr-4.0.openapi.yaml, config/schemas/systemone/vllm-sr-5.0.extensions.yaml
- #7258 [Feature] Add GPT-6.2 Astra, GPT-6.2 Sol, and GPT-6.1 Terra to the model catalog [wg/evaluation-quality] (+8727/-1254) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/openai.yaml, config/catalog/resources/models/single/openai.yaml, config/catalog/resources/providers/openai.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #3744 [Feature] Admit Writer / Palmyra (Palmyra X6, Palmyra X5) to the Model Card catalog [wg/evaluation-quality] (+6169/-2386) by @Vaivaswat2244 files: config/catalog/README.md, config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/writer.yaml, config/catalog/resources/models/single/writer.yaml, config/catalog/resources/providers/writer.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7504 [Feature] Add Muse Wonder and Muse Ember to the Model Catalog [wg/evaluation-quality] (+7287/-1266) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/meta.yaml, config/catalog/resources/models/single/meta.yaml, config/catalog/resources/providers/meta.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7188 [Feature] Add Gemini 4 models to the model catalog [wg/evaluation-quality] (+8503/-3) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/gemini.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #6678 [Feature] Price login and keyed models from the catalog (+6806/-1115) by @subin9 files: config/catalog/README.md, config/catalog/resources/evaluations/single/anthropic.yaml, config/catalog/resources/models/single/anthropic.yaml, config/catalog/resources/providers/anthropic.yaml, config/catalog/resources/providers/openai.yaml, config/catalog/schemas/catalog-resources-v1.schema.json, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/types/modelCatalog.ts
- #7223 [Feature] Add four Gemma 4 IT checkpoints to the Model Catalog [wg/evaluation-quality] (+6079/-686) by @cxf2015 files: config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/vllm.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/registry_test.go, src/semantic-router/pkg/catalog/zz_generated_catalog.go, website/static/model-catalog/catalog.json

**First-time contributors:** Ajax-1, Alex-Wengg, LeON-Nie-code, Vikram12301, ZireaelK, cxf2015, henry3260, maithilijoshi20, suntp, weiyueli7, yibol9768-alt
### dashboard

Summary unavailable (null LLM). Source items:
- #6867 [Feature] Redesign the Dashboard around a design system, a sidebar shell and task-first pages [wg/developer-experience-ecosystem] (+112863/-101545) by @Xunzhuo files: config/README.md, config/recipes/README.md, config/recipes/built-in/README.md, dashboard/README.md, dashboard/backend/auth/admin_audit_handler_test.go, dashboard/backend/auth/admin_meta_handlers.go, dashboard/backend/auth/admin_user_handlers.go, dashboard/backend/auth/audit_handler_support.go
- #6101 [Docs] Refresh the website after System Duo: homepage, latest docs, docs structure and content [wg/developer-experience-ecosystem] (+32327/-17309) by @Xunzhuo files: .gitattributes, README.md, config/README.md, config/config.yaml, config/recipes/built-in/latest/catalog.yaml, config/recipes/built-in/latest/mom-v1/README.md, config/recipes/vela-amd/README.md, dashboard/frontend/index.html
- #5853 [Feature] One catalog for the models the Router asks [wg/mom-routing] (+20862/-8236) by @Xunzhuo files: bench/agent_crew/configs/crew.yaml, bench/router_flow/configs/amd_auto_gpqa_omni.yaml, bench/router_flow/configs/amd_auto_hle_closed.yaml, bench/router_flow/configs/amd_auto_hle_glm52.yaml, bench/router_flow/configs/amd_auto_hle_hybrid.yaml, bench/router_flow/configs/amd_auto_livecode_glm52_omni.yaml, bench/router_flow/configs/amd_auto_livecode_kimi_k27_code_omni.yaml, bench/router_flow/configs/amd_auto_livecode_omni.yaml
- #6192 [Feature] Versioned System One API schemas: an API registry, one codec layer, systemone/0.2 and vllm-sr/5.0 [wg/router-models-inference-runtime] (+18807/-905) by @Xunzhuo files: .github/workflows/check-generated.yml, config/config.yaml, config/schemas/systemone/README.md, config/schemas/systemone/implicit-roles.json, config/schemas/systemone/no-valid-question.json, config/schemas/systemone/systemone-0.2.schema.yaml, config/schemas/systemone/vllm-sr-4.0.openapi.yaml, config/schemas/systemone/vllm-sr-5.0.extensions.yaml
- #7258 [Feature] Add GPT-6.2 Astra, GPT-6.2 Sol, and GPT-6.1 Terra to the model catalog [wg/evaluation-quality] (+8727/-1254) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/openai.yaml, config/catalog/resources/models/single/openai.yaml, config/catalog/resources/providers/openai.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7188 [Feature] Add Gemini 4 models to the model catalog [wg/evaluation-quality] (+8503/-3) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/gemini.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #6678 [Feature] Price login and keyed models from the catalog (+6806/-1115) by @subin9 files: config/catalog/README.md, config/catalog/resources/evaluations/single/anthropic.yaml, config/catalog/resources/models/single/anthropic.yaml, config/catalog/resources/providers/anthropic.yaml, config/catalog/resources/providers/openai.yaml, config/catalog/schemas/catalog-resources-v1.schema.json, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/types/modelCatalog.ts
- #6348 [Bug] Refuse a prompt beyond every context window on the Router's own count, beside the signals, and answer a fallback with its last attempt [wg/data-plane-networking] (+5987/-136) by @Xunzhuo files: config/config.yaml, dashboard/backend/Dockerfile, src/semantic-router/cmd/main.go, src/semantic-router/go.mod, src/semantic-router/go.sum, src/semantic-router/internal/gatewayparity/fallback_test.go, src/semantic-router/pkg/classification/classifier_signal_systemone.go, src/semantic-router/pkg/config/canonical_catalog.go
- **#6319.** The window ...
- #6840 [Feature] Serve the Vela 3.1 pico packages in the model runtime [wg/router-models-inference-runtime] (+5331/-364) by @Xunzhuo files: config/fragments/signal/systemone/vela31-pico-labels-spans.yaml, config/schemas/systemone/vllm-sr-5.0.extensions.yaml, dashboard/frontend/scripts/generate-decision-runtime-catalog.py, dashboard/frontend/src/pages/decisionRuntimeCatalogProjection.test.mjs, src/model-runtime/docs/design.md, src/model-runtime/docs/records/vela31-pico-parity.md, src/model-runtime/pyproject.toml, src/model-runtime/tests/test_registry.py
- #6747 [Feature] Show each agent run as one tree in Replay, traces and Insights (+5296/-161) by @subin9 files: dashboard/backend/router/dashboard.openapi.json, dashboard/backend/routercontract/management.go, dashboard/frontend/src/app/AuthenticatedAppRoutes.tsx, dashboard/frontend/src/app/routeLoaders.ts, dashboard/frontend/src/app/routeManifest.ts, dashboard/frontend/src/generated/vsrHeaders.ts, dashboard/frontend/src/pages/InsightsPage.tsx, dashboard/frontend/src/pages/InsightsRecordPage.tsx
- #5704 [Feature] Model runtime: serve the Vela 3.0 d3 sizes (vela3-lite and up) [wg/router-models-inference-runtime] (+5037/-173) by @theohsiung files: dashboard/frontend/scripts/generate-decision-runtime-catalog.py, dashboard/frontend/src/pages/decisionRuntimeCatalogProjection.test.mjs, src/model-runtime/docs/design.md, src/model-runtime/docs/records/vela3-d3-parity.md, src/model-runtime/pyproject.toml, src/model-runtime/tests/test_gated_lora.py, src/model-runtime/tests/test_registry.py, src/model-runtime/tests/test_vela3_d3_decisions.py

**First-time contributors:** Alex-Wengg, LeON-Nie-code, Paperlz, Ti-Avanti, Y1X1n, ZireaelK, altale, cxf2015, darknight054, henry3260, justrightnow, suntp, weiyueli7, yibol9768-alt
### e2e

Summary unavailable (null LLM). Source items:
- #6101 [Docs] Refresh the website after System Duo: homepage, latest docs, docs structure and content [wg/developer-experience-ecosystem] (+32327/-17309) by @Xunzhuo files: .gitattributes, README.md, config/README.md, config/config.yaml, config/recipes/built-in/latest/catalog.yaml, config/recipes/built-in/latest/mom-v1/README.md, config/recipes/vela-amd/README.md, dashboard/frontend/index.html
- #5853 [Feature] One catalog for the models the Router asks [wg/mom-routing] (+20862/-8236) by @Xunzhuo files: bench/agent_crew/configs/crew.yaml, bench/router_flow/configs/amd_auto_gpqa_omni.yaml, bench/router_flow/configs/amd_auto_hle_closed.yaml, bench/router_flow/configs/amd_auto_hle_glm52.yaml, bench/router_flow/configs/amd_auto_hle_hybrid.yaml, bench/router_flow/configs/amd_auto_livecode_glm52_omni.yaml, bench/router_flow/configs/amd_auto_livecode_kimi_k27_code_omni.yaml, bench/router_flow/configs/amd_auto_livecode_omni.yaml
- #6192 [Feature] Versioned System One API schemas: an API registry, one codec layer, systemone/0.2 and vllm-sr/5.0 [wg/router-models-inference-runtime] (+18807/-905) by @Xunzhuo files: .github/workflows/check-generated.yml, config/config.yaml, config/schemas/systemone/README.md, config/schemas/systemone/implicit-roles.json, config/schemas/systemone/no-valid-question.json, config/schemas/systemone/systemone-0.2.schema.yaml, config/schemas/systemone/vllm-sr-4.0.openapi.yaml, config/schemas/systemone/vllm-sr-5.0.extensions.yaml
- #5471 [Feature] Run scripted agent tasks through sr-bench [wg/evaluation-quality] (+4190/-1921) by @1fanwang files: bench/README.md, bench/agent_task_live_benchmark.py, bench/test_agent_task_live_benchmark.py, e2e/testing/vllm-sr-cli/README.md, e2e/testing/vllm-sr-cli/test_integration_agent_task_bench.py, e2e/testing/vllm-sr-cli/test_unit_agent_task_bench.py, src/vllm-sr/cli/sr_bench/adapters.py, src/vllm-sr/cli/sr_bench/agent_task.py
- #5847 [Bug] Accept response fields the Router does not model from every backend and remove compat_gateway [wg/data-plane-networking] (+2219/-1897) by @Xunzhuo files: config/config.yaml, e2e/pkg/testmatrix/testcases.go, e2e/testcases/protocol_codec_gateway_fields.go, src/semantic-router/pkg/catalog/types.go, src/semantic-router/pkg/config/canonical_backend_pool.go, src/semantic-router/pkg/config/canonical_backend_pool_test.go, src/semantic-router/pkg/config/canonical_catalog.go, src/semantic-router/pkg/config/canonical_catalog_input.go
- #6030 [Feature] Unify multi-model shadow dispatch in router replay [wg/mom-routing] (+2803/-988) by @LeON-Nie-code files: config/config.yaml, config/fragments/plugin/router-replay/shadow.yaml, dashboard/frontend/src/lib/dslCapabilityPluginSchemas.test.ts, dashboard/frontend/src/lib/dslPluginSchemas.ts, e2e/profiles/router-replay/profile.go, e2e/profiles/router-replay/values.yaml, e2e/testcases/shadow_dispatch_multi_model.go, src/semantic-router/pkg/config/config_forms_cache_replay_test.go
- #5144 [Feature] Forward a deployment-injected credential only to trusted upstream gateways [wg/data-plane-networking] (+2323/-57) by @Alex-Wengg files: config/config.yaml, dashboard/frontend/src/pages/configPageModelFormSupport.test.ts, dashboard/frontend/src/pages/configPageModelFormSupport.ts, dashboard/frontend/src/pages/configPageSupport.ts, deploy/local/envoy.yaml, e2e/profiles/ai-gateway/gateway-resources/backend.yaml, e2e/profiles/ai-gateway/profile.go, e2e/profiles/all/imports.go
- #5870 [Bug] Translate Responses namespace tools so Codex CLI multi-agent and MCP tools pass the Router [wg/data-plane-networking] (+2034/-90) by @liuxiaocs7 files: e2e/testcases/protocol_codec_agent_client_replay.go, e2e/testcases/protocol_codec_agent_client_replay_test.go, e2e/testcases/protocol_codec_tool_lifecycle.go, e2e/testcases/testdata/agent_clients/README.md, e2e/testcases/testdata/agent_clients/codex-cli-0.166.0-responses-namespace-tool-loop.json, src/semantic-router/pkg/extproc/processor_protocol_anthropic_projection.go, src/semantic-router/pkg/extproc/processor_protocol_namespace_test.go, src/semantic-router/pkg/extproc/processor_req_body_response_object.go
- #6912 [Bug] Fix validation gaps, slow stops, silent saves and flaky tests [wg/developer-experience-ecosystem] (+1750/-304) by @subin9 files: dashboard/backend/handlers/config.go, dashboard/backend/handlers/config_global_raw.go, dashboard/backend/handlers/config_save_replay_warning.go, dashboard/backend/handlers/config_save_replay_warning_test.go, dashboard/backend/handlers/deploy.go, dashboard/backend/handlers/recipe_activation.go, dashboard/backend/handlers/runtime_config_apply.go, dashboard/backend/handlers/runtime_restart_required.go
- Validation runs the start's checks. The Router checks `store_backend` at load against the stores it can create, standalone validation runs the liste...
- #6751 [Feature] Route and block requests by the agent and request class (+1784/-81) by @subin9 files: config/config.yaml, config/fragments/signal/agent/subagent-roles.yaml, dashboard/frontend/src/components/DslGuide.tsx, dashboard/frontend/src/components/HeaderDisplay.tsx, dashboard/frontend/src/generated/vsrHeaders.ts, dashboard/frontend/src/lib/dslAgentSignalSchemas.test.ts, dashboard/frontend/src/lib/dslPluginSchemas.ts, dashboard/frontend/src/lib/dslPolicySignalSchemas.ts
- #6266 [Test] Merge single-case E2E profiles into shared deployments [wg/evaluation-quality] (+505/-1211) by @subin9 files: e2e/README.md, e2e/pkg/testmatrix/testcases.go, e2e/profiles/all/imports.go, e2e/profiles/all/imports_test.go, e2e/profiles/complexity-routing/values.yaml, e2e/profiles/conversation-routing/profile.go, e2e/profiles/conversation-routing/values.yaml, e2e/profiles/long-context-routing/profile.go

**First-time contributors:** Alex-Wengg, HanaAyane, LeON-Nie-code, Peterren, altale, cxf2015, henry3260, khs-alt, sharanharsoor, spped2000, timothystewart6
### perf

Summary unavailable (null LLM). Source items:
- #7352 [Bug] Isolate model benchmark groups in Production Benchmarks [wg/evaluation-quality] (+69/-10) by @liuxiaocs7 files: perf/README.md, perf/scripts/compare-model-baseline.sh, perf/scripts/run-component-benchmarks.sh, tools/ci/tests/test_perf_make_failure_propagation.py, tools/make/performance.mk
- #6057 [CI/Build] Release: pin the 0.5.0 performance base to the merged #5886 [wg/mom-routing] (+18/-13) by @Xunzhuo files: perf/README.md, tools/agent/docs/maintainer-ops.md, tools/ci/ci_plan.py, tools/ci/tests/test_pr_change_classifier.py
- #3638 build(deps): bump google.golang.org/grpc from 1.83.1 to 1.83.2 in /perf in the performance-go-security group across 1 directory [dependencies, go, wg/evaluation-quality] (+6/-6) by @dependabot files: perf/go.mod, perf/go.sum
- #7037 [Bug] Tidy perf's go.sum for the tokenizer loader the llmprotocol tests import [wg/data-plane-networking] (+2/-0) by @Xunzhuo files: perf/go.sum

### src

Summary unavailable (null LLM). Source items:
- #6101 [Docs] Refresh the website after System Duo: homepage, latest docs, docs structure and content [wg/developer-experience-ecosystem] (+32327/-17309) by @Xunzhuo files: .gitattributes, README.md, config/README.md, config/config.yaml, config/recipes/built-in/latest/catalog.yaml, config/recipes/built-in/latest/mom-v1/README.md, config/recipes/vela-amd/README.md, dashboard/frontend/index.html
- #6192 [Feature] Versioned System One API schemas: an API registry, one codec layer, systemone/0.2 and vllm-sr/5.0 [wg/router-models-inference-runtime] (+18807/-905) by @Xunzhuo files: .github/workflows/check-generated.yml, config/config.yaml, config/schemas/systemone/README.md, config/schemas/systemone/implicit-roles.json, config/schemas/systemone/no-valid-question.json, config/schemas/systemone/systemone-0.2.schema.yaml, config/schemas/systemone/vllm-sr-4.0.openapi.yaml, config/schemas/systemone/vllm-sr-5.0.extensions.yaml
- #5950 [Feature] Add vSR, a Claude Code plugin that runs the decision model inside the harness [wg/developer-experience-ecosystem] (+14771/-0) by @theohsiung files: .claude-plugin/marketplace.json, src/claude-code/.claude-plugin/icon.png, src/claude-code/.claude-plugin/plugin.json, src/claude-code/AGENTS.md, src/claude-code/DEVELOPMENT.md, src/claude-code/OWNER, src/claude-code/README.md, src/claude-code/assets/mark.ansi
- #5694 [Bug] Enable CUDA gated-delta fusion without causal-conv1d [wg/router-models-inference-runtime] (+12305/-25) by @WUKUNTAI-0211 files: src/model-runtime/docs/design.md, src/model-runtime/docs/records/cuda-causal-conv1d-exactness.json, src/model-runtime/docs/records/cuda-causal-conv1d-exactness.md, src/model-runtime/docs/records/cuda-gdn-prep-ab-probe.txt, src/model-runtime/docs/records/cuda-gdn-prep-variant-a.patch, src/model-runtime/docs/records/cuda-gdn-prep-variant-b.patch, src/model-runtime/docs/records/cuda-gdn-prep-without-causal-conv1d.json, src/model-runtime/docs/records/cuda-gdn-prep-without-causal-conv1d.md
- #7258 [Feature] Add GPT-6.2 Astra, GPT-6.2 Sol, and GPT-6.1 Terra to the model catalog [wg/evaluation-quality] (+8727/-1254) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/openai.yaml, config/catalog/resources/models/single/openai.yaml, config/catalog/resources/providers/openai.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #6336 [Bug] Raise the training projects to Python 3.11 and pin a patched filelock [wg/router-models-inference-runtime] (+627/-8496) by @WUKUNTAI-0211 files: CONTRIBUTING.md, src/model-runtime/requirements-lock.txt, src/training/kv_mapper/pyproject.toml, src/training/kv_mapper/uv.lock, src/training/model_classifier/classifier_model_fine_tuning_lora/pyproject.toml, src/training/model_classifier/classifier_model_fine_tuning_lora/uv.lock, src/training/model_classifier/domain_classifier/pyproject.toml, src/training/model_classifier/domain_classifier/uv.lock
- #3744 [Feature] Admit Writer / Palmyra (Palmyra X6, Palmyra X5) to the Model Card catalog [wg/evaluation-quality] (+6169/-2386) by @Vaivaswat2244 files: config/catalog/README.md, config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/writer.yaml, config/catalog/resources/models/single/writer.yaml, config/catalog/resources/providers/writer.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7504 [Feature] Add Muse Wonder and Muse Ember to the Model Catalog [wg/evaluation-quality] (+7287/-1266) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/meta.yaml, config/catalog/resources/models/single/meta.yaml, config/catalog/resources/providers/meta.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7188 [Feature] Add Gemini 4 models to the model catalog [wg/evaluation-quality] (+8503/-3) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/gemini.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #6678 [Feature] Price login and keyed models from the catalog (+6806/-1115) by @subin9 files: config/catalog/README.md, config/catalog/resources/evaluations/single/anthropic.yaml, config/catalog/resources/models/single/anthropic.yaml, config/catalog/resources/providers/anthropic.yaml, config/catalog/resources/providers/openai.yaml, config/catalog/schemas/catalog-resources-v1.schema.json, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/types/modelCatalog.ts
- #7223 [Feature] Add four Gemma 4 IT checkpoints to the Model Catalog [wg/evaluation-quality] (+6079/-686) by @cxf2015 files: config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/vllm.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/registry_test.go, src/semantic-router/pkg/catalog/zz_generated_catalog.go, website/static/model-catalog/catalog.json
- #6348 [Bug] Refuse a prompt beyond every context window on the Router's own count, beside the signals, and answer a fallback with its last attempt [wg/data-plane-networking] (+5987/-136) by @Xunzhuo files: config/config.yaml, dashboard/backend/Dockerfile, src/semantic-router/cmd/main.go, src/semantic-router/go.mod, src/semantic-router/go.sum, src/semantic-router/internal/gatewayparity/fallback_test.go, src/semantic-router/pkg/classification/classifier_signal_systemone.go, src/semantic-router/pkg/config/canonical_catalog.go

**First-time contributors:** Ajax-1, Alex-Wengg, Bella-rab, ErikJiang, HanaAyane, Jackmeson1, KEYS-A15, LaoChouPro, Lcos-000, LeON-Nie-code, Paperlz, PepperoniBlvd, Peterren, PyExtreme, Roy214, SamKo88927, Vikram12301, Y1X1n, ZireaelK, albertlieyingadrian, altale, amd-lalithnc, arnabwithab, awesome-pro, codarchive, cxf2015, darknight054, elysia395, glitch-ux, henry3260, justrightnow, karthikeyan1592, khs-alt, lhx692135353, luckybeet, maithilijoshi20, nej1gotnochill, qati, rahulssv-ibm, sharanharsoor, shiv2077, skyloevil, spped2000, suntp, timothystewart6, weiyueli7, xadereq, xrwang8, xushuo0629, yaojiejia, yibol9768-alt
### tools

Summary unavailable (null LLM). Source items:
- #6101 [Docs] Refresh the website after System Duo: homepage, latest docs, docs structure and content [wg/developer-experience-ecosystem] (+32327/-17309) by @Xunzhuo files: .gitattributes, README.md, config/README.md, config/config.yaml, config/recipes/built-in/latest/catalog.yaml, config/recipes/built-in/latest/mom-v1/README.md, config/recipes/vela-amd/README.md, dashboard/frontend/index.html
- #5950 [Feature] Add vSR, a Claude Code plugin that runs the decision model inside the harness [wg/developer-experience-ecosystem] (+14771/-0) by @theohsiung files: .claude-plugin/marketplace.json, src/claude-code/.claude-plugin/icon.png, src/claude-code/.claude-plugin/plugin.json, src/claude-code/AGENTS.md, src/claude-code/DEVELOPMENT.md, src/claude-code/OWNER, src/claude-code/README.md, src/claude-code/assets/mark.ansi
- #7318 [Feature] recipe-lab sub 3: sr-bench integration, live tier and the three-state verdict [wg/evaluation-quality] (+11562/-152) by @PharosEast files: tools/recipe-lab/README.md, tools/recipe-lab/REFERENCE.md, tools/recipe-lab/SCENARIOS.md, tools/recipe-lab/examples/smoke/build_live_manifest.py, tools/recipe-lab/examples/smoke/integration-smoke.sh, tools/recipe-lab/examples/smoke/live-smoke.sh, tools/recipe-lab/examples/smoke/mock_backend.py, tools/recipe-lab/examples/smoke/probe-smoke.sh
- #7314 [Feature] recipe-lab sub 2: replay-tier loop with contract, ledger and proposers [wg/evaluation-quality] (+10625/-86) by @PharosEast files: tools/linter/python/.ruff.toml, tools/make/tooling.mk, tools/recipe-lab/README.md, tools/recipe-lab/REFERENCE.md, tools/recipe-lab/examples/ledger-record.example.json, tools/recipe-lab/examples/records.example.jsonl, tools/recipe-lab/examples/smoke/build_mmlu_cases.py, tools/recipe-lab/examples/smoke/cases.jsonl
- #7258 [Feature] Add GPT-6.2 Astra, GPT-6.2 Sol, and GPT-6.1 Terra to the model catalog [wg/evaluation-quality] (+8727/-1254) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/openai.yaml, config/catalog/resources/models/single/openai.yaml, config/catalog/resources/providers/openai.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7504 [Feature] Add Muse Wonder and Muse Ember to the Model Catalog [wg/evaluation-quality] (+7287/-1266) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/meta.yaml, config/catalog/resources/models/single/meta.yaml, config/catalog/resources/providers/meta.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7188 [Feature] Add Gemini 4 models to the model catalog [wg/evaluation-quality] (+8503/-3) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/gemini.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #6678 [Feature] Price login and keyed models from the catalog (+6806/-1115) by @subin9 files: config/catalog/README.md, config/catalog/resources/evaluations/single/anthropic.yaml, config/catalog/resources/models/single/anthropic.yaml, config/catalog/resources/providers/anthropic.yaml, config/catalog/resources/providers/openai.yaml, config/catalog/schemas/catalog-resources-v1.schema.json, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/types/modelCatalog.ts
- #5259 [Feature] Add native RISC-V64 build support for standalone Router [wg/router-models-inference-runtime] (+6594/-9) by @LeON-Nie-code files: tools/agent/domains.yaml, tools/ci/image_artifacts.py, tools/ci/tests/test_docker_cross_compilation.py, tools/ci/tests/test_glide_source_build.py, tools/ci/tests/test_image_artifacts.py, tools/ci/tests/test_native_build_plan.py, tools/ci/tests/test_native_smoke_response.py, tools/ci/tests/test_native_toolchain_downloads.py
- #5471 [Feature] Run scripted agent tasks through sr-bench [wg/evaluation-quality] (+4190/-1921) by @1fanwang files: bench/README.md, bench/agent_task_live_benchmark.py, bench/test_agent_task_live_benchmark.py, e2e/testing/vllm-sr-cli/README.md, e2e/testing/vllm-sr-cli/test_integration_agent_task_bench.py, e2e/testing/vllm-sr-cli/test_unit_agent_task_bench.py, src/vllm-sr/cli/sr_bench/adapters.py, src/vllm-sr/cli/sr_bench/agent_task.py
- #7286 [Feature] Admit InclusionAI Ling 3.1 Flash, 3.0 Flash and 3.0 Flash VL to the Model Catalog [wg/evaluation-quality] (+5440/-434) by @koladefaj files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/inclusionai.yaml, config/catalog/resources/models/single/inclusionai.yaml, config/catalog/resources/providers/sglang.yaml, config/catalog/resources/providers/vllm.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml
- #6840 [Feature] Serve the Vela 3.1 pico packages in the model runtime [wg/router-models-inference-runtime] (+5331/-364) by @Xunzhuo files: config/fragments/signal/systemone/vela31-pico-labels-spans.yaml, config/schemas/systemone/vllm-sr-5.0.extensions.yaml, dashboard/frontend/scripts/generate-decision-runtime-catalog.py, dashboard/frontend/src/pages/decisionRuntimeCatalogProjection.test.mjs, src/model-runtime/docs/design.md, src/model-runtime/docs/records/vela31-pico-parity.md, src/model-runtime/pyproject.toml, src/model-runtime/tests/test_registry.py

**First-time contributors:** Alex-Wengg, Bella-rab, LeON-Nie-code, Paperlz, Roy214, Vikram12301, Y1X1n, ZireaelK, albertlieyingadrian, altale, amd-lalithnc, cxf2015, henry3260, maithilijoshi20, skyloevil, suntp, yibol9768-alt, yuki-uix
### website

Summary unavailable (null LLM). Source items:
- #6101 [Docs] Refresh the website after System Duo: homepage, latest docs, docs structure and content [wg/developer-experience-ecosystem] (+32327/-17309) by @Xunzhuo files: .gitattributes, README.md, config/README.md, config/config.yaml, config/recipes/built-in/latest/catalog.yaml, config/recipes/built-in/latest/mom-v1/README.md, config/recipes/vela-amd/README.md, dashboard/frontend/index.html
- #7258 [Feature] Add GPT-6.2 Astra, GPT-6.2 Sol, and GPT-6.1 Terra to the model catalog [wg/evaluation-quality] (+8727/-1254) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/openai.yaml, config/catalog/resources/models/single/openai.yaml, config/catalog/resources/providers/openai.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7775 [Feature] Derive contributor leaderboard release ranges from published releases [wg/developer-experience-ecosystem] (+5758/-3498) by @WUKUNTAI-0211 files: website/i18n/zh-Hans/code.json, website/scripts/generate-contributor-rank.mjs, website/scripts/lib/generated-source.test.mjs, website/scripts/lib/release-ranges.mjs, website/scripts/lib/release-ranges.test.mjs, website/src/data/contributorRank.generated.ts, website/src/pages/community/contributors.tsx
- #6336 [Bug] Raise the training projects to Python 3.11 and pin a patched filelock [wg/router-models-inference-runtime] (+627/-8496) by @WUKUNTAI-0211 files: CONTRIBUTING.md, src/model-runtime/requirements-lock.txt, src/training/kv_mapper/pyproject.toml, src/training/kv_mapper/uv.lock, src/training/model_classifier/classifier_model_fine_tuning_lora/pyproject.toml, src/training/model_classifier/classifier_model_fine_tuning_lora/uv.lock, src/training/model_classifier/domain_classifier/pyproject.toml, src/training/model_classifier/domain_classifier/uv.lock
- #3744 [Feature] Admit Writer / Palmyra (Palmyra X6, Palmyra X5) to the Model Card catalog [wg/evaluation-quality] (+6169/-2386) by @Vaivaswat2244 files: config/catalog/README.md, config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/writer.yaml, config/catalog/resources/models/single/writer.yaml, config/catalog/resources/providers/writer.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7504 [Feature] Add Muse Wonder and Muse Ember to the Model Catalog [wg/evaluation-quality] (+7287/-1266) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/benchmarks.yaml, config/catalog/resources/evaluations/single/meta.yaml, config/catalog/resources/models/single/meta.yaml, config/catalog/resources/providers/meta.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #7188 [Feature] Add Gemini 4 models to the model catalog [wg/evaluation-quality] (+8503/-3) by @liuxiaocs7 files: config/catalog/manifest.yaml, config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/gemini.yaml, config/catalog/resources/reasoning-families.yaml, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/pages/modelHubSupport.test.ts, src/semantic-router/pkg/catalog/zz_generated_catalog.go
- #6678 [Feature] Price login and keyed models from the catalog (+6806/-1115) by @subin9 files: config/catalog/README.md, config/catalog/resources/evaluations/single/anthropic.yaml, config/catalog/resources/models/single/anthropic.yaml, config/catalog/resources/providers/anthropic.yaml, config/catalog/resources/providers/openai.yaml, config/catalog/schemas/catalog-resources-v1.schema.json, config/recipes/built-in/latest/catalog.yaml, dashboard/frontend/src/types/modelCatalog.ts
- #7223 [Feature] Add four Gemma 4 IT checkpoints to the Model Catalog [wg/evaluation-quality] (+6079/-686) by @cxf2015 files: config/catalog/resources/evaluations/single/google.yaml, config/catalog/resources/models/single/google.yaml, config/catalog/resources/providers/vllm.yaml, config/recipes/built-in/latest/catalog.yaml, src/semantic-router/pkg/catalog/registry_test.go, src/semantic-router/pkg/catalog/zz_generated_catalog.go, website/static/model-catalog/catalog.json
- #5259 [Feature] Add native RISC-V64 build support for standalone Router [wg/router-models-inference-runtime] (+6594/-9) by @LeON-Nie-code files: tools/agent/domains.yaml, tools/ci/image_artifacts.py, tools/ci/tests/test_docker_cross_compilation.py, tools/ci/tests/test_glide_source_build.py, tools/ci/tests/test_image_artifacts.py, tools/ci/tests/test_native_build_plan.py, tools/ci/tests/test_native_smoke_response.py, tools/ci/tests/test_native_toolchain_downloads.py
- #6348 [Bug] Refuse a prompt beyond every context window on the Router's own count, beside the signals, and answer a fallback with its last attempt [wg/data-plane-networking] (+5987/-136) by @Xunzhuo files: config/config.yaml, dashboard/backend/Dockerfile, src/semantic-router/cmd/main.go, src/semantic-router/go.mod, src/semantic-router/go.sum, src/semantic-router/internal/gatewayparity/fallback_test.go, src/semantic-router/pkg/classification/classifier_signal_systemone.go, src/semantic-router/pkg/config/canonical_catalog.go
- **#6319.** The window ...

**First-time contributors:** AayushSaini101, Alex-Wengg, Bella-rab, FAUST-BENCHOU, LeON-Nie-code, Paperlz, PepperoniBlvd, Roy214, SamKo88927, ShubhaKC123, Vikram12301, Y1X1n, altale, amd-lalithnc, cxf2015, darknight054, henry3260, jadhavgaurav, justrightnow, lhx692135353, lyy26299, maithilijoshi20, nej1gotnochill, sharanharsoor, shiv2077, spped2000, suntp, timothystewart6, weiyueli7, xadereq, xrwang8, yibol9768-alt, yuki-uix


## vllm-project/vllm (core)

### Releases
- [v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0) — 2026-11-16: v0.34.0
### .buildkite

Summary unavailable (null LLM). Source items:
- #64998 [Rust Frontend] Add `/v1/messages` support [documentation, structured-output, ready, ci/build, gpt-oss, rust] (+2689/-181) by @sagearc files: .buildkite/test_areas/rust_frontend.yaml, rust/src/chat/src/event.rs, rust/src/chat/src/output/default/unified.rs, rust/src/chat/src/output/harmony/mod.rs, rust/src/chat/src/output/harmony/tests.rs, rust/src/chat/src/output/mod.rs, rust/src/chat/src/output/structured.rs, rust/src/chat/src/stream.rs

**First-time contributors:** sagearc
### .buildkite-test_areas-rust

Summary unavailable (null LLM). Source items:
- #64998 [Rust Frontend] Add `/v1/messages` support [documentation, structured-output, ready, ci/build, gpt-oss, rust] (+2689/-181) by @sagearc files: .buildkite/test_areas/rust_frontend.yaml, rust/src/chat/src/event.rs, rust/src/chat/src/output/default/unified.rs, rust/src/chat/src/output/harmony/mod.rs, rust/src/chat/src/output/harmony/tests.rs, rust/src/chat/src/output/mod.rs, rust/src/chat/src/output/structured.rs, rust/src/chat/src/stream.rs

**First-time contributors:** sagearc
### benchmarks

Summary unavailable (null LLM). Source items:
- #67580 [ROCm][Perf][Muse Spark] Add MI350P fused-MoE config for E=64,N=4096 [performance, rocm, ready] (+209/-0) by @mpashkovskii files: benchmarks/kernels/benchmark_moe.py, vllm/model_executor/layers/fused_moe/configs/E=64,N=4096,device_name=AMD_Instinct_MI350P.json

**First-time contributors:** mpashkovskii
### recipes

Summary unavailable (null LLM). Source items:
- #71095 [Rust Frontend] Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony` [documentation, rocm, frontend, intel-gpu, torch.compile, ci/build, multi-modality, tool-calling, deepseek, cpu, gpt-oss, kv-connector, nvidia, rust, kimi, glm, minimax, agents, beam, recipe] (+5255/-1145) by @BugenZhao files: recipes/models/openai/gpt-oss-120b.yaml, recipes/models/openai/gpt-oss-20b.yaml, rust/Cargo.lock, rust/Cargo.toml, rust/src/chat/Cargo.toml, rust/src/chat/src/backend/hf.rs, rust/src/chat/src/error.rs, rust/src/chat/src/lib.rs
- #65865 [Recipe] Update Zhenwu Kimi-K3.1-Pro settings [ready, kimi, recipe] (+8/-11) by @1195343015 files: recipes/models/moonshotai/Kimi-K3.1-Pro.yaml
- Remove hard-coded 810E network variables and explain how to select the host interfaces.
- Share the vLLM 0.32.0 PPU image between 810E and M890 and describe both d...

**First-time contributors:** 1195343015, BugenZhao
### rust

Summary unavailable (null LLM). Source items:
- #71095 [Rust Frontend] Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony` [documentation, rocm, frontend, intel-gpu, torch.compile, ci/build, multi-modality, tool-calling, deepseek, cpu, gpt-oss, kv-connector, nvidia, rust, kimi, glm, minimax, agents, beam, recipe] (+5255/-1145) by @BugenZhao files: recipes/models/openai/gpt-oss-120b.yaml, recipes/models/openai/gpt-oss-20b.yaml, rust/Cargo.lock, rust/Cargo.toml, rust/src/chat/Cargo.toml, rust/src/chat/src/backend/hf.rs, rust/src/chat/src/error.rs, rust/src/chat/src/lib.rs
- #71094 [Rust Frontend] Render gpt-oss Harmony prompts with a native token writer [gpt-oss, rust] (+3064/-346) by @BugenZhao files: rust/src/chat/src/backend/hf.rs, rust/src/chat/src/renderer/harmony/fixtures/empty_first_final_part.json, rust/src/chat/src/renderer/harmony/fixtures/empty_first_final_part.txt, rust/src/chat/src/renderer/harmony/fixtures/generate_python_parity.py, rust/src/chat/src/renderer/harmony/fixtures/mid_developer_tools.json, rust/src/chat/src/renderer/harmony/fixtures/mid_developer_tools.txt, rust/src/chat/src/renderer/harmony/fixtures/python_parity.json, rust/src/chat/src/renderer/harmony/fixtures/tool_roundtrip.txt
- #64998 [Rust Frontend] Add `/v1/messages` support [documentation, structured-output, ready, ci/build, gpt-oss, rust] (+2689/-181) by @sagearc files: .buildkite/test_areas/rust_frontend.yaml, rust/src/chat/src/event.rs, rust/src/chat/src/output/default/unified.rs, rust/src/chat/src/output/harmony/mod.rs, rust/src/chat/src/output/harmony/tests.rs, rust/src/chat/src/output/mod.rs, rust/src/chat/src/output/structured.rs, rust/src/chat/src/stream.rs
- #71270 [Rust Frontend] Generalize `Tokenizer` encoding over an added-token policy [rust, inkling] (+277/-124) by @BugenZhao files: rust/src/chat/src/renderer/inkling/tests.rs, rust/src/parser/src/unified/inkling.rs, rust/src/text/src/backend/hf/mod.rs, rust/src/tokenizer/src/hf.rs, rust/src/tokenizer/src/incremental.rs, rust/src/tokenizer/src/incremental/attribution/tests.rs, rust/src/tokenizer/src/lib.rs, rust/src/tokenizer/src/tekken.rs
- #71019 [Rust Frontend][DeepSeek V4] Encode special-token spellings in client text as plain text [deepseek, rust] (+223/-26) by @BugenZhao files: rust/src/chat/src/backend/hf.rs, rust/src/chat/src/renderer/deepseek.rs, rust/src/chat/src/renderer/deepseek_v4/mod.rs, rust/src/chat/src/renderer/deepseek_v4/tests.rs, rust/src/chat/src/renderer/deepseek_v41/mod.rs
- #71194 [Rust Frontend] Check composed structured-output constraints against xgrammar [rust] (+68/-2) by @BugenZhao files: rust/src/chat/src/output/structural_tag.rs, rust/src/engine-core-client/src/protocol/structured_outputs.rs, rust/src/server/src/routes/tests.rs
- #71252 [Rust Frontend] Fit the shm mm cache name within macOS's limit [ready, rust] (+17/-2) by @chenzl25 files: rust/Cargo.lock, rust/src/mm-cache/Cargo.toml, rust/src/mm-cache/src/sender.rs

**First-time contributors:** BugenZhao, chenzl25, sagearc
### tests-entrypoints

Summary unavailable (null LLM). Source items:
- #71191 [Frontend] Support min_tokens in Responses API [documentation, frontend, ready] (+6/-1) by @wangxiaoteng888 files: docs/serving/online_serving/openai_compatible_server.md, tests/entrypoints/openai/responses/test_sampling_params.py, vllm/entrypoints/openai/responses/protocol.py

**First-time contributors:** wangxiaoteng888
### tests-entrypoints-openai

Summary unavailable (null LLM). Source items:
- #71191 [Frontend] Support min_tokens in Responses API [documentation, frontend, ready] (+6/-1) by @wangxiaoteng888 files: docs/serving/online_serving/openai_compatible_server.md, tests/entrypoints/openai/responses/test_sampling_params.py, vllm/entrypoints/openai/responses/protocol.py

**First-time contributors:** wangxiaoteng888
### tests-lora

Summary unavailable (null LLM). Source items:
- #71201 [Bugfix][LoRA] Avoid leaking CPU cache pin when GPU pin_adapter fails [bug, ready, verified] (+44/-1) by @Mayalevich files: tests/lora/test_lora_manager.py, vllm/lora/model_manager.py

**First-time contributors:** Mayalevich
### tests-models

Summary unavailable (null LLM). Source items:
- #70615 [MM] Support mm_device_do_normalize for LLaVA-NeXT [documentation, ready, multi-modality] (+43/-3) by @guan404ming files: docs/design/mm_processing.md, tests/models/multimodal/generation_ppl_test/ppl_utils.py, tests/models/multimodal/generation_ppl_test/test_llava_next.py, vllm/model_executor/models/llava_next.py, vllm/model_executor/models/llava_next_video.py
- Extend device-side mm normalization (#50411) to LLaVA-NeXT and LLaVA-NeXT-Video, as #67505 did for LLaVA-OneVision.
- LLaVA-NeXT and LLa...
- #70985 [MM] Support mm_device_do_normalize for SigLIP [documentation, ready, multi-modality, pooling] (+12/-1) by @guan404ming files: docs/design/mm_processing.md, tests/models/multimodal/pooling/test_siglip.py, vllm/model_executor/models/siglip.py
- Extend device-side mm normalization (#50411) to the SigLIP embedding model (`SiglipModel`). Follows #70974 (CLIP). No open PR covers SigLIP.
- SigLIP ...
- #71207 [CI][Multimodal] Re-enable the Ultravox audio comparison on Transformers v5 [ready, multi-modality] (+0/-4) by @SyaOtiLan files: tests/models/multimodal/generation/test_common.py

**First-time contributors:** SyaOtiLan, guan404ming
### tests-models-pooling

Summary unavailable (null LLM). Source items:
- #70985 [MM] Support mm_device_do_normalize for SigLIP [documentation, ready, multi-modality, pooling] (+12/-1) by @guan404ming files: docs/design/mm_processing.md, tests/models/multimodal/pooling/test_siglip.py, vllm/model_executor/models/siglip.py
- Extend device-side mm normalization (#50411) to the SigLIP embedding model (`SiglipModel`). Follows #70974 (CLIP). No open PR covers SigLIP.
- SigLIP ...

**First-time contributors:** guan404ming
### tests-v1-simple_kv_offload

Summary unavailable (null LLM). Source items:
- #71032 [KV Offload] Allow fine-grained CPU hits with lazy SimpleCPUOffload [documentation, ready, nixl] (+75/-19) by @acisseJZhong files: docs/features/kv_offloading_usage.md, tests/v1/simple_kv_offload/test_integration.py, tests/v1/simple_kv_offload/test_scheduler.py, vllm/v1/simple_kv_offload/manager.py
*This PR was created by an AI agent on behalf of @acisseJZhong.*

**First-time contributors:** acisseJZhong
### vllm

Summary unavailable (null LLM). Source items:
- #66820 [Perf] Packed varlen audio encoder for fixed-window audio encoder (Qwen2-Audio) [documentation, ready, ci/build, multi-modality, qwen, mrv2, glm, cohere] (+406/-65) by @Zhang9628 files: vllm/model_executor/models/qwen2_audio.py
**The encoder cost is set by padding, not by the audio.** Padded audio encoders size their input by something other than the item's own length:
- **Fixed windo...
- #67580 [ROCm][Perf][Muse Spark] Add MI350P fused-MoE config for E=64,N=4096 [performance, rocm, ready] (+209/-0) by @mpashkovskii files: benchmarks/kernels/benchmark_moe.py, vllm/model_executor/layers/fused_moe/configs/E=64,N=4096,device_name=AMD_Instinct_MI350P.json
- #70955 [Feature][LoRA] Add SupportsLoRA and tower/connector LoRA for PaddleOCR-VL [documentation, ready, verified] (+104/-46) by @ytknzw files: docs/models/supported_models.md, vllm/model_executor/models/paddleocr_vl.py
- #71032 [KV Offload] Allow fine-grained CPU hits with lazy SimpleCPUOffload [documentation, ready, nixl] (+75/-19) by @acisseJZhong files: docs/features/kv_offloading_usage.md, tests/v1/simple_kv_offload/test_integration.py, tests/v1/simple_kv_offload/test_scheduler.py, vllm/v1/simple_kv_offload/manager.py
*This PR was created by an AI agent on behalf of @acisseJZhong.*
- #70615 [MM] Support mm_device_do_normalize for LLaVA-NeXT [documentation, ready, multi-modality] (+43/-3) by @guan404ming files: docs/design/mm_processing.md, tests/models/multimodal/generation_ppl_test/ppl_utils.py, tests/models/multimodal/generation_ppl_test/test_llava_next.py, vllm/model_executor/models/llava_next.py, vllm/model_executor/models/llava_next_video.py
- Extend device-side mm normalization (#50411) to LLaVA-NeXT and LLaVA-NeXT-Video, as #67505 did for LLaVA-OneVision.
- LLaVA-NeXT and LLa...
- #71257 [Bugfix][Multimodal] Fix MiniCPM-V 4.7 startup crash (cuda/cpu mismatch) in varlen vit_merger [bug, ready, nvidia] (+44/-1) by @johnsonshi files: tests/model_executor/test_minicpmv4_7.py, vllm/model_executor/models/minicpmv4_6.py
- #71201 [Bugfix][LoRA] Avoid leaking CPU cache pin when GPU pin_adapter fails [bug, ready, verified] (+44/-1) by @Mayalevich files: tests/lora/test_lora_manager.py, vllm/lora/model_manager.py

**First-time contributors:** Mayalevich, UNIDY2002, Zhang9628, aagallo, acisseJZhong, guan404ming, johnsonshi, mpashkovskii, wangxiaoteng888, ytknzw
### vllm-entrypoints-openai

Summary unavailable (null LLM). Source items:
- #71191 [Frontend] Support min_tokens in Responses API [documentation, frontend, ready] (+6/-1) by @wangxiaoteng888 files: docs/serving/online_serving/openai_compatible_server.md, tests/entrypoints/openai/responses/test_sampling_params.py, vllm/entrypoints/openai/responses/protocol.py

**First-time contributors:** wangxiaoteng888
### vllm-lora

Summary unavailable (null LLM). Source items:
- #71201 [Bugfix][LoRA] Avoid leaking CPU cache pin when GPU pin_adapter fails [bug, ready, verified] (+44/-1) by @Mayalevich files: tests/lora/test_lora_manager.py, vllm/lora/model_manager.py

**First-time contributors:** Mayalevich
### vllm-model_executor-layers

Summary unavailable (null LLM). Source items:
- #67580 [ROCm][Perf][Muse Spark] Add MI350P fused-MoE config for E=64,N=4096 [performance, rocm, ready] (+209/-0) by @mpashkovskii files: benchmarks/kernels/benchmark_moe.py, vllm/model_executor/layers/fused_moe/configs/E=64,N=4096,device_name=AMD_Instinct_MI350P.json
- #71237 [Quantization] Support pre-processed AutoRound MXFP8 weights [documentation, ready, quantization] (+13/-0) by @UNIDY2002 files: docs/features/preload.md, vllm/model_executor/layers/quantization/inc/schemes/inc_mxfp8_linear.py
- #70179 [Quantization] Forward pre-processed support for INC FP8 [ready, quantization] (+8/-0) by @UNIDY2002 files: vllm/model_executor/layers/quantization/inc/inc_linear.py, vllm/model_executor/layers/quantization/inc/schemes/inc_fp8_linear.py

**First-time contributors:** UNIDY2002, mpashkovskii
### vllm-model_executor-models

Summary unavailable (null LLM). Source items:
- #66820 [Perf] Packed varlen audio encoder for fixed-window audio encoder (Qwen2-Audio) [documentation, ready, ci/build, multi-modality, qwen, mrv2, glm, cohere] (+406/-65) by @Zhang9628 files: vllm/model_executor/models/qwen2_audio.py
**The encoder cost is set by padding, not by the audio.** Padded audio encoders size their input by something other than the item's own length:
- **Fixed windo...

**First-time contributors:** Zhang9628
### vllm-v1-simple_kv_offload

Summary unavailable (null LLM). Source items:
- #71032 [KV Offload] Allow fine-grained CPU hits with lazy SimpleCPUOffload [documentation, ready, nixl] (+75/-19) by @acisseJZhong files: docs/features/kv_offloading_usage.md, tests/v1/simple_kv_offload/test_integration.py, tests/v1/simple_kv_offload/test_scheduler.py, vllm/v1/simple_kv_offload/manager.py
*This PR was created by an AI agent on behalf of @acisseJZhong.*

**First-time contributors:** acisseJZhong

### Highlights
- New release **v0.34.0** — v0.34.0

## vllm-project/DeepGEMM (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #71 Merge upstream public release 26/11/26 (deepseek-ai/DeepGEMM#525) (+14190/-6328) by @zyongye files: AI/nvfp4-mega-moe.md, README.md, csrc/apis/attention.hpp, csrc/apis/einsum.hpp, csrc/apis/epilogue_class.hpp, csrc/apis/experimental.hpp, csrc/apis/gemm.hpp, csrc/apis/hyperconnection.hpp
- #44 Add SM90 FP8 x FP4 Mega MoE kernel (+2550/-104) by @simon-veitner-redhat files: README.md, csrc/apis/mega_moe.hpp, csrc/jit_kernels/heuristics/mega_moe.hpp, csrc/jit_kernels/impls/sm90_fp8_fp4_mega_moe.hpp, deep_gemm/_C.py, deep_gemm/__init__.py, deep_gemm/include/deep_gemm/comm/barrier.cuh, deep_gemm/include/deep_gemm/impls/sm90_fp8_fp4_mega_moe.cuh
- #57 SM90 Mega MoE: FP8 routed experts with FP32 128x128 block scales (GLM-5.3-Flash) (+595/-130) by @simon-veitner-redhat files: README.md, csrc/apis/mega_moe.hpp, csrc/jit_kernels/heuristics/mega_moe.hpp, csrc/jit_kernels/impls/sm90_fp8_fp4_mega_moe.hpp, deep_gemm/__init__.py, deep_gemm/include/deep_gemm/impls/sm90_fp8_fp4_mega_moe.cuh, deep_gemm/include/deep_gemm/layout/mega_moe.cuh, deep_gemm/include/deep_gemm/ptx/ld_st.cuh
- #51 MegaMoE: faster NVFP4 epilogues, TRT-LLM weight layout for BF16 (+372/-77) by @jeejeelee files: csrc/apis/mega_moe.hpp, csrc/jit_kernels/impls/sm100_bf16_mega_moe.hpp, deep_gemm/_C.py, deep_gemm/include/deep_gemm/impls/sm100_bf16_mega_moe.cuh, deep_gemm/include/deep_gemm/impls/sm100_fp4_fp4_mega_moe.cuh, deep_gemm/mega/__init__.py, tests/test_bf16_mega_moe_trtllm.py
- NVFP4: staged L1 SF writes, earlier L2 destination fetch, pipelined combine for larger batches with the post-expert norm. Muse Spark shapes, 2048 tok/rank: 603 -> 555 us; outp...
- #45 Use native torch 2.14 stable APIs (+42/-111) by @qqaatw files: .github/workflows/_build.yml, .github/workflows/build.yml, .github/workflows/publish.yml, README.md, csrc/apis/einsum.hpp, csrc/apis/layout.hpp, csrc/apis/locality_domain.hpp, csrc/apis/mega_mhc.hpp
- #64 Fix SM90 tf32_hc_prenorm_gemm WGMMA register reuse race (cherry-pick deepseek-ai#448) (+63/-1) by @mgoin files: deep_gemm/include/deep_gemm/impls/sm90_tf32_hc_prenorm_gemm.cuh, tests/test_hyperconnection.py
- #59 Fix MegaMoE combine readiness under CUDA graph replay (cherry-pick deepseek-ai#451) (+21/-9) by @gau-nernst files: deep_gemm/include/deep_gemm/impls/sm100_bf16_mega_moe.cuh, deep_gemm/include/deep_gemm/impls/sm100_fp8_fp4_mega_moe.cuh, deep_gemm/include/deep_gemm/impls/sm100_fp8_fp4_mega_moe_situ.cuh, deep_gemm/include/deep_gemm/impls/sm100_nvfp4_mega_moe.cuh, deep_gemm/include/deep_gemm/layout/mega_moe.cuh
- #66 SM90 Mega MoE: fix task-group L1 warmup deadlock when L1 has more N clusters than L2 (+18/-6) by @simon-veitner-redhat files: deep_gemm/include/deep_gemm/scheduler/mega_moe.cuh, tests/test_mega_moe.py
- #63 SM90 paged MQA metadata: take the batch size at runtime (+11/-9) by @mgoin files: csrc/jit_kernels/impls/sm90_fp8_mqa_logits.hpp, deep_gemm/include/deep_gemm/scheduler/sm90_paged_mqa_logits.cuh
- #72 Fix SM90 JIT compile: guard `__fmul2_rn` in `fast_exp_ftz` (+10/-3) by @simon-veitner-redhat files: deep_gemm/include/deep_gemm/common/math.cuh, tests/test_mega_moe_transform.py
- #73 Fix SM120 GEMM compile: update `apply_values` calls to the new epilogue signature (+2/-2) by @simon-veitner-redhat files: deep_gemm/include/deep_gemm/impls/sm120_bf16_gemm.cuh, deep_gemm/include/deep_gemm/impls/sm120_fp8_fp4_gemm_1d1d.cuh


## vllm-project/FlashKDA (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #18 Prune unreachable kernel variants (132 → 9 per arch) (+225/-403) by @gau-nernst files: README.md, benchmarks/bench_fwd.py, csrc/flash_kda.cpp, csrc/flash_kda.h, csrc/fwd.h, csrc/smxx/fwd_kernel1.cuh, csrc/smxx/fwd_kernel2.cuh, csrc/smxx/fwd_launch.cu
- #17 Optimize SM90/SM100/SM120 codegen: K_SW128 TMA, zero-spill K2, FFMA2 (+142/-134) by @gau-nernst files: csrc/smxx/fwd_kernel1.cuh, csrc/smxx/fwd_kernel2.cuh, csrc/smxx/fwd_launch.cu, csrc/smxx/utils.cuh, setup.py


## vllm-project/FlashMLA (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #45 Sync upstream through the 2026.11.26 Ascend update (#255) (+368/-1119) by @zyongye files: README.md, csrc/3rdparty/kerutils/include/kerutils/supplemental/torch_tensors.h, csrc/api/api.cpp, csrc/api/sparse_prefill.cpp, csrc/cuda_kernels/legacy/sm100/prefill/sparse/fwd_for_small_topk/head128/phase1.cuh, csrc/cuda_kernels/sm100/common_subroutine.h, csrc/cuda_kernels/sm100/decode/sparse/head64/kernel.cuh, csrc/cuda_kernels/sm100/helpers.h
- #37 Sm90 small heads etap prefill support (+640/-1) by @huishi-hs files: csrc/cuda_kernels/legacy/sm90/prefill/sparse/etap.cuh, csrc/cuda_kernels/legacy/sm90/prefill/sparse/phase1.cuh, tests/bench_small_heads_sparse_prefill.py, tests/test_flash_mla_sparse_prefill.py


## vllm-project/MSA (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #48 [Perf][Indexer] Q8KV8 prefill indexer performance optimizations (+1392/-691) by @pgera files: python/fmha_sm100/cute/README.md, python/fmha_sm100/cute/q8_indexer_interface.py, python/fmha_sm100/cute/src/sm100/q8kv8_indexer_prefill.py, python/fmha_sm100/cute/src/sm100/q8kv8_indexer_prefill_plan.py, python/fmha_sm100/cute/test_q8_indexer.py
- #50 [Perf][Decode] Q8KV4 H4 Decode Indexer (Further Opt Instructions) (+235/-49) by @caitlinw-nvidia files: python/fmha_sm100/cute/src/sm100/q8kv4_indexer_decode.py
- Partial maxima are held in reg...
- #51 [Perf][Indexer] Q8KV8 prefill indexer: lower host overhead per launch (+162/-84) by @zyongye files: python/fmha_sm100/cute/q8_indexer_interface.py, python/fmha_sm100/cute/src/sm100/q8kv8_indexer_prefill_plan.py
- #52 m3_topk: split long decode rows over a CTA (+154/-3) by @caitlinw-nvidia files: python/fmha_sm100/csrc/include/indexer_topk/m3_topk.cuh, python/fmha_sm100/csrc/include/indexer_topk/topk_select.cuh


## vllm-project/afd-plugin (watch)

### Releases
- [v0.34.0rc1](https://github.com/vllm-project/afd-plugin/releases/tag/v0.34.0rc1) — 2026-12-01: v0.34.0rc1- [v0.32.0rc1](https://github.com/vllm-project/afd-plugin/releases/tag/v0.32.0rc1) — 2026-11-04: v0.32.0rc1
### Changes

Summary unavailable (null LLM). Source items:
- #603 [NPU] Add async Mega operators and A5 DeepSeek-V4-Flash integration [documentation, Ascend, NVIDIA, ready] (+40926/-71) by @Nova-xiao files: README.md, afd_plugin/compat/npu/feature_validation.py, afd_plugin/compat/npu/ops.py, afd_plugin/compat/npu/runtime_config.py, afd_plugin/config.py, afd_plugin/connectors/factory.py, afd_plugin/connectors/npu/async_mega/__init__.py, afd_plugin/connectors/npu/async_mega/connector.py
**Revision status:** Synchronized with the work branch at
- #653 Sync main (67577572) into the vLLM 0.34.0 upgrade branch [documentation, Ascend, NVIDIA] (+18537/-3471) by @ronenkat files: .agents/skills/deploy-dsv4-flash-async/references/w4a8-startup.md, .agents/skills/review-pr/SKILL.md, .agents/skills/review-pr/references/checks/test-quality-evaluation.md, .agents/skills/review-pr/references/checks/tests-docs-checklist.md, .agents/skills/review-pr/references/modules/execution-platforms.md, .agents/skills/review-pr/references/modules/model-integration.md, .agents/skills/review-pr/references/process/review-execution.md, .agents/skills/run-vllm-bench-k8s/SKILL.md
- #688 [NPU] Add Ascend 950 registered-buffer CAM transport [documentation, Ascend] (+15566/-296) by @GuangyuZhu04 files: .gitattributes, LICENSE, MANIFEST.in, afd_async_op_lib.py, afd_plugin/compat/npu/feature_validation.py, afd_plugin/compat/npu/ops.py, afd_plugin/connectors/npu/async_cam.py, afd_plugin/connectors/npu/async_cam_runtime/async_cam_dbo.py
- #539 test: prune redundant unit tests and preserve behavior coverage (+2446/-7155) by @jiaran-king files: .agents/skills/upgrade-layered-gmm-ops/SKILL.md, .agents/skills/upgrade-layered-gmm-ops/references/validation.md, .buildkite/cuda/test-merge.yml, .buildkite/cuda/test-ready.yml, AGENTS.md, README.md, docs/UT_MAINTENANCE.md, docs/design/module/compatibility_and_patches.md
- #627 [NPU] Build afd_async transport operators for Ascend 950 [documentation, Ascend, NVIDIA] (+7340/-316) by @GuangyuZhu04 files: .agents/skills/deploy-dsv4-flash-async/references/w4a8-startup.md, .agents/skills/review-pr/references/checks/test-quality-evaluation.md, .agents/skills/review-pr/references/checks/tests-docs-checklist.md, .agents/skills/review-pr/references/modules/execution-platforms.md, .agents/skills/review-pr/references/process/review-execution.md, .buildkite/cuda/test-merge.yml, .buildkite/cuda/test-ready.yml, LICENSE
- #618 feat(elastic): AFD elastic scaling on Ascend NPU [documentation, Ascend, NVIDIA] (+7433/-88) by @yzchang-plus files: afd_plugin/__init__.py, afd_plugin/compat/npu/runtime.py, afd_plugin/compat/patches/async_dp_engine.py, afd_plugin/compat/patches/config_validation.py, afd_plugin/compat/patches/elastic.py, afd_plugin/compat/patches/elastic_actors.py, afd_plugin/compat/patches/elastic_parallel.py, afd_plugin/compat/patches/npu/ascend_config.py
- #682 [NPU] Remove the Ascend 950 compact CAM operators from #627 [documentation, Ascend] (+90/-6589) by @GuangyuZhu04 files: LICENSE, csrc/npu/README.md, csrc/npu/ascend_kernels/afd_async_combine_recv_arch35/op_host/afd_async_combine_recv.cpp, csrc/npu/ascend_kernels/afd_async_combine_recv_arch35/op_kernel/afd_async_combine_recv.cpp, csrc/npu/ascend_kernels/afd_async_combine_recv_arch35/op_kernel/afd_async_combine_recv.h, csrc/npu/ascend_kernels/afd_async_combine_recv_arch35/op_kernel/afd_async_combine_recv_tiling.h, csrc/npu/ascend_kernels/afd_async_combine_send_arch35/op_host/afd_async_combine_send.cpp, csrc/npu/ascend_kernels/afd_async_combine_send_arch35/op_kernel/afd_async_combine_send.cpp
- #517 [NPU]:Add Pull-based MegaMoE execution for Async CAM (+5122/-239) by @lirx-pd files: afd_plugin/compat/npu/feature_validation.py, afd_plugin/connectors/__init__.py, afd_plugin/connectors/base.py, afd_plugin/connectors/npu/__init__.py, afd_plugin/connectors/npu/async_cam.py, afd_plugin/connectors/npu/async_cam_runtime/__init__.py, afd_plugin/connectors/npu/async_cam_runtime/async_cam_pull.py, afd_plugin/connectors/npu/async_cam_runtime/async_cam_startup.py
- #561 Refactor E2E scenarios into model-owned cases [documentation, Ascend, NVIDIA, ready] (+3853/-1297) by @jiaran-king files: .agents/skills/run-e2e/SKILL.md, .agents/skills/run-e2e/resources/k8-multi-pod.md, docs/design/module/e2e_testing.md, docs/gpu/NCCL_P2P_CONNECTOR_USER_GUIDE.md, tests/conftest.py, tests/e2e/README.md, tests/e2e/accuracy/gsm8k.py, tests/e2e/case.py
- #654 Upgrade GPU and Ascend backends to vLLM 0.34.0 [documentation, Ascend, NVIDIA, weekly-test] (+2189/-2656) by @jiangkuaixue123 files: .agents/skills/upgrade-gpu-version/references/20261120-v0.32.0-to-v0.34.0-lessons.md, .github/ISSUE_TEMPLATE/100-bug-report.yml, .github/ISSUE_TEMPLATE/200-feature-request.yml, .github/PULL_REQUEST_TEMPLATE.md, afd_plugin/__init__.py, afd_plugin/compat/__init__.py, afd_plugin/compat/npu/runtime.py, afd_plugin/compat/patches/async_dp_engine.py
- GPU upgrade from #617 and Ascend upgrade from #651.

### Highlights
- New release **v0.34.0rc1** — v0.34.0rc1
- New release **v0.32.0rc1** — v0.32.0rc1

## vllm-project/agentic-api (watch)

### Releases
- [v0.10.0](https://github.com/vllm-project/agentic-api/releases/tag/v0.10.0) — 2026-11-09: v0.10.0
### Changes

Summary unavailable (null LLM). Source items:
- #506 refactor: unify checkpoints and fix compaction parity gaps (+45385/-1546) by @maralbahari files: .rust-file-sizes.json, ARCHITECTURE.md, crates/agentic-server-core/benches/storage_crud.rs, crates/agentic-server-core/src/events/mod.rs, crates/agentic-server-core/src/events/validate.rs, crates/agentic-server-core/src/executor/accumulator/json.rs, crates/agentic-server-core/src/executor/compaction.rs, crates/agentic-server-core/src/executor/compaction/carry_over.rs
**Cleanup**
- Carry the typed `ResponseCheckpoint` from rehydration into persis...
- #606 fix: complete native inference capabilities and qualification (+44590/-51) by @maralbahari files: ARCHITECTURE.md, Cargo.lock, crates/agentic-server-core/src/types/io/input/validation.rs, crates/agentic-server-core/src/types/request_response/capability_tests.rs, crates/agentic-server-core/src/types/request_response/unsupported.rs, crates/agentic-server-core/tests/cassettes/README.md, crates/agentic-server-native/Cargo.toml, crates/agentic-server-native/src/main.rs
- #503 refactor: append conversation turns like OpenAI instead of rejecting them (3/5) (+31202/-999) by @maralbahari files: ARCHITECTURE.md, crates/agentic-llm-d/src/context.rs, crates/agentic-llm-d/tests/split_execution_integration.rs, crates/agentic-server-core/benches/storage_concurrent.rs, crates/agentic-server-core/benches/storage_crud.rs, crates/agentic-server-core/migrations/0010_drop_conversation_revision.sql, crates/agentic-server-core/src/executor/compaction.rs, crates/agentic-server-core/src/executor/engine.rs
- #505 refactor: public items in history and one persist path (4/5) (+18123/-7590) by @maralbahari files: .agents/skills/agentic-api-engineering/SKILL.md, .rust-file-sizes.json, ARCHITECTURE.md, crates/agentic-llm-d/src/handler.rs, crates/agentic-llm-d/tests/split_execution_integration.rs, crates/agentic-server-core/src/executor/compaction.rs, crates/agentic-server-core/src/executor/compaction/carry_over.rs, crates/agentic-server-core/src/executor/engine.rs
- #536 feat: resolve Responses file_id references from the Files API (+16101/-376) by @LeaderOnePro files: ARCHITECTURE.md, CHANGELOG.md, Cargo.lock, ROADMAP.md, crates/agentic-llm-d/src/handler.rs, crates/agentic-llm-d/src/main.rs, crates/agentic-llm-d/src/runner.rs, crates/agentic-llm-d/tests/split_execution_integration.rs
- #496 feat: run background responses on the HTTP Responses API (+14986/-132) by @Zheng-Lu files: .rust-file-sizes.json, ARCHITECTURE.md, CHANGELOG.md, README.md, crates/agentic-server-core/migrations/0014_background_responses.sql, crates/agentic-server-core/src/config.rs, crates/agentic-server-core/src/config/background.rs, crates/agentic-server-core/src/config/responses.rs
- #562 fix: refuse a stored turn that resends an item its history holds (+9588/-640) by @Baiiiiiiiiii files: ARCHITECTURE.md, crates/agentic-server-core/src/executor/modes/response.rs, crates/agentic-server-core/src/executor/persist.rs, crates/agentic-server-core/src/executor/rehydrate.rs, crates/agentic-server-core/src/executor/rehydrate/tests.rs, crates/agentic-server-core/src/executor/translate/tests.rs, crates/agentic-server-core/src/storage/types/response.rs, crates/agentic-server-core/tests/cassettes/README.md
- #382 feat: integrate direct vLLM inference with the shared executor (+7528/-1473) by @franciscojavierarceo files: .rust-file-sizes.json, ARCHITECTURE.md, CHANGELOG.md, Cargo.lock, Cargo.toml, README.md, crates/agentic-server-core/src/events/normalize.rs, crates/agentic-server-core/src/executor/accumulator/mod.rs
- #574 refactor: give each executor request-path job one owner (#549) (+1201/-6921) by @haoshan98 files: .agents/skills/maintainer-standards/references/protected-core.md, ARCHITECTURE.md, CHANGELOG.md, crates/agentic-llm-d/src/handler.rs, crates/agentic-llm-d/tests/split_execution_integration.rs, crates/agentic-server-core/benches/accumulator_throughput.rs, crates/agentic-server-core/benches/cassettes/reasoning-and-tool-call-Qwen-Qwen3-30B-A3B-FP8-streaming.yaml, crates/agentic-server-core/benches/executor_throughput.rs
- #573 fix(messages): pass through upstream-run native server tools (+6912/-144) by @justrightnow files: crates/agentic-server-core/src/config.rs, crates/agentic-server-core/src/executor/messages_context.rs, crates/agentic-server-core/src/executor/messages_request.rs, crates/agentic-server-core/src/executor/messages_server_tools.rs, crates/agentic-server-core/src/executor/messages_server_tools/tests.rs, crates/agentic-server-core/src/executor/messages_stream/blocks.rs, crates/agentic-server-core/src/executor/messages_tools/tests.rs, crates/agentic-server-core/src/executor/mod.rs

### Highlights
- New release **v0.10.0** — v0.10.0

## vllm-project/aibrix (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #3707 [Refactor] Reorganize gateway helpers and tests by source file [kind/documentation, area/gateway, triage/needs-information, area/testing, area/cicd] (+9951/-10049) by @varungup90 files: cmd/plugins/main.go, hack/extproc-xds/README.md, pkg/plugins/gateway/ENV_VARS.md, pkg/plugins/gateway/envoycontract/envoy_config_test.go, pkg/plugins/gateway/envoycontract/envoy_failures_test.go, pkg/plugins/gateway/envoycontract/envoy_test.go, pkg/plugins/gateway/envoycontract/extproc_audio_voices_test.go, pkg/plugins/gateway/envoycontract/extproc_config_test.go
**What changed**
- **Hel...
- #3582 [Misc] Split pkg/plugins/gateway util.go by topic (PR 1 of #3557) [area/gateway, triage/accepted] (+2959/-2732) by @Yasas-Sri files: pkg/plugins/gateway/config_profile.go, pkg/plugins/gateway/config_profile_test.go, pkg/plugins/gateway/error_response.go, pkg/plugins/gateway/error_response_test.go, pkg/plugins/gateway/multipart.go, pkg/plugins/gateway/multipart_test.go, pkg/plugins/gateway/tracing.go, pkg/plugins/gateway/tracing_test.go
- #3609 [Misc] Consolidate small test pairs and split gateway_test.go (PR 6 o… [area/gateway, triage/accepted] (+2120/-2003) by @Thundercloud12 files: pkg/plugins/gateway/gateway_httproute_status_test.go, pkg/plugins/gateway/gateway_inflight_test.go, pkg/plugins/gateway/gateway_req_body_flow_test.go, pkg/plugins/gateway/gateway_req_headers_flow_test.go, pkg/plugins/gateway/gateway_routing_candidate_stage_test.go, pkg/plugins/gateway/gateway_routing_seeded_prefix_match_integration_test.go, pkg/plugins/gateway/gateway_routing_seeded_prefix_match_test.go, pkg/plugins/gateway/gateway_rsp_body_flow_test.go
- #3647 [Feat] Add RoleSet-aligned two-level candidate stage for PD routing (#3620) [kind/documentation, area/gateway, triage/accepted] (+2500/-62) by @pandacooming files: pkg/plugins/gateway/ENV_VARS.md, pkg/plugins/gateway/algorithms/candidates.go, pkg/plugins/gateway/algorithms/pd/pod_bucket.go, pkg/plugins/gateway/algorithms/pd/pod_bucket_test.go, pkg/plugins/gateway/algorithms/pd/prefill_scorer.go, pkg/plugins/gateway/algorithms/pd/router/candidate_stage.go, pkg/plugins/gateway/algorithms/pd/router/candidate_stage_test.go, pkg/plugins/gateway/algorithms/pd/router/router.go
- #3555 [Feat] Detect a gateway replica's stale discovery and export it as metrics [kind/documentation, area/testing, area/website] (+2165/-134) by @saylee21 files: cmd/plugins/main.go, cmd/plugins/main_test.go, docs/source/locale/zh_CN/LC_MESSAGES/production/gateway.po, docs/source/production/gateway.rst, pkg/cache/cache_discovery_check.go, pkg/cache/cache_discovery_check_test.go, pkg/cache/cache_init.go, pkg/cache/discovery/checker_consistency_test.go
- #3516 [Feat] Upgrade Envoy Gateway to v1.9.4 and Envoy to v1.39.6 [kind/documentation, area/gateway, triage/needs-information, triage/accepted, area/testing, area/website, area/cicd, area/installation] (+1684/-289) by @DsThakurRawat files: .github/workflows/envoy-contract-tests.yml, .github/workflows/installation-smoke-tests.yml, .github/workflows/installation-tests.yml, config/dependency/envoy-gateway/envoy_gateway_patch.yaml, config/dependency/envoy-gateway/kustomization.yaml, config/gateway/gateway-plugin/gateway-plugin.yaml, config/gateway/gateway.yaml, config/gateway/kustomizeconfig.yaml
- #3553 [Feat] Cache PodArray KeySet/ByKey and optimize prefix-cache FindCandidates to O(holders) (#3545) [area/gateway, triage/needs-information] (+1358/-62) by @pandacooming files: pkg/plugins/gateway/algorithms/candidates.go, pkg/plugins/gateway/algorithms/candidates_podlist_test.go, pkg/plugins/gateway/algorithms/fleet_routing_benchmark_test.go, pkg/plugins/gateway/algorithms/prefixcache/find_candidates_oracle_test.go, pkg/plugins/gateway/algorithms/prefixcache/router.go, pkg/plugins/gateway/algorithms/prefixcache/seeded_match.go, pkg/plugins/gateway/gateway.go, pkg/plugins/gateway/prefixcache_snapshot_benchmark_test.go
- #3495 [Feat] Block pods on upstream failure statuses in the gateway blacklist [kind/documentation, area/gateway, triage/accepted] (+1345/-60) by @varungup90 files: pkg/metrics/gateway_metrics.go, pkg/plugins/gateway/ENV_VARS.md, pkg/plugins/gateway/blacklist/README.md, pkg/plugins/gateway/blacklist/pod_blacklist.go, pkg/plugins/gateway/blacklist/pod_blacklist_metrics.go, pkg/plugins/gateway/blacklist/pod_probe_sweep.go, pkg/plugins/gateway/blacklist/pod_request_failure_test.go, pkg/plugins/gateway/gateway.go
- #3556 [Docs] Fix candidatesim K-only baseline, add K=16/32/64 & N=300 eval, and update gateway docs (#3188) [kind/documentation, area/gateway, triage/needs-information] (+1387/-5) by @pandacooming files: pkg/plugins/gateway/ENV_VARS.md, pkg/plugins/gateway/algorithms/candidatesim/RESULTS.md, pkg/plugins/gateway/algorithms/candidatesim/default_eval_test.go, pkg/plugins/gateway/algorithms/candidatesim/sim_test.go, pkg/plugins/gateway/algorithms/fleet_routing_benchmark_test.go, pkg/plugins/gateway/blacklist/README.md
- #3491 [Bug] Measure load-balance capacity per request so it does not follow traffic share [kind/documentation, area/gateway, triage/accepted, area/testing, area/website] (+841/-429) by @sh0116 files: docs/source/features/gateway-routing/gateway-plugins.rst, docs/source/features/model-serving/heterogeneous-gpu.rst, docs/source/locale/zh_CN/LC_MESSAGES/features/gateway-routing/gateway-plugins.po, docs/source/locale/zh_CN/LC_MESSAGES/features/model-serving/heterogeneous-gpu.po, observability/grafana/README.md, pkg/cache/cache_metrics.go, pkg/metrics/metrics.go, pkg/plugins/gateway/ENV_VARS.md


## vllm-project/bart-plugin (watch)

### Releases
- [v0.6.3](https://github.com/vllm-project/bart-plugin/releases/tag/v0.6.3) — 2026-11-09: v0.6.3
### Changes

Summary unavailable (null LLM). Source items:
- #30 Pack BART encoder inputs into one varlen forward (+ reject over-long inputs, cleanup) (+141/-184) by @LucasWilkinson files: README.md, tests/test_bart_processor.py, tests/test_model_inference.py, tests/test_model_initialization.py, vllm_bart_plugin/bart.py

### Highlights
- New release **v0.6.3** — v0.6.3

## vllm-project/ci-infra (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #909 [ci-selector] eval: switch labels to the lenient full-pipeline standard (+15212/-3759) by @khluu files: buildkite/ci_selector/eval/README.md, buildkite/ci_selector/eval/labels.json
- #884 runtime-shard: check on every build that no test dropped out of its shards (+3200/-29) by @Thangnguyenvn98 files: .github/workflows/pipeline-generator-tests.yml, buildkite/pipeline_generator/buildkite_step.py, buildkite/pipeline_generator/pipeline_generator.py, buildkite/pipeline_generator/pyproject.toml, buildkite/pipeline_generator/runtime_shard.py, buildkite/pipeline_generator/runtime_shard_coverage.py, buildkite/pipeline_generator/runtime_shard_plugin.py, buildkite/tests/pipeline_generator/test_aiter_nightly.py
- #895 [ci-selector] Route a CMakeLists.txt edit as the csrc sources it reaches (+1092/-2) by @khluu files: buildkite/ci_selector/DESIGN.md, buildkite/ci_selector/ci_selector/codemap/claim.py, buildkite/ci_selector/ci_selector/codemap/classify.py, buildkite/ci_selector/ci_selector/codemap/cmake_sources.py, buildkite/ci_selector/ci_selector/decide.py, buildkite/ci_selector/tests/test_cmake_sources.py
- #914 [ci-selector] Write CUDA kernel names at launch so recordings no longer need the exit footer (+851/-157) by @tahsintunan files: buildkite/ci_selector/recorders/kernrec/README.md, buildkite/ci_selector/recorders/kernrec/build.sh, buildkite/ci_selector/recorders/kernrec/cross-build.sh, buildkite/ci_selector/recorders/kernrec/kernel_table.py, buildkite/ci_selector/recorders/kernrec/kernrec.c, buildkite/ci_selector/recorders/kernrec/libkernrec.so, buildkite/ci_selector/recorders/kernrec/test-cuda.sh, buildkite/ci_selector/recorders/kernrec/test_cuda_callbacks.c
- A CUDA recording only counts as complete when its process writes the `# end` footer at normal exit. Many processes never get there: vLLM kills the engine process 5...
- #780 Give each infra failure its own exit code and retry it; retry the Git mirror lock timeout and PR-label lookups (+847/-76) by @Thangnguyenvn98 files: buildkite/pipeline_generator/amd.py, buildkite/pipeline_generator/buildkite_step.py, buildkite/pipeline_generator/utils_lib/git_utils.py, buildkite/tests/pipeline_generator/test_amd.py, buildkite/tests/pipeline_generator/test_fnrec.py, buildkite/tests/pipeline_generator/test_git_utils.py, buildkite/tests/pipeline_generator/test_l4_k8s.py, buildkite/tests/pipeline_generator/test_runtime_shard.py
- #933 [CI] CPU AMI: daily v7 AMI line for Elastic CI Stack v7 queues (+617/-20) by @Thangnguyenvn98 files: .buildkite/pipelines/rebuild-cpu-ami.yml, .github/workflows/pipeline-generator-tests.yml, buildkite/tests/test_cpu_ami_canary.py, buildkite/tests/test_cpu_ami_rollout.py, packer/agent/README.md, packer/agent/agent.pkr.hcl, packer/agent/install-agent.sh, packer/cpu/README.md
**Also lands #922** (isolated canary AMI builds): this branch is stacked on it and now targets `main`, so one squash merge carries bot...
- #898 [pipeline-generator] Start image builds in a step beside bootstrap (+547/-32) by @khluu files: buildkite/pipeline_generator/README.md, buildkite/pipeline_generator/main.py, buildkite/pipeline_generator/pipeline_generator.py, buildkite/tests/pipeline_generator/test_images_step.py
- #777 [CI][ROCm] Add AITER_NIGHTLY to Pipeline Generator [vllm-modelperf] (+514/-39) by @josh-schell-amd files: README.md, buildkite/ci_selector/DESIGN.md, buildkite/ci_selector/README.md, buildkite/ci_selector/tests/test_generator_contract.py, buildkite/pipeline_generator/README.md, buildkite/pipeline_generator/amd.py, buildkite/pipeline_generator/buildkite_step.py, buildkite/pipeline_generator/global_config.py
- #885 runtime-shard: let a pipeline config shard every eligible step by default (+498/-26) by @Thangnguyenvn98 files: buildkite/README.md, buildkite/pipeline_generator/buildkite_step.py, buildkite/pipeline_generator/global_config.py, buildkite/pipeline_generator/pipeline_generator.py, buildkite/pipeline_generator/runtime_shard.py, buildkite/pipeline_generator/step.py, buildkite/tests/pipeline_generator/test_global_config.py, buildkite/tests/pipeline_generator/test_runtime_shard.py
- #916 [ci-selector] Record the tables a run actually loaded, and stop a renamed step from cancelling selection (+445/-46) by @tahsintunan files: buildkite/ci_selector/ci_selector/coverage/kernels.py, buildkite/ci_selector/ci_selector/coverage/rules.py, buildkite/ci_selector/ci_selector/decide.py, buildkite/ci_selector/ci_selector/scripts/fetch_functions.py, buildkite/ci_selector/tests/coverage/test_kernels.py, buildkite/ci_selector/tests/coverage/test_publish_and_fetch.py, buildkite/ci_selector/tests/coverage/test_rowkeys_resolve.py, buildkite/ci_selector/tests/coverage/test_rules.py

### Highlights
- Breaking: #896 [ci-selector] kernrec: hand CUPTI to torch.profiler instead of breaking it

## vllm-project/compressed-tensors (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #1009 [Feature] Map and consolidate targets lists into exact regexes [ready] (+540/-27) by @GOavi101 files: src/compressed_tensors/compressors/model_compressors/model_compressor.py, src/compressed_tensors/quantization/quant_config.py, src/compressed_tensors/utils/__init__.py, src/compressed_tensors/utils/consolidate.py, tests/test_compressors/model_compressors/test_transformers_integration.py, tests/test_examples/test_compression_examples.py, tests/test_modeling/test_kvcache_structural_read.py, tests/test_quantization/lifecycle/test_apply.py
- #930 Utils Updates for Sequential Pipeline [ready] (+289/-19) by @Roderick-Wu files: src/compressed_tensors/offload/module.py, src/compressed_tensors/quantization/lifecycle/apply.py, src/compressed_tensors/transform/apply.py, src/compressed_tensors/transform/factory/base.py, tests/test_offload/test_subgraph_module.py, tests/test_quantization/lifecycle/test_apply.py, tests/test_quantization/lifecycle/test_enabled.py, tests/test_transform/factory/test_correctness.py
- #1007 fix: pin Hub checkpoint downloads with optional revision [ready] (+126/-6) by @gokay-ai files: src/compressed_tensors/entrypoints/convert/convert_checkpoint.py, src/compressed_tensors/utils/safetensors_load.py, tests/test_entrypoints/convert/test_convert_checkpoint.py, tests/test_utils/test_safetensors_load.py
- #1028 Detect renamed `cache` attention kwarg for KV cache quantization [ready] (+117/-10) by @kylesayrs files: src/compressed_tensors/modeling/__init__.py, src/compressed_tensors/modeling/cache_kwargs.py, src/compressed_tensors/modeling/kvcache.py, src/compressed_tensors/quantization/lifecycle/initialize.py, tests/test_modeling/test_cache_kwargs.py, tests/test_quantization/lifecycle/test_initialize.py
- #1002 [Bugfix] Avoid tensor ID reuse in disk cache filenames [ready] (+115/-6) by @soyr-redhat files: src/compressed_tensors/offload/__init__.py, src/compressed_tensors/offload/cache/disk.py, src/compressed_tensors/offload/cache/disk_utils.py, tests/test_offload/cache/test_disk.py, tests/test_offload/cache/test_disk_file_lifecycle.py
- #1016 [Bugfix] Detect MagnitudeExpertPruner expert layout from tensor names [ready] (+89/-27) by @dundysm files: src/compressed_tensors/entrypoints/convert/converters/magnitude_expert_pruner.py, tests/test_entrypoints/convert/converters/test_magnitude_expert_pruner.py
- #992 replace dist.broadcast_object_list [ready] (+85/-4) by @Roderick-Wu files: src/compressed_tensors/distributed/module_parallel.py
- #994 [Bugfix] Skip clamp bounds the input dtype cannot represent [ready] (+73/-2) by @gokay-ai files: src/compressed_tensors/quantization/quant_args.py, tests/test_quantization/test_quant_args.py
- #1020 [Bugfix] Pack the asymmetric zero point when compressing on meta [ready] (+52/-0) by @mahmoudzahran01 files: src/compressed_tensors/compressors/pack_quantized/base.py, tests/test_compressors/test_pack_quant.py
- #1003 Mistral Support for FP8BlockDequantizer  [ready] (+19/-17) by @Roderick-Wu files: src/compressed_tensors/entrypoints/convert/converters/fp8block_dequantizer.py
- #1008 [Quantization] Restrict int/float quantization [ready] (+21/-5) by @kylesayrs files: src/compressed_tensors/compressors/naive_quantized/base.py, tests/test_compressors/model_compressors/test_transformers_integration.py, tests/test_compressors/test_compress_decompress_module.py, tests/test_modeling/test_deepseekv3_kvcache_quant.py
* W8A8 goes to naive (to leverage cutlass)


## vllm-project/flash-attention (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #213 Sync Dao-AILab FlashAttention through 54b044c8 (+33942/-7102) by @MatthewBonanni files: .github/actions/gpu-test/action.yml, .github/workflows/_build.yml, .github/workflows/ci.yml, .github/workflows/publish.yml, AI/CLC_TRACE_DEBUG.md, AI/SPARSE_MLA_1CTA.md, AI/SPARSE_MLA_64H.md, AI/SPARSE_MLA_DPSUM_PRECISION.md
- #206 [Cute,Fwd,Sm90] Native FP8 (E4M3 Q/K/V) forward for Hopper (+1886/-121) by @jhaotingc files: flash_attn/cute/config.py, flash_attn/cute/flash_fwd.py, flash_attn/cute/flash_fwd_sm90.py, flash_attn/cute/interface.py, flash_attn/cute/softmax.py, flash_attn/cute/tile_scheduler.py, flash_attn/cute/utils.py, tests/cute/test_flash_attn.py
- #228 [Cute,Fwd,Sm90] Fix per-sequence causal on sliding-window (local) kernels (+270/-73) by @jobartlett files: flash_attn/cute/flash_fwd_sm90.py, tests/cute/test_flash_attn_dynamic_causal.py
- **C...
- #222 [Build] Disable append-KV kernels in FA2 too (follow-up to #107) (+16/-1) by @chatouis files: CMakeLists.txt, csrc/flash_attn/flash_api.cpp, csrc/flash_attn/src/flash_fwd_launch_template.h, csrc/flash_attn/src/static_switch.h
- #218 [Cute,Fwd,Sm90] Finish the FP8 QK-split scores before the PV passes (+8/-4) by @jhaotingc files: flash_attn/cute/flash_fwd_sm90.py
- #216 [Build] Compress fatbins with --compress-mode=size on CUDA >= 13 (+9/-0) by @mgoin files: CMakeLists.txt
- #208 Mark compatible with Python 3.14 (+1/-1) by @amarshall files: CMakeLists.txt
---


## vllm-project/guidellm (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #1564 Add users profile [priority-critical, feature] (+1549/-152) by @jaredoconnell files: README.md, docs/en/getting-started/benchmark.md, docs/en/guides/metrics.md, docs/en/guides/multiturn.md, src/guidellm/benchmark/__init__.py, src/guidellm/benchmark/entrypoints.py, src/guidellm/benchmark/profiles/__init__.py, src/guidellm/benchmark/profiles/concurrent.py
- #1182 feat: capture vLLM configuration with a one-shot collector [community contribution, feature] (+1018/-0) by @rudrakshkarpe files: docs/en/guides/collectors.md, src/guidellm/collectors/__init__.py, src/guidellm/collectors/vllm_server_info.py, src/guidellm/schemas/benchmark/__init__.py, src/guidellm/schemas/benchmark/collectors.py, tests/integration/collectors/__init__.py, tests/integration/collectors/test_vllm_server_info.py, tests/unit/collectors/test_vllm_server_info.py
- #1603 Update PR template (+933/-16) by @jaredoconnell files: .github/PULL_REQUEST_TEMPLATE.md, .github/workflows/pr-styling.yml, scripts/check_pr_description.py, scripts/pr_template.py, tests/unit/ci/__init__.py, tests/unit/ci/test_check_pr_description.py, tests/unit/ci/test_pr_template.py
- #1407 Add max_concurrent_sessions data option [internal, feature] (+764/-56) by @jaredoconnell files: docs/en/getting-started/benchmark.md, docs/en/guides/datasets.md, docs/en/guides/trace_replay.md, src/guidellm/data/deserializers/trace_common.py, src/guidellm/data/deserializers/trace_session_timing.py, src/guidellm/schemas/data/deserializers/trace_common.py, src/guidellm/schemas/data/deserializers/trace_weka.py, tests/unit/data/deserializers/test_trace_common.py
- #1293 Report worker loop lag as a scheduler metric [community contribution, feature] (+688/-4) by @QHarshil files: docs/en/guides/metrics.md, docs/en/guides/warnings.md, src/guidellm/backends/vllm_python/batch.py, src/guidellm/benchmark/schemas/metrics.py, src/guidellm/scheduler/loop_lag.py, src/guidellm/scheduler/schemas/backend.py, src/guidellm/scheduler/schemas/state.py, src/guidellm/scheduler/worker.py
- #1607 Documentation cleanup [documentation, cleanup] (+363/-251) by @dbutenhof files: docs/en/examples/index.md, docs/en/getting-started/analyze.md, docs/en/getting-started/benchmark.md, docs/en/getting-started/install.md, docs/en/getting-started/server.md, docs/en/guides/architecture.md, docs/en/guides/backends.md, docs/en/guides/datasets.md
- #1620 Add interactivity graphs to HTML and Plot outputs (+495/-22) by @jaredoconnell files: docs/en/guides/metrics.md, src/guidellm/benchmark/outputs/html.py, src/guidellm/benchmark/outputs/html_report/report.css, src/guidellm/benchmark/outputs/html_report/report.js, src/guidellm/benchmark/outputs/html_report/template.html, src/guidellm/benchmark/outputs/plot.py, src/guidellm/benchmark/schemas/metrics.py, src/guidellm/schemas/base/request_stats.py
- #1342 Add live status of prefetched requests (+447/-33) by @jaredoconnell files: src/guidellm/benchmark/benchmarker.py, src/guidellm/benchmark/progress.py, src/guidellm/scheduler/__init__.py, src/guidellm/scheduler/scheduler.py, tests/unit/benchmark/test_benchmarker.py, tests/unit/benchmark/test_progress.py, tests/unit/scheduler/test_scheduler.py
- #1622 Capture reasoning tokens and server response metrics in typed objects (+400/-10) by @sjmonson files: src/guidellm/backends/openai/request_handlers.py, src/guidellm/schemas/__init__.py, src/guidellm/schemas/base/__init__.py, src/guidellm/schemas/base/request.py, src/guidellm/schemas/base/request_stats.py, src/guidellm/schemas/base/response.py, src/guidellm/schemas/base/response_metrics.py, tests/unit/backends/openai/test_request_handlers.py
- #1458 feat(backends): allow loading the API key from a file (+276/-6) by @josericardo-fo files: docs/en/examples/kubernetes-openshift-job.md, docs/en/guides/backends.md, src/guidellm/schemas/backends/backend.py, src/guidellm/schemas/backends/openai_http.py, src/guidellm/schemas/backends/openai_websocket.py, tests/unit/backends/openai/test_http.py, tests/unit/backends/openai/test_realtime_ws.py
- #1526 docs: translate the development guide into Chinese (+278/-0) by @tangming1996 files: docs/zh/developer/developing.md
- Translate `DEVELOPING.md` into `docs/zh/developer/developing.md`, covering set...


## vllm-project/humming (watch)

### Releases
- [v0.1.20](https://github.com/vllm-project/humming/releases/tag/v0.1.20) — 2026-11-16: v0.1.20
### Changes

Summary unavailable (null LLM). Source items:
- #209 perf(cuda): support partial N/K tiles with minimal padding (+886/-132) by @jinzhen-lin files: docs/config.md, humming/config/config.py, humming/csrc/launcher/launcher.cpp, humming/csrc/launcher/tensor.h, humming/csrc/launcher/utils.h, humming/include/humming/epilogue/gmem_writer.cuh, humming/include/humming/kernel/humming.cuh, humming/include/humming/kernel/humming_umma.cuh
- #207 feat(weight): add packed weight type conversion (+659/-85) by @jinzhen-lin files: humming/include/humming/kernel/convert_weight.cuh, humming/include/humming/kernel/pack_weight.cuh, humming/kernel/convert_weight.py, humming/kernel/pack_weight.py, humming/kernel/unpack_weight.py, humming/layer.py, humming/ops/__init__.py, humming/ops/weight.py
- #206 perf(moe): improve SM103 MXFP4 x MXFP8 pipelines and heuristics (+262/-22) by @jinzhen-lin files: humming/config/config.py, humming/include/humming/epilogue/gmem_writer.cuh, humming/include/humming/kernel/humming_umma.cuh, humming/include/humming/memory/g2s_loader/loader_a.cuh, humming/include/humming/memory/g2s_loader/loader_as.cuh, humming/include/humming/memory/g2s_pipeline.cuh, humming/include/humming/scheduler.cuh, humming/include/humming/utils/context.cuh
- #221 perf(testing): speed up sampled tuning and isolate GPU tests (+234/-31) by @jinzhen-lin files: .buildkite/pipeline.yml, .buildkite/run-tests.sh, humming/config/mma.py, humming/include/humming/epilogue/gmem_writer.cuh, humming/include/humming/epilogue/pipeline.cuh, humming/include/humming/scheduler.cuh, humming/testing/tuning.py, tests/kernels/humming/test_special_paths.py
- #218 perf(tune): data-parallel decode tiles for dense W4A16 on SM80 (+248/-2) by @devanshi-code18 files: humming/tune/sm8x.py, tests/test_sm8x_heuristics.py
- #215 perf(kernel): overlap indexed MoE index fetch with weight load (+123/-71) by @Zhiy-Zhang files: humming/include/humming/kernel/humming.cuh, humming/include/humming/kernel/humming_ws.cuh, humming/include/humming/memory/g2s_pipeline.cuh, humming/include/humming/scheduler.cuh, tests/kernels/humming/test_moe.py
- #224 perf(ops): cut per-call host overhead in process_input and GEMM launches (+121/-51) by @Abhayrkhot files: humming/forward.py, humming/ops/input.py, humming/ops/launcher.py, humming/ops/utils.py
- #197 perf(process_input): use wider vectors on large SM90/SM100 grids (+145/-2) by @mgoin files: humming/tune/process_input.py, tests/test_process_input_tuning.py
- #226 fix(cuda): avoid ARM64 NVRTC bf16x2 arithmetic traps (+109/-34) by @jinzhen-lin files: humming/include/humming/arith/epilogue_arith.cuh, humming/include/humming/arith/mainloop_arith.cuh, humming/include/humming/datatype/dequant.cuh, humming/include/humming/datatype/dequant_single.cuh, humming/include/humming/epilogue/gmem_writer.cuh, humming/include/humming/epilogue/smem_reducer.cuh, humming/include/humming/utils/all.cuh, humming/include/humming/utils/ptx/arithmetic.cuh
- #193 fix(transform): stop fused shards and N padding from shrinking the E8M0 range (+133/-1) by @mgoin files: humming/transform.py, tests/kernels/humming/test_mxfp4.py
- #184 perf(jit): skip helpers for precompiled artifacts (+93/-2) by @Alex-ai-future files: humming/ops/utils.py, humming/utils/nvrtc.py, tests/test_jit_infrastructure.py
- #203 fix(transform): split non-power-of-two weight scale groups (+89/-1) by @mgoin files: humming/transform.py, tests/kernels/humming/test_scale.py

### Highlights
- New release **v0.1.20** — v0.1.20

## vllm-project/llm-compressor (watch)

### Releases
- [0.9.0.6](https://github.com/vllm-project/llm-compressor/releases/tag/0.9.0.6) — 2026-11-10: v0.9.0.6- [0.10.0.5](https://github.com/vllm-project/llm-compressor/releases/tag/0.10.0.5) — 2026-11-09: v0.10.0.5
### Changes

Summary unavailable (null LLM). Source items:
- #3477 [Research] iMat MxFP4a16 Ablations [documentation, ready] (+2710/-0) by @HDCharles files: examples/imatrix/MXFP4A16_IMATRIX_REPRODUCTION.md, examples/imatrix/run_mxfp4a16_imatrix_ablation.py
- #3437 [Feat] RAZOR Expert Sparsity [ready] (+1769/-26) by @kylesayrs files: docs/steps/choosing-algo.md, examples/expert_pruning/glm53_flash_example.py, examples/expert_pruning/glm53_flash_prune_from_report.py, examples/expert_pruning/qwen_example.py, examples/razor_expert_pruning/README.md, examples/razor_expert_pruning/glm53_flash_example.py, examples/razor_expert_pruning/glm53_flash_prune_from_report.py, examples/razor_expert_pruning/qwen3_example.py
- #3565 add skills and documentation [documentation, ready] (+1182/-1) by @AlanPonnachan files: .agents/skills/add-pytorch-model/SKILL.md, .agents/skills/add-pytorch-model/templates/test_pytorch_parity.py, .agents/skills/add-vllm-model/SKILL.md, .agents/skills/add-vllm-model/templates/test_vllm_parity.py, .agents/skills/shared_modeling.md, docs/.nav.yml, docs/developer-tutorials/add-custom-model.md, docs/developer-tutorials/add-moe-support.md
- #3493 [Pruning] Add HOPE expert pruning modifier [ready] (+1105/-7) by @kylesayrs files: docs/faq/faq.md, docs/guides/big_models_and_distributed/distributed_oneshot.md, docs/index.md, docs/steps/choosing-algo.md, setup.py, src/llmcompressor/modifiers/pruning/__init__.py, src/llmcompressor/modifiers/pruning/hope/__init__.py, src/llmcompressor/modifiers/pruning/hope/base.py
- #3483 [Pruning] Add AIMERExpertPruner for calibration-free expert pruning [enhancement, ready, moe] (+819/-22) by @rohan9446 files: docs/steps/choosing-algo.md, examples/aimer_expert_pruning/README.md, examples/aimer_expert_pruning/olmoe_aimer.py, src/llmcompressor/entrypoints/converter/__init__.py, src/llmcompressor/entrypoints/converter/aimer_expert_pruner.py, src/llmcompressor/entrypoints/converter/expert_pruner.py, tests/llmcompressor/entrypoints/converter/test_aimer_expert_pruner.py
- #3516 Add buildkite test scripts for 0.7.1 release [ready] (+305/-472) by @dhuangnm files: .buildkite/gpu-tests/gpu-tests-H100.yml, .buildkite/gpu-tests/scripts/run-tests.sh, .buildkite/gpu-tests/transformers-tests-H100.yml, .buildkite/pipeline.yml, .github/workflows/build-and-publish-release-images.yaml, .github/workflows/test-check-transformers.yaml, .github/workflows/test-check.yaml, Makefile
- #3506 Add buildkite testing for 0.9.0 release [ready] (+304/-428) by @dhuangnm files: .buildkite/gpu-tests/gpu-tests-H100.yml, .buildkite/gpu-tests/scripts/run-tests.sh, .buildkite/gpu-tests/transformers-tests-H100.yml, .buildkite/pipeline.yml, .github/workflows/build-and-publish-release-images.yaml, .github/workflows/test-check-transformers.yaml, .github/workflows/test-check.yaml, Makefile
- #3515 Add buildkite test scripts for 0.10.0 release [ready] (+303/-328) by @dhuangnm files: .buildkite/gpu-tests/gpu-tests-H100.yml, .buildkite/gpu-tests/scripts/run-tests.sh, .buildkite/gpu-tests/transformers-tests-H100.yml, .buildkite/pipeline.yml, .github/workflows/test-check-transformers.yaml, .github/workflows/test-check.yaml
- #3365 [GPTQ] Add token masking support for Hessian accumulation [enhancement, ready, gptq] (+459/-26) by @BeichenHuang files: examples/quantization_w4a16/llama3_example_with_masking.py, src/llmcompressor/args/dataset_arguments.py, src/llmcompressor/modifiers/gptq/base.py, src/llmcompressor/modifiers/gptq/helpers.py, src/llmcompressor/modifiers/transform/awq/base.py, src/llmcompressor/modifiers/utils/pytorch_helpers.py, tests/llmcompressor/modifiers/gptq/test_loss_mask.py, tests/llmcompressor/modifiers/utils/test_pytorch_helpers.py
- GPTQ can now restrict its Hessian to a subset of calibration tokens via the existing `use_loss_mask=True` / `loss_mask` plumbing f...
- #3543 [model_free_ptq] Add OverthinkPenalizer converter [ready] (+481/-1) by @kylesayrs files: overthink_tokens.json, src/llmcompressor/entrypoints/model_free/__init__.py, src/llmcompressor/entrypoints/model_free/overthink.py, tests/llmcompressor/entrypoints/model_free/test_overthink_penalizer.py
- #3474 [Tests] Restore REAP DDP diagnostics [ready] (+445/-25) by @HDCharles files: tests/llmcompressor/modifiers/pruning/reap/test_ddp.py

### Highlights
- New release **0.9.0.6** — v0.9.0.6
- New release **0.10.0.5** — v0.10.0.5

## vllm-project/perf-eval (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #104 Add GPQA-Diamond, AIME 2026 and RULER NIAH evals to MI355X workloads (+363/-11) by @josh-schell-amd files: .buildkite/generate_pipeline.py, CLAUDE.md, README.md, lib/parse_workload.py, lib/run_lm_eval.sh, lm_eval_tasks/aime26/aime26.yaml, lm_eval_tasks/aime26/utils.py, lm_eval_tasks/gpqa_diamond/gpqa_diamond.yaml
- #106 Add MiniMax-M3.1-Flash, Kimi-K3.1-Pro and Muse-Spark-Open MI355X workloads (+225/-11) by @josh-schell-amd files: README.md, lib/parse_workload.py, lib/run.sh, lib/run_lm_eval.sh, workloads/kimi_k3_1_pro_mi355x.yaml, workloads/minimax_m3_1_flash_mi355x.yaml, workloads/muse_spark_open_mi355x.yaml
- #107 [ROCm] Disable aiperf on `kimi_k3_mi355x` until aiperf supports Python 3.14 (+25/-24) by @afriedri-amd files: workloads/kimi_k3_mi355x.yaml
- #99 Keep the B200 HF cache on /raid, not /mnt/shared on the root disk (+30/-7) by @Thangnguyenvn98 files: .buildkite/generate_pipeline.py, .buildkite/test_generate_pipeline.py, README.md, lib/gpu_profiles.yaml
- #105 [ROCm] Back pinned host memory with GTT on `deepseek_v4_1_flash_mi355x` until migratable pinned memory is fixed (+4/-0) by @josh-schell-amd files: workloads/deepseek_v4_1_flash_mi355x.yaml


## vllm-project/production-stack (watch)

### Releases
- [vllm-stack-0.1.14](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.14) — 2026-11-07: vllm-stack-0.1.14
### Changes

Summary unavailable (null LLM). Source items:
- #1185 [Bugfix][Router] Upgrade aiohttp and vllm (0.33.0) to resolve router image CVEs (+30/-16) by @shernshiou files: .github/workflows/router-e2e-test.yml, pyproject.toml, requirements-test.txt, src/tests/perftest/fake-openai-server.py, src/vllm_router/experimental/semantic_cache/requirements.txt, src/vllm_router/requirements.txt
- #1134 [CI/Build] Stop k8s routing tests when the engine pods never become ready (+14/-2) by @theminjunchoi files: .github/workflows/router-e2e-test.yml, tests/e2e/run-k8s-routing-test.sh, tests/e2e/wait-for-pods.sh
- #1190 Bump chart version to 0.1.14 (+1/-1) by @ruizhang0101 files: helm/Chart.yaml
**BEFORE SUBMITTING, PLEASE READ THE CHECKLIST BELOW AND FILL IN THE DESCRIPTION ABOVE**
---
- [ ] Make sure the code changes pass the [pre-commi...

### Highlights
- New release **vllm-stack-0.1.14** — vllm-stack-0.1.14

## vllm-project/recipes (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #1272 Support native vLLM prefill context parallelism (PCP) in recipes (+1154/-127) by @SOMEONEUNSEEN files: .github/workflows/test-pcp.yml, CLAUDE.md, SCHEMA.md, package.json, scripts/test-dcp-selector.mjs, scripts/test-pcp-native-pd.mjs, scripts/test-pcp-native.mjs, scripts/test-presets.mjs
- #1284 Support shared-node PD presets and device selection on dedicated nodes (+1035/-179) by @SOMEONEUNSEEN files: SCHEMA.md, scripts/fixtures/ascend-pd.mjs, scripts/test-pcp-ascend-pd.mjs, scripts/test-pd-connectors.mjs, scripts/test-presets.mjs, scripts/test-render-parity.mjs, src/app/api/page.js, src/components/recipes/CommandBuilder.jsx
- #1226 Support Ascend distributed PD through generic PD pools (+914/-202) by @SOMEONEUNSEEN files: SCHEMA.md, scripts/fixtures/ascend-pd.mjs, scripts/test-pd-connectors.mjs, scripts/test-presets.mjs, scripts/test-render-parity.mjs, scripts/test-smg-pd.mjs, src/app/api/page.js, src/components/recipes/CommandBuilder.jsx
- #1141 [Apple Silicon] Integrate and register vLLM Metal recipes (+663/-111) by @WindChimeRan files: .readthedocs.yaml, CONTRIBUTING.md, README.md, SCHEMA.md, scripts/build-recipes-api.mjs, scripts/test-context.mjs, scripts/test-overlay.mjs, scripts/test-render-parity.mjs
- #1191 [Infra] Add IAXL KV offload on Intel Xeon hosts (+553/-55) by @Yogaraj-Alamenda files: CLAUDE.md, SCHEMA.md, package.json, scripts/build-recipes-api.mjs, scripts/test-kv-offload.mjs, src/components/recipes/CommandBuilder.jsx, src/lib/command-synthesis.js, src/lib/recipe-markdown.js
- #1219 Support opt-in JSON clients for pooling recipes (+556/-3) by @hz-wuqifan files: .github/workflows/test-client-commands.yml, .github/workflows/test-guide-html.yml, SCHEMA.md, package.json, scripts/test-client-commands.mjs, scripts/test-recipe-clients.mjs, src/components/recipes/CommandBuilder.jsx, src/lib/client-commands.js
- #1276 Render Ascend external-DP prefill context parallelism in recipes (+352/-58) by @SOMEONEUNSEEN files: SCHEMA.md, package.json, scripts/test-pcp-ascend-pd.mjs, src/components/recipes/CommandBuilder.jsx, src/lib/command-synthesis.js, src/lib/pd-decode-selection.js, src/lib/recipe-render.js
- #1225 Support ModelScope-hosted checkpoints (+307/-41) by @1195343015 files: CLAUDE.md, SCHEMA.md, package.json, public/platform-logos/modelscope.svg, scripts/build-recipes-api.mjs, scripts/test-checkpoint-link.mjs, scripts/test-model-hubs.mjs, scripts/test-pcp-native-pd.mjs
- #1223 Support shared PPU images, image-specific vLLM versions, and 810E multi-node networking (+267/-77) by @1195343015 files: CLAUDE.md, SCHEMA.md, package.json, scripts/test-env-passthrough.mjs, scripts/test-ppu-platform.mjs, scripts/test-render-parity.mjs, scripts/test-schema.mjs, src/components/recipes/CommandBuilder.jsx
- Enable PCCL for multi-node 810E deployments and pass `NCCL_IB_HCA` through from each host.
- Let 810E and M890 share a generation-level image and install configura...
- #1261 Mark what a recipe is on its card; omni recipes carry the vLLM-Omni ring (+277/-51) by @esmeetu files: src/app/[org]/[repo]/page.js, src/app/[org]/page.js, src/app/browse/page.js, src/components/icons/OmniMark.jsx, src/components/recipes/BrowseList.jsx, src/components/recipes/ModelSidebar.jsx, src/components/recipes/RecipeCardGrid.jsx, src/components/recipes/task-icons.js


## vllm-project/router (watch)

### Releases
- [v0.1.18](https://github.com/vllm-project/router/releases/tag/v0.1.18) — 2026-11-30: v0.1.18- [v0.1.17](https://github.com/vllm-project/router/releases/tag/v0.1.17) — 2026-11-04: v0.1.17
### Changes

Summary unavailable (null LLM). Source items:
- #493 feat(kv-aware): unify full and hybrid prefix reuse with engine hashes [enhancement, ready] (+26127/-16013) by @KaisennHu files: Cargo.lock, Cargo.toml, README.md, docs/backend/grpc.md, docs/cli_reference.md, docs/load_balancing/README.md, docs/load_balancing/http_completion_kv.md, docs/load_balancing/kv_aware.md
- **Outcome** — Make KV-aware routing work for ordinary full attention and hybrid attention through one index.
- **Main variable** — Prefix reuse accuracy...
- #460 feat: exact input-token facts for Program scheduling [enhancement, ready] (+5954/-347) by @LiangTengwen files: docs/cli_reference.md, docs/program_scheduling/program-scheduling.md, examples/render_count.rs, py_src/vllm_router/router.py, py_src/vllm_router/router_args.py, src/backend/convert.rs, src/backend/frontend.rs, src/backend/grpc.rs
- #615 Add PD disaggregated router policy performance cases [ready, CI/CD] (+3823/-730) by @yenuo26 files: .buildkite/README.md, .buildkite/ci_mirror_hardwares.yml, .buildkite/release-pipeline.yml, .buildkite/scripts/upload_pipeline.py, .buildkite/test-merge.yml, .buildkite/test-nightly.yml, .buildkite/test-ready.yml, docker/Dockerfile.ci
- #531 feat(kv-index): add source-scoped recovery state [enhancement, ready] (+2785/-234) by @Kkhhh-star files: docs/cli_reference.md, docs/load_balancing/http_completion_kv.md, py_src/vllm_router/router_args.py, src/config/types.rs, src/kv_index/discovery.rs, src/kv_index/indexer.rs, src/kv_index/mod.rs, src/kv_index/subscriber.rs
- #536 [Test] Cover scheduling policies under the PD aggregation deployment [ready, CI/CD] (+1682/-1219) by @yenuo26 files: conftest.py, tests/__init__.py, tests/python/conftest.py, tests/python/e2e/__init__.py, tests/python/e2e/conftest.py, tests/python/e2e/perf/grpc/stack_launcher.py, tests/python/e2e/perf/l1_encode/stack_launcher.py, tests/python/e2e/perf/router_policy/stack_launcher.py
- #519 feat(kv-aware): rank P/D decode by logical context tokens [enhancement, ready] (+2113/-363) by @KaisennHu files: docs/cli_reference.md, docs/load_balancing/README.md, py_src/vllm_router/router_args.py, src/backend/preprocess.rs, src/config/validation.rs, src/policies/kv_aware.rs, src/policies/mod.rs, src/routers/http/pd_kv_state.rs
- #477 [Test] add pd merge perf test case [ready, CI/CD] (+2182/-17) by @zhumingjue138 files: .buildkite/README.md, .buildkite/ci_mirror_hardwares.yml, .buildkite/test-nightly.yml, tests/python/e2e/perf/README.md, tests/python/e2e/perf/conftest.py, tests/python/e2e/perf/process.py, tests/python/e2e/perf/router_policy/README.md, tests/python/e2e/perf/router_policy/case_loader.py
- #481 [Test] add L1 prefix perf test case [nightly-test] (+1755/-396) by @zhumingjue138 files: .buildkite/README.md, .buildkite/ci_mirror_hardwares.yml, .buildkite/test-nightly.yml, benches/backend/bench_prefix_kvhit.py, tests/python/e2e/perf/README.md, tests/python/e2e/perf/binaries.py, tests/python/e2e/perf/grpc/README.md, tests/python/e2e/perf/grpc/case_loader.py
- #500 feat(pd): defer Decode selection to Prefill completion in sequential P/D dispatch [enhancement, ready] (+1879/-190) by @KaisennHu files: src/metrics.rs, src/policies/cache_aware.rs, src/policies/kv_aware.rs, src/policies/mod.rs, src/routers/http/pd_router.rs, src/routers/http/pd_types.rs, src/routers/http/vllm_pd_router.rs, tests/rust/common/mock_vllm_rs.rs
- #622 fix(kv-index): preserve recoverable replay state [bug, ready] (+1415/-357) by @KaisennHu files: src/kv_index/source/events/event_stream.rs, src/kv_index/source/events/live_event_buffer.rs, src/kv_index/source/events/mod.rs, src/kv_index/source/events/subscriber.rs, src/kv_index/source/events/subscriber_tests.rs, src/kv_index/source/events/transport.rs

### Highlights
- New release **v0.1.18** — v0.1.18
- New release **v0.1.17** — v0.1.17

