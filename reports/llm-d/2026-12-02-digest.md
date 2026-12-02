# llm-d digest — 2026-12-02

_Since 30d · generated 2026-12-02T10:16:55Z_

## TL;DR for this month

- Release llm-d/llm-d-inference-sim@v1.1.0-rc.1
- Release llm-d/llm-d-inference-sim@v1.1.0
- Release llm-d/llm-d-inference-sim@v1.2.0-rc1
- Release llm-d/llm-d-inference-sim@v1.2.0-rc.2
- Release llm-d/llm-d-inference-sim@v1.2.0

## llm-d/llm-d (core)


### docker

Summary unavailable (null LLM). Source items:
- #3070 build(cpu): use upstream vLLM CPU release images (+24/-622) by @xiaojun-zhang files: .github/filters/image-paths.yaml, .github/workflows/build-image.yaml, .github/workflows/ci-guides-check.yaml, .github/workflows/ci-pr-test.yaml, .github/workflows/ci-release.yaml, .github/workflows/nightly-build-image.yaml, .github/workflows/slash-test-nightly.yaml, .github/workflows/verify-release-images.yaml
- #2970 feat(omni-serving): Intel XPU vllm-omni text-to-video (+495/-29) by @sihancx files: .github/filters/image-paths.yaml, .github/workflows/build-image.yaml, .github/workflows/ci-verify-component-images.yaml, Makefile, docker/Dockerfile.xpu-omni, docker/common-versions, guides/omni-serving/README.md, guides/omni-serving/guide.yaml
- Wan2.1...

**First-time contributors:** sihancx, xiaojun-zhang
### guides

Summary unavailable (null LLM). Source items:
- #3079 feat(guides): add GKE Agent Substrate + llm-d stateful agent sandboxes guide [area/guides, area/docs, area/ci, area/router] (+2963/-1) by @achandrasekar files: .github/labeler.yml, docs/assets/agent-substrate.svg, docs/operations/README.md, docs/operations/integrations/README.md, docs/well-lit-paths/guides.yaml, guides/README.md, guides/agent-substrate/OWNERS, guides/agent-substrate/README.md
- #2613 feat(monitoring): add KV-cache index Grafana dashboard [lifecycle/stale] (+1921/-2) by @satyamg1620 files: docs/operations/observability/dashboards.md, docs/operations/observability/router-metrics.md, guides/precise-prefix-cache-routing/README.md, guides/recipes/observability/grafana/dashboards/llm-d-kv-cache-index.json
- #3021 feat(models): add Kimi-K3.1-Pro model guide for TPU 7x with SGLang (+1156/-2) by @syeda-anjum files: docs/well-lit-paths/guides.yaml, docs/well-lit-paths/models/README.md, guides/README.md, guides/models/README.md, guides/models/kimi-k3-1/README.md, guides/models/kimi-k3-1/guide.yaml, guides/models/kimi-k3-1/inference-perf.yaml, guides/models/kimi-k3-1/modelserver/tpu/sglang/kustomization.yaml
- #3006 docs: add ThunderAgent session admission guide [area/guides, area/docs, area/ci, area/benchmarking] (+1047/-0) by @zetxqx files: .github/labeler.yml, guides/README.md, guides/thunder-agent/OWNERS, guides/thunder-agent/README.md, guides/thunder-agent/benchmark-results/thunder-glm52-latency-and-queues.png, guides/thunder-agent/benchmark-results/thunder-glm52-pareto.png, guides/thunder-agent/benchmark-results/thunder-glm52-vs-concurrency.png, guides/thunder-agent/guide.yaml
- #3169 Uncached-concurrency guide: P/D ScaledObjects, guide.yaml, README [area/guides, area/docs, area/autoscaling] (+910/-0) by @lionelvillard files: guides/workload-autoscaling/keda-epp-uncached-concurrency/README.md, guides/workload-autoscaling/keda-epp-uncached-concurrency/guide.yaml, guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/base/decode-scaledobject.yaml, guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/base/kustomization.yaml, guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/base/prefill-scaledobject.yaml, guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/base/triggerauthentication.yaml, guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/k8s/kustomization.yaml, guides/workload-autoscaling/keda-epp-uncached-concurrency/pd-disaggregation/ocp/kustomization.yaml
- #3041 feat(fma-keda): add GKE overlays and nightly E2E lane for Fast Model Actuation + KEDA (+719/-38) by @RyanRosario files: .github/slack-channels.yaml, .github/workflows/consolidate-status-fast-model-actuation-keda-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-keda-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-keda-ibm-acc-gpu-vllm-x.yaml, .github/workflows/notify-slack-nightly.yaml, guides/fast-model-actuation/components/gke/kustomization.yaml, guides/fast-model-actuation/fast-model-actuation-keda/README.md, guides/fast-model-actuation/fast-model-actuation-keda/guide.yaml
- #2936 [Hardware support] add hygon HCU BW-1000 sglang support [area/guides, area/docs, area/infra, area/router, area/disaggregation] (+644/-22) by @archlitchi files: docs/getting-started/accelerators.md, docs/infrastructure/rdma/README.md, guides/optimized-baseline/README.md, guides/optimized-baseline/guide.yaml, guides/optimized-baseline/modelserver/hygon/sglang/base/kustomization.yaml, guides/optimized-baseline/modelserver/hygon/sglang/base/patch-sglang.yaml, guides/optimized-baseline/modelserver/hygon/sglang/kustomization.yaml, guides/pd-disaggregation/README.md
- #3070 build(cpu): use upstream vLLM CPU release images (+24/-622) by @xiaojun-zhang files: .github/filters/image-paths.yaml, .github/workflows/build-image.yaml, .github/workflows/ci-guides-check.yaml, .github/workflows/ci-pr-test.yaml, .github/workflows/ci-release.yaml, .github/workflows/nightly-build-image.yaml, .github/workflows/slash-test-nightly.yaml, .github/workflows/verify-release-images.yaml
- #3042 ci(workload-autoscaling): add nightly GKE E2E lane for KEDA + EPP (queue signal) (+625/-6) by @RyanRosario files: .github/slack-channels.yaml, .github/workflows/consolidate-status-workload-autoscaling-keda-epp-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-workload-autoscaling-keda-epp-gke-acc-gpu-vllm-x.yaml, .github/workflows/notify-slack-nightly.yaml, guides/workload-autoscaling/README.md, guides/workload-autoscaling/scripts/nightly-deploy-gke-keda-epp.sh, release/README.md, scripts/tests/test_keda_epp.py
- #3040 feat(fma): add GKE platform overlay and nightly E2E lane for Fast Model Actuation (+550/-20) by @RyanRosario files: .github/slack-channels.yaml, .github/workflows/consolidate-status-fast-model-actuation-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-ibm-acc-gpu-vllm-x.yaml, .github/workflows/notify-slack-nightly.yaml, guides/fast-model-actuation/README.md, guides/fast-model-actuation/components/gke/kustomization.yaml, guides/fast-model-actuation/guide.yaml
- **GKE Kustomiz...
- #2970 feat(omni-serving): Intel XPU vllm-omni text-to-video (+495/-29) by @sihancx files: .github/filters/image-paths.yaml, .github/workflows/build-image.yaml, .github/workflows/ci-verify-component-images.yaml, Makefile, docker/Dockerfile.xpu-omni, docker/common-versions, guides/omni-serving/README.md, guides/omni-serving/guide.yaml

**First-time contributors:** BenjaminBraunDev, Cindia-blue, Goguzgungor, KaveeshKhattar, RyanRosario, StevenSiahaann, TomCoded, YidaWeng, achandrasekar, aliceco01, andreyod, aniruddh-krovvidi, archlitchi, bsherifi, capri-xiyue, dannyward630, ducduong97hn, gingerXue, git-jxj, glenmessenger, immanuwell, jtechapps, k21993, larainema, lionelvillard, mamy-CS, pavanipenumalla, satyamg1620, saylee21, sheralskumar, sihancx, spped2000, sugix, weizhoublue, wguo7, xiaojun-zhang, yao531441, zdtsw, zetxqx
### helpers

Summary unavailable (null LLM). Source items:
- #2865 docs: warn about GKE-managed GAIE CRDs (+18/-2) by @amarrtech files: docs/infrastructure/gateway/install-crds.md, helpers/client-setup/README.md
- warn guide users that GKE restores its addon-managed `InferencePool` CRD after an upstream apply
- add an exact `kubectl` command that reports both the CRD owner and ...

**First-time contributors:** amarrtech
### patches

Summary unavailable (null LLM). Source items:
- #3053 fix(images): update Pillow and cache Cargo for SGLang XPU [area/docker] (+15/-5) by @jperezdealgaba files: patches/sglang_xpu_source_pins.patch
- Require Pillow 13.0.0 or later in SGLang XPU to pick up fixes including CVE-2026-112398.
- Keep Cargo registry and Git downloads in BuildKit cache mounts so t...

**First-time contributors:** jperezdealgaba
### release

Summary unavailable (null LLM). Source items:
- #3041 feat(fma-keda): add GKE overlays and nightly E2E lane for Fast Model Actuation + KEDA (+719/-38) by @RyanRosario files: .github/slack-channels.yaml, .github/workflows/consolidate-status-fast-model-actuation-keda-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-keda-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-keda-ibm-acc-gpu-vllm-x.yaml, .github/workflows/notify-slack-nightly.yaml, guides/fast-model-actuation/components/gke/kustomization.yaml, guides/fast-model-actuation/fast-model-actuation-keda/README.md, guides/fast-model-actuation/fast-model-actuation-keda/guide.yaml
- #3070 build(cpu): use upstream vLLM CPU release images (+24/-622) by @xiaojun-zhang files: .github/filters/image-paths.yaml, .github/workflows/build-image.yaml, .github/workflows/ci-guides-check.yaml, .github/workflows/ci-pr-test.yaml, .github/workflows/ci-release.yaml, .github/workflows/nightly-build-image.yaml, .github/workflows/slash-test-nightly.yaml, .github/workflows/verify-release-images.yaml
- #3042 ci(workload-autoscaling): add nightly GKE E2E lane for KEDA + EPP (queue signal) (+625/-6) by @RyanRosario files: .github/slack-channels.yaml, .github/workflows/consolidate-status-workload-autoscaling-keda-epp-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-workload-autoscaling-keda-epp-gke-acc-gpu-vllm-x.yaml, .github/workflows/notify-slack-nightly.yaml, guides/workload-autoscaling/README.md, guides/workload-autoscaling/scripts/nightly-deploy-gke-keda-epp.sh, release/README.md, scripts/tests/test_keda_epp.py
- #3040 feat(fma): add GKE platform overlay and nightly E2E lane for Fast Model Actuation (+550/-20) by @RyanRosario files: .github/slack-channels.yaml, .github/workflows/consolidate-status-fast-model-actuation-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-gke-acc-gpu-vllm-x.yaml, .github/workflows/nightly-e2e-fast-model-actuation-ibm-acc-gpu-vllm-x.yaml, .github/workflows/notify-slack-nightly.yaml, guides/fast-model-actuation/README.md, guides/fast-model-actuation/components/gke/kustomization.yaml, guides/fast-model-actuation/guide.yaml
- **GKE Kustomiz...
- #3157 guides/agentic-api: update to v0.10.0 and add SGLang support [re-approve, area/guides, area/docs, area/ci, area/agentic] (+294/-40) by @jtechapps files: .github/slack-channels.yaml, .github/workflows/consolidate-status-agentic-api-gke-acc-gpu-sglang-x.yaml, .github/workflows/nightly-e2e-agentic-api-gke-acc-gpu-sglang-x.yaml, .github/workflows/notify-slack-nightly.yaml, guides/README.md, guides/agentic-api/README.md, guides/agentic-api/guide.yaml, guides/agentic-api/manifests/base/agentic-api.yaml
- Bump `vllm/agentic-api` image in `guides/agentic-api/manifests/base/agentic-api.yaml` from `v0.9.0` to `v0.10.0` (https://github.com/vllm-project/agentic-api/relea...
- #3164 fix(ci): format release matrix tables for markdownlint MD060 [area/ci, approved] (+123/-29) by @ahg-g files: release/README.md, scripts/matrix_common.py, scripts/sync-nightly-matrix.py, scripts/sync-release-matrix.py, scripts/tests/test_matrix_table_format.py

**First-time contributors:** RyanRosario, ahg-g, jtechapps, xiaojun-zhang


## llm-d-incubation/kv-cache-evictor (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #2 chore: add project files (+332/-0) by @zdtsw files: .gitattributes, .gitignore, CODE_OF_CONDUCT.md, CONTRIBUTING.md, DCO, LICENSE, OWNERS, SECURITY.md
- add project files
- set up init OWNER files
- #4 Bump Go to 1.27.3 + deps (+8/-8) by @zdtsw files: filesystem/Dockerfile, filesystem/go.mod, filesystem/go.sum


## llm-d-incubation/llm-d-demos (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #1 Initialize multi-demo catalog framework and add agentic-serving-fleet demo (+29650/-0) by @seanhorgan files: .agents/skills/add-new-demo/SKILL.md, .agents/skills/validate-demos/SKILL.md, .github/CODEOWNERS, .github/PULL_REQUEST_TEMPLATE.md, .github/workflows/ci.yaml, .gitignore, AGENTS.md, CLAUDE.md


## llm-d-incubation/llm-d-fast-model-actuation (watch)

### Releases
- [v0.8.0](https://github.com/llm-d-incubation/llm-d-fast-model-actuation/releases/tag/v0.8.0) — 2026-11-03: v0.8.0
### Changes

Summary unavailable (null LLM). Source items:
- #826 Remove obsolete demo scripts [ready-for-ai-review] (+4/-935) by @MikeSpreitzer files: test/e2e/demo-fma-hpa/demo-fma-hpa-cleanup.sh, test/e2e/demo-fma-hpa/demo-fma-hpa-loadgen.sh, test/e2e/demo-fma-hpa/demo-fma-hpa-monitor.sh, test/e2e/demo-fma-hpa/demo-fma-hpa-ocp.sh, test/e2e/demo-fma-hpa/tombstone.md
- #836 Behavioralize populator testing [ready-for-ai-review] (+537/-259) by @MikeSpreitzer files: go.mod, go.sum, pkg/controller/generic/knows-processed-sync.go, pkg/controller/generic/queue-work.go, pkg/controller/launcher-populator/digest-updater.go, pkg/controller/launcher-populator/helpers.go, pkg/controller/launcher-populator/helpers_test.go, pkg/controller/launcher-populator/node-matcher_test.go
- #835 Require launcher inference port pools [ready-for-ai-review] (+124/-279) by @waltforme files: api/fma/v1alpha1/inferenceserverconfig_types.go, api/fma/v1alpha1/launcherconfig_types.go, config/crd/fma.llm-d.ai_inferenceserverconfigs.yaml, config/crd/fma.llm-d.ai_launcherconfigs.yaml, config/crds.yaml, docs/dual-pods.md, pkg/controller/dual-pods/inference-server.go, pkg/generated/applyconfiguration/fma/v1alpha1/modelserverconfig.go
- #830 Add optional Warnings to API objects [ready-for-ai-review] (+105/-1) by @MikeSpreitzer files: api/fma/v1alpha1/inferenceserverconfig_types.go, api/fma/v1alpha1/launcherconfig_types.go, api/fma/v1alpha1/launcherpopulationpolicy_types.go, api/fma/v1alpha1/zz_generated.deepcopy.go, config/crd/fma.llm-d.ai_inferenceserverconfigs.yaml, config/crd/fma.llm-d.ai_launcherconfigs.yaml, config/crd/fma.llm-d.ai_launcherpopulationpolicies.yaml, config/crds.yaml
- #838 Document deletion of launchers due to missing LauncherConfig [ready-for-ai-review] (+54/-38) by @MikeSpreitzer files: api/fma/v1alpha1/launcherpopulationpolicy_types.go, config/crd/fma.llm-d.ai_launcherpopulationpolicies.yaml, config/crds.yaml, docs/dual-pods.md
- #843 docs: restore the FMA benchmark entry point (+45/-43) by @git-jxj files: inference_server/benchmark/benchmark.md
- #828 test(metrics): isolate launcher creation samples [ready-for-ai-review] (+41/-29) by @delavet files: pkg/controller/launcher-populator/helpers_test.go
- #851 Upgrade vllm from 0.26.0 to 0.31.0 [ready-for-ai-review] (+39/-30) by @MikeSpreitzer files: Makefile, cmd/requester/README.md, dockerfiles/Dockerfile.launcher.benchmark, dockerfiles/Dockerfile.launcher.cpu, docs/dual-pods.md, docs/e2e-recipe.md, docs/upstream-versions.md, inference_server/benchmark/deploy/server-request-caching-pvc.yaml
- #819 ci: add shellcheck pre-commit hook and fix findings [sentinel-alert, ready-for-human-review] (+44/-19) by @rubambiza files: .pre-commit-config.yaml, hack/verify-idl-consumption.sh, inference_server/benchmark/setup_kind_resources.sh, test/e2e/deploy-wva-stack.sh, test/e2e/run-launcher-based.sh, test/e2e/run.sh, test/e2e/test-cases.sh, test/e2e/validate.sh
- #844 Update docs/dual-pods.md for current TCP proxy status (+42/-14) by @MikeSpreitzer files: docs/dual-pods.md
- #841 fix(grafana): sort histogram bucket bounds [ready-for-ai-review] (+20/-20) by @delavet files: config/grafana/dashboards/fma-operations.json
- #821 fix(grafana): show bucket bounds across selected range (+15/-15) by @delavet files: config/grafana/dashboards/fma-operations.json

### Highlights
- New release **v0.8.0** — v0.8.0

## llm-d-incubation/llm-d-lens (watch)

### Releases
- [v0.1.1](https://github.com/llm-d-incubation/llm-d-lens/releases/tag/v0.1.1) — 2026-11-27: v0.1.1
### Changes

Summary unavailable (null LLM). Source items:
- #161 feat(simulation): add live/post-run telemetry, forensics, and HTML reports (+194011/-3639) by @joshuayao files: .reuse/catalog.json, apps/backend/pyproject.toml, apps/backend/src/llm_d_lens/ai_providers/client.py, apps/backend/src/llm_d_lens/api/main.py, apps/backend/src/llm_d_lens/api/web.py, apps/backend/src/llm_d_lens/assistant_tools/definitions.json, apps/backend/src/llm_d_lens/auth/casbin_adapter.py, apps/backend/src/llm_d_lens/auth/context.py
- #140 feat(legacy engine): Support non-admin cluster onboarding, operations, and custom vLLM images (+109174/-5891) by @joshuayao files: .reuse/catalog.json, .reuse/map.md, apps/backend/src/llm_d_lens/agentic/configuration.py, apps/backend/src/llm_d_lens/agentic/models.py, apps/backend/src/llm_d_lens/agentic/router.py, apps/backend/src/llm_d_lens/agentic/service.py, apps/backend/src/llm_d_lens/agentic/source_plan.py, apps/backend/src/llm_d_lens/auth/access.py
- Add cluster permission preflight, guarded plan execution, and Orchestr...
- #94 feat(agentic): add SQL-backed multi-source deployment planning (+21487/-789) by @VincyZhang files: CONTRIBUTING.md, apps/backend/src/llm_d_lens/agentic/benchmark_evidence.py, apps/backend/src/llm_d_lens/agentic/configuration.py, apps/backend/src/llm_d_lens/agentic/diagnostic_projection.py, apps/backend/src/llm_d_lens/agentic/facts.py, apps/backend/src/llm_d_lens/agentic/generator.py, apps/backend/src/llm_d_lens/agentic/historical_candidate_seeds.py, apps/backend/src/llm_d_lens/agentic/models.py
- Add SQL-backed experiment evidence for Agentic Deploy, combining authorized internal history with approved public Prism benchmark records. Include structured bench...
- #129 Make deployment planning highly configurable (+20459/-1503) by @WenjiaoYue files: apps/backend/pyproject.toml, apps/backend/src/llm_d_lens/agentic/benchmark_context.py, apps/backend/src/llm_d_lens/agentic/benchmark_evidence.py, apps/backend/src/llm_d_lens/agentic/configuration.py, apps/backend/src/llm_d_lens/agentic/facts.py, apps/backend/src/llm_d_lens/agentic/models.py, apps/backend/src/llm_d_lens/agentic/optimization.py, apps/backend/src/llm_d_lens/agentic/performance_evidence.py
- #145 feat(mcp): add the agent task MCP server, with the Lens support it needs (+18364/-246) by @yao531441 files: .agents/skills/auth/SKILL.md, .agents/skills/backend/SKILL.md, .gitignore, .reuse/catalog.json, .reuse/map.md, AGENTS.md, apps/backend/pyproject.toml, apps/backend/src/llm_d_lens/agentic/generator.py
- #157 fix(evaluation): support non-admin clusters across Guide planning and Evaluation Design Configuration (+10570/-528) by @joshuayao files: apps/backend/src/llm_d_lens/deploy/capabilities.py, apps/backend/src/llm_d_lens/deploy/guide_planning.py, apps/backend/src/llm_d_lens/deploy/guide_sources.py, apps/backend/src/llm_d_lens/deploy/orphans.py, apps/backend/src/llm_d_lens/deploy/providers/configuration_manifest.py, apps/backend/src/llm_d_lens/deploy/providers/deployment_bundle.py, apps/backend/src/llm_d_lens/deploy/providers/helm_kustomize.py, apps/backend/src/llm_d_lens/deploy/providers/optimized_baseline.py
- #107 Add llmd, a namespace-scoped CLI that plans, stands up and rolls out llm-d guides (+9889/-2) by @mengmeiye files: apps/lens/README.md, apps/lens/lens/catalog.py, apps/lens/lens/cli.py, apps/lens/lens/commands/__init__.py, apps/lens/lens/commands/importing.py, apps/lens/lens/commands/plan.py, apps/lens/lens/commands/render.py, apps/lens/lens/commands/rollouts.py
- #171 fix(cluster): add static taint tolerations, node-pressure preflight gate, and overview visibility (+6971/-233) by @joshuayao files: apps/backend/src/llm_d_lens/cluster/execution.py, apps/backend/src/llm_d_lens/cluster/images.py, apps/backend/src/llm_d_lens/cluster/models.py, apps/backend/src/llm_d_lens/cluster/operations.py, apps/backend/src/llm_d_lens/cluster/remediation.py, apps/backend/src/llm_d_lens/cluster/service.py, apps/backend/src/llm_d_lens/deploy/guide_planning.py, apps/backend/src/llm_d_lens/deploy/guide_sources.py
- #133 Enable DisaggregatedSet and Slice deployment and evaluation (+6378/-160) by @WenjiaoYue files: apps/backend/pyproject.toml, apps/backend/src/llm_d_lens/auth/routes.py, apps/backend/src/llm_d_lens/configuration/disaggregated_set.py, apps/backend/src/llm_d_lens/configuration/guide_settings.py, apps/backend/src/llm_d_lens/configuration/manifest_facts.py, apps/backend/src/llm_d_lens/configuration/models.py, apps/backend/src/llm_d_lens/configuration/router.py, apps/backend/src/llm_d_lens/configuration/router_compatibility.py
- #144 Enhance deployment optimization, model catalog, and evaluation workflows (+4892/-847) by @WenjiaoYue files: apps/backend/src/llm_d_lens/agentic/service.py, apps/backend/src/llm_d_lens/agentic/source_plan.py, apps/backend/src/llm_d_lens/api/main.py, apps/backend/src/llm_d_lens/auth/permissions.py, apps/backend/src/llm_d_lens/auth/routes.py, apps/backend/src/llm_d_lens/cluster/execution.py, apps/backend/src/llm_d_lens/configuration/guide_composition.py, apps/backend/src/llm_d_lens/configuration/service.py

### Highlights
- New release **v0.1.1** — v0.1.1

## llm-d-incubation/llm-d-modelservice (watch)

### Releases
- [llm-d-modelservice-v0.5.8](https://github.com/llm-d-incubation/llm-d-modelservice/releases/tag/llm-d-modelservice-v0.5.8) — 2026-12-02: llm-d-modelservice-v0.5.8- [llm-d-modelservice-v0.5.7](https://github.com/llm-d-incubation/llm-d-modelservice/releases/tag/llm-d-modelservice-v0.5.7) — 2026-11-30: llm-d-modelservice-v0.5.7- [llm-d-modelservice-v0.5.6](https://github.com/llm-d-incubation/llm-d-modelservice/releases/tag/llm-d-modelservice-v0.5.6) — 2026-11-25: llm-d-modelservice-v0.5.6- [llm-d-modelservice-v0.5.5](https://github.com/llm-d-incubation/llm-d-modelservice/releases/tag/llm-d-modelservice-v0.5.5) — 2026-11-23: llm-d-modelservice-v0.5.5- [llm-d-modelservice-v0.5.4](https://github.com/llm-d-incubation/llm-d-modelservice/releases/tag/llm-d-modelservice-v0.5.4) — 2026-11-23: llm-d-modelservice-v0.5.4- [llm-d-modelservice-v0.5.3](https://github.com/llm-d-incubation/llm-d-modelservice/releases/tag/llm-d-modelservice-v0.5.3) — 2026-11-23: llm-d-modelservice-v0.5.3
### Changes

Summary unavailable (null LLM). Source items:
- #285 chore: pin Kubernetes schema refs to v1.37.2 (+503/-503) by @louisphilippe-huberdeau-yasp files: charts/llm-d-modelservice/Chart.yaml, charts/llm-d-modelservice/values.schema.json, charts/llm-d-modelservice/values.schema.tmpl.json, charts/llm-d-modelservice/values.yaml, examples/output-cpu.yaml, examples/output-dra.yaml, examples/output-epd.yaml, examples/output-gaudi.yaml
- #282 feat: support oci:// model artifacts (+303/-48) by @louisphilippe-huberdeau-yasp files: README.md, charts/llm-d-modelservice/Chart.yaml, charts/llm-d-modelservice/templates/_helpers.tpl, charts/llm-d-modelservice/values.schema.json, charts/llm-d-modelservice/values.schema.tmpl.json, charts/llm-d-modelservice/values.yaml, examples/output-cpu.yaml, examples/output-dra.yaml
- #281 feat: add AWS Neuron accelerator support (+235/-47) by @louisphilippe-huberdeau-yasp files: charts/llm-d-modelservice/Chart.yaml, charts/llm-d-modelservice/values.schema.json, charts/llm-d-modelservice/values.schema.tmpl.json, charts/llm-d-modelservice/values.yaml, examples/output-cpu.yaml, examples/output-dra.yaml, examples/output-epd.yaml, examples/output-gaudi.yaml
- #274 fix(hack): preserve v prefix when bumping major chart versions (+116/-46) by @bojiang-li files: .github/workflows/test-version.yaml, Makefile, charts/llm-d-modelservice/Chart.yaml, examples/output-cpu.yaml, examples/output-dra.yaml, examples/output-epd.yaml, examples/output-gaudi.yaml, examples/output-heterogeneous-pd.yaml
- #272 fix(chart): omit deployment replicas when autoscaling is enabled (+106/-44) by @bojiang-li files: .github/workflows/lint-charts.yaml, Makefile, charts/llm-d-modelservice/Chart.yaml, charts/llm-d-modelservice/templates/decode-deployment.yaml, charts/llm-d-modelservice/templates/decode-requester-replicaset.yaml, charts/llm-d-modelservice/templates/encode-deployment.yaml, charts/llm-d-modelservice/templates/prefill-deployment.yaml, examples/output-cpu.yaml
- #286 fix(chart): honor the PVC Hugging Face cache mount path (+51/-50) by @git-jxj files: charts/llm-d-modelservice/Chart.yaml, charts/llm-d-modelservice/templates/_helpers.tpl, examples/output-cpu.yaml, examples/output-dra.yaml, examples/output-epd.yaml, examples/output-gaudi.yaml, examples/output-heterogeneous-pd.yaml, examples/output-neuron.yaml
- #273 fix(hack): propagate Helm failures during example generation (+44/-1) by @bojiang-li files: .github/workflows/test-generate.yaml, Makefile, hack/generate-example-output.sh, hack/tests/test-generate-example-output.sh
- #287 deps(actions): bump helm/kind-action from 1.15.0 to 1.15.2 [dependencies, release-note-none] (+1/-1) by @dependabot files: .github/workflows/lint-charts.yaml
- #283 deps(actions): bump helm/chart-releaser-action from 1.7.0 to 1.9.0 [dependencies, release-note-none] (+1/-1) by @dependabot files: .github/workflows/helm-release.yaml
- #278 deps(actions): bump actions/setup-python from 6.2.0 to 7.1.0 [dependencies, release-note-none, lifecycle/rotten] (+1/-1) by @dependabot files: .github/workflows/pre-commit.yaml

### Highlights
- New release **llm-d-modelservice-v0.5.8** — llm-d-modelservice-v0.5.8
- New release **llm-d-modelservice-v0.5.7** — llm-d-modelservice-v0.5.7
- New release **llm-d-modelservice-v0.5.6** — llm-d-modelservice-v0.5.6
- New release **llm-d-modelservice-v0.5.5** — llm-d-modelservice-v0.5.5
- New release **llm-d-modelservice-v0.5.4** — llm-d-modelservice-v0.5.4
- New release **llm-d-modelservice-v0.5.3** — llm-d-modelservice-v0.5.3

## llm-d-incubation/llm-d-perf-simulator (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #6 Point the page at blis-substrate and add the KubeCon talks (+73/-39) by @jgchn files: README.md, index.html
- #7 Point the page at inference-sim's substrate and engine directories (+23/-16) by @jgchn files: README.md, index.html
- #5 Fix broken probabilistic-admitter link (+1/-1) by @susiejojo files: index.html


## llm-d-incubation/llm-d-planner (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #355 refactor: consolidate slo_templates.json into usecase_slo_workload.json (+514/-824) by @anfredette files: CLAUDE.md, docs/ARCHITECTURE.md, docs/DEVELOPER_GUIDE.md, docs/PROGRAMMATIC_API_USER_GUIDE.md, docs/Recommendation Flow.md, docs/TESTING.md, docs/refactor-recommendation-api.md, docs/simplified-architecture-diagram.md
- #382 docs: add repository guidance for coding agents (+583/-0) by @anfredette files: AGENTS.md
- #372 fix: retry failed UI reference-data fetches (+279/-78) by @git-jxj files: docs/DEVELOPER_GUIDE.md, tests/unit/test_ui_api_client.py, ui/api_client.py
- #361 fix: avoid duplicate Model Catalog from ConfigFinder (+61/-9) by @tarilabs files: src/planner/recommendation/config_finder.py, src/planner/shared/utils/gpu_normalizer.py, tests/unit/test_config_finder_cluster_gpus.py, tests/unit/test_planner_facade.py
- #357 fix local library Planner usage return stats (+57/-4) by @tarilabs files: src/planner/planner.py, tests/unit/test_planner_facade.py, ui/pages/2_GPU_Recommender.py
- #369 chore(deps): bump the all-dependencies group across 1 directory with 3 updates [dependencies, python] (+3/-3) by @dependabot files: simulator/requirements.txt
- #365 chore(deps): bump the all-dependencies group across 1 directory with 2 updates [dependencies, python] (+2/-2) by @dependabot files: ui/requirements.txt
- #383 chore(deps): bump fastapi from 0.163.0 to 0.163.1 in the all-dependencies group across 1 directory [dependencies, python] (+1/-1) by @dependabot files: simulator/requirements.txt
- #378 chore(deps): bump python from 3.14-slim to 3.15-slim in /simulator in the docker-images group across 1 directory [dependencies, docker] (+1/-1) by @dependabot files: simulator/Dockerfile
- #377 chore(deps): bump python from 3.14-slim to 3.15-slim in /ui in the docker-images group across 1 directory [dependencies, docker] (+1/-1) by @dependabot files: ui/Dockerfile
- #376 chore(deps): bump python from 3.14-slim to 3.15-slim in the docker-images group across 1 directory [dependencies, docker] (+1/-1) by @dependabot files: Dockerfile
- #358 chore(deps): update plotly requirement from >=6.9.0 to >=7.1.0 in /ui [dependencies, python] (+1/-1) by @dependabot files: ui/requirements.txt


## llm-d-incubation/llm-d-resiliency-operator (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #121 Fault injection testing infrastructure (+987/-4) by @rachelt44 files: docs/fault-injection-test-plan.md, hack/e2e/README.md, hack/e2e/iro.yaml, hack/e2e/lws.yaml, internal/engine/vllm/flow_test.go
- #86 deps(go): bump the kubernetes group with 2 updates (+6/-6) by @dependabot files: go.mod, go.sum
- #123 deps(go): bump k8s.io/apimachinery from 0.35.10 to 0.35.11 in the kubernetes group (+3/-3) by @dependabot files: go.mod, go.sum
- #122 deps(docker): bump golang from 1.26 to 1.27 (+1/-1) by @dependabot files: Dockerfile
- #84 fix(ci): let the unstale workflow remove labels from PRs (+1/-0) by @sugix files: .github/workflows/unstale.yaml


## llm-d-incubation/llm-d-rl (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #48 Add swe_rebench workload: agentic multi-turn RL training via verl and uni-agent (+737/-0) by @andreyod files: quickstart/benchmarks/verl/workloads/swe_rebench/README.md, quickstart/benchmarks/verl/workloads/swe_rebench/epp-config-session-affinity.yaml, quickstart/benchmarks/verl/workloads/swe_rebench/prepare_env.sh, quickstart/benchmarks/verl/workloads/swe_rebench/runtime_env.yaml, quickstart/benchmarks/verl/workloads/swe_rebench/runtime_env_reqlog.yaml, quickstart/benchmarks/verl/workloads/swe_rebench/task_config_react.yaml, quickstart/benchmarks/verl/workloads/swe_rebench/train_swe_rebench.sh, quickstart/benchmarks/verl/workloads/swe_rebench/uni_agent_overlay/uni_agent/framework/llmd_bridge.py
- #49 SkyRL integration with llm-d (+459/-4) by @andreyod files: integrations/skyrl/README.md, integrations/skyrl/environments.env, quickstart/benchmarks/skyrl/run_test.sh, quickstart/benchmarks/skyrl/workloads/gsm8k/task.env, quickstart/kuberay/deploy.sh, quickstart/kuberay/frameworks.env, quickstart/kuberay/provision/skyrl.sh, quickstart/kuberay/ray-cluster.single-pod.yaml.tmpl
- #46 fix vime/slime scripts (+93/-49) by @NaomiEisen files: quickstart/benchmarks/scripts/run_on_head.sh, quickstart/benchmarks/slime/configmap-files.txt, quickstart/benchmarks/slime/run_test.sh, quickstart/benchmarks/vime/configmap-files.txt, quickstart/benchmarks/vime/run_test.sh, quickstart/kuberay/README.md, quickstart/kuberay/deploy.sh, quickstart/kuberay/frameworks.env


## llm-d-incubation/llm-d-rl-time-slicing (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #186 fix(snapshot-agent): timeout cuda-checkpoint sudo commands (+43/-0) by @cestercian files: pkg/snapshot-agent/backends/cuda-checkpoint.go, pkg/snapshot-agent/backends/cuda_checkpoint_test.go


## llm-d-incubation/llm-d-scaling-manager (watch)

### Releases
- [v0.13.1](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.13.1) — 2026-11-27: llm-d-scaling-manager v0.13.1- [v0.13.0](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.13.0) — 2026-11-25: llm-d-scaling-manager v0.13.0- [v0.12.4](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.12.4) — 2026-11-23: llm-d-scaling-manager v0.12.4- [v0.12.3](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.12.3) — 2026-11-23: llm-d-scaling-manager v0.12.3- [v0.12.2](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.12.2) — 2026-11-21: llm-d-scaling-manager v0.12.2- [v0.12.1](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.12.1) — 2026-11-20: llm-d-scaling-manager v0.12.1- [v0.12.0](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.12.0) — 2026-11-20: llm-d-scaling-manager v0.12.0- [v0.11.2](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.11.2) — 2026-11-17: llm-d-scaling-manager v0.11.2- [v0.11.1](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.11.1) — 2026-11-15: llm-d-scaling-manager v0.11.1- [v0.11.1-rc2](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.11.1-rc2) — 2026-11-14: llm-d-scaling-manager v0.11.1-rc2- [v0.11.0](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.11.0) — 2026-11-12: llm-d-scaling-manager v0.11.0- [v0.11.0-rc1](https://github.com/llm-d-incubation/llm-d-scaling-manager/releases/tag/v0.11.0-rc1) — 2026-11-09: v0.11.0-rc1
### Changes

Summary unavailable (null LLM). Source items:
- #107 fix(saturation): a P/D prefill below the knee keeps a floor from its busy share (+14117/-12887) by @ev-shindin files: docs/concepts/steady-state-engine.md, docs/developer-guide/saturation-analyzer.md, docs/reference/cycle-log.md, docs/reference/scaling-policy.md, internal/engines/analyzers/learnreplay/classify.go, internal/engines/analyzers/learnreplay/export_vocabulary_test.go, internal/engines/analyzers/learnreplay/message_words.txt, internal/engines/analyzers/learnreplay/switch_runs_test.go
- #263 v0.12.2 batch 2: capacity planner fixes and replicas that never arrive (+20231/-2727) by @ev-shindin files: .github/ISSUE_TEMPLATE/planner-self-check.yml, .github/workflows/ci-release.yaml, Makefile, cmd/capacity-planner/answer.go, cmd/capacity-planner/at_replicas.go, cmd/capacity-planner/at_replicas_needed_test.go, cmd/capacity-planner/at_replicas_test.go, cmd/capacity-planner/backtest.go
- #352 v0.12.3 batch 4: planner fixes (#334 #343 #318 #349 #345 #319 #329 #344 #337 #336) (+13843/-8134) by @ev-shindin files: cmd/capacity-planner/answer.go, cmd/capacity-planner/at_replicas.go, cmd/capacity-planner/at_replicas_load_test.go, cmd/capacity-planner/at_replicas_test.go, cmd/capacity-planner/backtest.go, cmd/capacity-planner/busy_fleet_test.go, cmd/capacity-planner/dayplan.go, cmd/capacity-planner/dayplan_lead_test.go
- #613 batch(v0.14.0): merge #596 #603 #604 #595 #605 #608 #598 (+19351/-523) by @ev-shindin files: Makefile, cmd/capacity-planner/answer.go, cmd/capacity-planner/backtest.go, cmd/capacity-planner/capture.go, cmd/capacity-planner/dayplan_lead_test.go, cmd/capacity-planner/selfcheck.go, cmd/capacity-planner/serve.go, cmd/capacity-planner/serve_controller.go
- #273 fix(planner): read f at load; hold a steady ITL slope (off until #274) (+15411/-362) by @ev-shindin files: .github/workflows/ci-release.yaml, Makefile, cmd/capacity-planner/answer.go, cmd/capacity-planner/at_replicas.go, cmd/capacity-planner/at_replicas_needed_test.go, cmd/capacity-planner/at_replicas_test.go, cmd/capacity-planner/backtest.go, cmd/capacity-planner/backtest_test.go
- #349 fix(analyzer): hold a floor-pinned ITL intercept past the floor's readings (#333) (+8267/-7071) by @ev-shindin files: cmd/capacity-planner/decode_ttft_load_test.go, cmd/capacity-planner/itl_b.go, cmd/capacity-planner/selfcheck_stated_test.go, cmd/capacity-planner/testdata/decode-validation.golden, docs/developer-guide/saturation-analyzer.md, docs/guides/capacity-planner/README.md, docs/guides/capacity-planner/troubleshooting.md, docs/reference/prometheus.md
- #154 feat: scale DisaggregatedSet roles (+13792/-41) by @ev-shindin files: Makefile, cmd/main.go, cmd/passive_wiring_test.go, config/base/rbac/manager-clusterrole.yaml, config/components/dset-role-writer-namespaced/dset-role-writer-role.yaml, config/components/dset-role-writer-namespaced/dset-role-writer-rolebinding.yaml, config/components/dset-role-writer-namespaced/kustomization.yaml, config/components/dset-role-writer/dset-role-writer-clusterrole.yaml
- #318 feat(analyzer): learn the decode ITL intercept from the low-load floor (#169 item 1) (+6857/-6580) by @ev-shindin files: cmd/capacity-planner/decode_ttft_load_test.go, cmd/capacity-planner/itl_b.go, cmd/capacity-planner/selfcheck_stated_test.go, cmd/capacity-planner/testdata/decode-validation.golden, docs/developer-guide/saturation-analyzer.md, docs/guides/capacity-planner/README.md, docs/guides/capacity-planner/troubleshooting.md, docs/reference/prometheus.md
- #209 release: merge the v0.12.1 PRs that are reviewed and green, and pin v0.12.1 (+10938/-743) by @ev-shindin files: Makefile, cmd/capacity-planner/answer.go, cmd/capacity-planner/assume_a_test.go, cmd/capacity-planner/dayplan.go, cmd/capacity-planner/fleet_limit_test.go, cmd/capacity-planner/freeze.go, cmd/capacity-planner/main.go, cmd/capacity-planner/rate.go
- #269 feat(planner): every answer from a recording checks the planner on it (+11492/-71) by @ev-shindin files: .github/ISSUE_TEMPLATE/planner-self-check.yml, cmd/capacity-planner/answer.go, cmd/capacity-planner/at_replicas.go, cmd/capacity-planner/backtest.go, cmd/capacity-planner/backtest_test.go, cmd/capacity-planner/dayplan.go, cmd/capacity-planner/envelope.go, cmd/capacity-planner/main.go
- #261 v0.12.2 batch 1: eleven reviewed PRs (+10289/-494) by @ev-shindin files: .github/workflows/ci-pr-checks.yaml, .github/workflows/ci-release.yaml, .github/workflows/ci-warmpool-launcher.yaml, Dockerfile.warmpool-launcher, Dockerfile.warmpool-launcher.dockerignore, Makefile, cmd/capacity-planner/answer.go, cmd/capacity-planner/at_replicas.go
- #268 feat(planner): predict a window blind, compare it later (+10117/-43) by @ev-shindin files: cmd/capacity-planner/backtest.go, cmd/capacity-planner/backtest_test.go, cmd/capacity-planner/dayplan.go, cmd/capacity-planner/main.go, cmd/capacity-planner/predict.go, cmd/capacity-planner/serve.go, cmd/capacity-planner/serve_price.go, cmd/capacity-planner/serve_test.go

### Highlights
- New release **v0.13.1** — llm-d-scaling-manager v0.13.1
- New release **v0.13.0** — llm-d-scaling-manager v0.13.0
- New release **v0.12.4** — llm-d-scaling-manager v0.12.4
- New release **v0.12.3** — llm-d-scaling-manager v0.12.3
- New release **v0.12.2** — llm-d-scaling-manager v0.12.2
- New release **v0.12.1** — llm-d-scaling-manager v0.12.1
- New release **v0.12.0** — llm-d-scaling-manager v0.12.0
- New release **v0.11.2** — llm-d-scaling-manager v0.11.2
- New release **v0.11.1** — llm-d-scaling-manager v0.11.1
- New release **v0.11.1-rc2** — llm-d-scaling-manager v0.11.1-rc2
- New release **v0.11.0** — llm-d-scaling-manager v0.11.0
- New release **v0.11.0-rc1** — v0.11.0-rc1

## llm-d-incubation/llm-d-validate (watch)

### Releases
- [v0.1.4](https://github.com/llm-d-incubation/llm-d-validate/releases/tag/v0.1.4) — 2026-11-28: v0.1.4- [v0.1.3](https://github.com/llm-d-incubation/llm-d-validate/releases/tag/v0.1.3) — 2026-11-27: v0.1.3- [v0.1.2](https://github.com/llm-d-incubation/llm-d-validate/releases/tag/v0.1.2) — 2026-11-26: v0.1.2- [v0.1.1](https://github.com/llm-d-incubation/llm-d-validate/releases/tag/v0.1.1) — 2026-11-26: v0.1.1- [v0.1.0](https://github.com/llm-d-incubation/llm-d-validate/releases/tag/v0.1.0) — 2026-11-14: llm-d-validate v0.1.0
### Changes

Summary unavailable (null LLM). Source items:
- #5 Add llm-d-validate: end-to-end validation for model serving stacks (+80235/-6) by @Vezio files: .agents/DECISIONS.md, .agents/ENVIRONMENT.md, .agents/GROUND-TRUTH.md, .agents/README.md, .agents/archive/llmdv-design-spec.md, .agents/skills/README.md, .agents/skills/extending-llmdv/SKILL.md, .agents/skills/filing-a-fleet-finding/SKILL.md
- #141 docs: Overhaul the documentation around llm-d guides and custom profiles (+1767/-3083) by @Vezio files: .agents/DECISIONS.md, .agents/GROUND-TRUTH.md, .agents/README.md, .agents/archive/llmdv-design-spec.md, .agents/skills/extending-llmdv/SKILL.md, .agents/skills/running-and-comparing-live-runs/SKILL.md, .agents/skills/testing-a-model-deployment/SKILL.md, .agents/skills/writing-an-infra-profile/SKILL.md
- #202 docs: improve table scanning and finished-run workflows [do-not-merge/hold] (+3412/-1375) by @Vezio files: .agents/skills/running-and-comparing-live-runs/SKILL.md, .agents/skills/testing-a-model-deployment/SKILL.md, .agents/skills/tracking-llm-d-guide-drift/SKILL.md, .agents/skills/tracking-llm-d-guide-drift/drift.py, .agents/skills/writing-an-infra-profile/SKILL.md, .agents/skills/writing-an-infra-profile/compare_profiles.py, .agents/skills/writing-an-infra-profile/selection_docs.py, AGENTS.md
- #204 profiles: Build the measured GLM-5.3, DeepSeek and Muse profiles from parts (+1793/-2694) by @Vezio files: .agents/skills/writing-an-infra-profile/selection_docs.py, docs/writing-profiles.md, profiles/examples/README.md, profiles/examples/custom-llm-d/README.md, profiles/examples/custom-llm-d/deepseek-v4.1-flash-1017.yaml, profiles/examples/custom-llm-d/deepseek-v4.1-flash.yaml, profiles/examples/custom-llm-d/glm-5.3.yaml, profiles/examples/custom-llm-d/muse-spark-open-816b-nvfp4.yaml
- #109 profiles: Add profiles for every llm-d guide run in llm-d's nightly CI [do-not-merge/hold] (+4077/-271) by @Vezio files: profiles/llm-d/README.md, profiles/llm-d/agentic-api/README.md, profiles/llm-d/agentic-api/parts/common.yaml, profiles/llm-d/agentic-api/vllm-qwen3-32b-parsers-standalone.yaml, profiles/llm-d/async-multitenant/README.md, profiles/llm-d/async-multitenant/parts/common.yaml, profiles/llm-d/async-multitenant/vllm-qwen3-32b-parsers-standalone.yaml, profiles/llm-d/fast-model-actuation/README.md
- **29 new combinations across 12 guide...
- #175 Improve profile authoring and explain inherited values (+2509/-1198) by @Vezio files: .agents/DECISIONS.md, .agents/skills/extending-llmdv/SKILL.md, .agents/skills/filing-a-fleet-finding/SKILL.md, .agents/skills/probing-a-fleet-before-asserting/SKILL.md, .agents/skills/running-and-comparing-live-runs/SKILL.md, .agents/skills/testing-a-model-deployment/SKILL.md, .agents/skills/triaging-a-run/SKILL.md, .agents/skills/writing-a-test-case/SKILL.md
- #192 profiles: Add measured profiles for GLM-5.3, DeepSeek-V4.1-Flash-1017 and Muse-Spark-Open (+2549/-1) by @Vezio files: docs/writing-profiles.md, profiles/examples/measured/README.md, profiles/examples/measured/deepseek-v4.1-flash-1017.yaml, profiles/examples/measured/glm-5.3.yaml, profiles/examples/measured/muse-spark-open-816b-nvfp4.yaml, tests/test_example_profiles.py
- #181 docs: Say what each profile folder's verification commands select, and drop run-status commentary (+1656/-260) by @Vezio files: .agents/skills/tracking-llm-d-guide-drift/SKILL.md, .agents/skills/tracking-llm-d-guide-drift/drift.py, .agents/skills/writing-an-infra-profile/SKILL.md, .agents/skills/writing-an-infra-profile/selection_docs.py, README.md, docs/getting-started.md, profiles/README.md, profiles/examples/README.md
- **Every folder of runnable profiles** now has a "What `llmdv verify` sel...
- #101 feat: Record what a layer reveals from one table, read at every layer (+1245/-523) by @Vezio files: .agents/skills/extending-llmdv/SKILL.md, docs/architecture.md, docs/compare.md, profiles/REFERENCE.md, src/llmdv/cli/compare_cmd.py, src/llmdv/compare/diff.py, src/llmdv/evidence/alerts.py, src/llmdv/evidence/dashboard.html
- `src/llmdv/ingres...

### Highlights
- New release **v0.1.4** — v0.1.4
- New release **v0.1.3** — v0.1.3
- New release **v0.1.2** — v0.1.2
- New release **v0.1.1** — v0.1.1
- New release **v0.1.0** — llm-d-validate v0.1.0

## llm-d-incubation/py-inference-scheduler (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #85 docs: add an overscheduling guide (+245/-0) by @aniketmohanty82 files: .agents/skills/overscheduling/SKILL.md, docs/guides/overscheduling.md, integration/verl/README.md
- Running overscheduling takes a scheduler profile, a Mooncake master and client config, four connector overrides and four env vars, and nothing documents them in ...


## llm-d/.project (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #4 Point artwork at the project's cncf/artwork directory (+1/-1) by @jeefy files: project.yaml
-artwork: ...


## llm-d/llm-d-async (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #548 feat(transform): JSON-to-multipart transforms for transcriptions and image edits (+1976/-0) by @aneeshkp files: charts/llm-d-async/values.yaml, cmd/main.go, docs/request-body-transforms.md, go.mod, go.sum, pkg/asyncworker/transform/s3multipart/audio.go, pkg/asyncworker/transform/s3multipart/audio_test.go, pkg/asyncworker/transform/s3multipart/imageedit.go
- #566 feat(asyncworker): add GCS file multipart transform (+1618/-82) by @zdtsw files: charts/llm-d-async/values.yaml, cmd/main.go, docs/request-body-transforms.md, pkg/asyncworker/http_client.go, pkg/asyncworker/transform/gcsfilemultipart/gcsfilemultipart.go, pkg/asyncworker/transform/gcsfilemultipart/gcsfilemultipart_test.go, pkg/asyncworker/transform/transform.go, pkg/asyncworker/worker.go
- Downloads audio from a signed HT...
- #515 Version the sql transport schema with numbered migrations (+699/-253) by @wseaton files: README.md, docs/sql-migrations.md, docs/transports.md, pkg/async/inference/flowcontrol/quota_gate_test.go, pkg/server/runner.go, pkg/sqlflow/cancelbatch_test.go, pkg/sqlflow/flow.go, pkg/sqlflow/quota_test.go
- #574 test: validate multi-replica async processors (+713/-69) by @tryambak2019 files: Makefile, README.md, docs/guides/durable-dequeue.md, docs/guides/multi-replica.md, release-notes.d/unreleased/574.md, test/e2e/e2e_multi_replica_test.go, test/e2e/e2e_suite_test.go, test/e2e/helm/multi-replica.yaml
- runs two and three Async Proc...
- #484 feat(flowcontrol): endpoint-scrape absent_value and counted admission (+732/-19) by @wseaton files: docs/dispatch-gates.md, pkg/async/inference/flowcontrol/gate_factory.go, pkg/async/inference/flowcontrol/gate_factory_test.go, pkg/async/inference/flowcontrol/headroom_gate.go, pkg/async/inference/flowcontrol/headroom_gate_test.go, pkg/async/inference/flowcontrol/scrape_metric_source.go, pkg/async/inference/flowcontrol/scrape_metric_source_test.go, release-notes.d/unreleased/484.md
- #543 feat(api): binary-safe results with content type and headers (+680/-31) by @wseaton files: api/api.go, api/inference_client.go, api/result_test.go, charts/llm-d-async/templates/ap-deployments.yaml, charts/llm-d-async/tests/deployment_test.yaml, charts/llm-d-async/values.yaml, docs/transports.md, examples/speech/main.go
- #516 Lease sql results until the consumer acknowledges them (+671/-21) by @wseaton files: docs/guides/durable-result-delivery.md, docs/transports.md, producer-sql/producer.go, producer-sql/producer_test.go, producer-sql/sqlqueue/migrate/migrate_test.go, producer-sql/sqlqueue/migrate/migrations/0002_result_claims.sql, producer-sql/sqlqueue/plan_test.go, producer-sql/sqlqueue/store.go
- #577 fix(pubsub): give each delivery its own result signal (+508/-73) by @chaitu860 files: api/internal_api.go, api/internal_api_test.go, pkg/pubsub/delivery_registry_test.go, pkg/pubsub/gating_e2e_test.go, pkg/pubsub/pubsubimpl.go, pkg/pubsub/pubsubimpl_test.go, pkg/pubsub/result_routing_test.go, pkg/pubsub/same_id_delivery_test.go
- `api/internal_api....
- #593 test: validate multi-replica lifecycle disruptions (+508/-47) by @tryambak2019 files: docs/guides/multi-replica.md, release-notes.d/unreleased/593.md, test/e2e/e2e_benchmark_test.go, test/e2e/e2e_multi_replica_test.go, test/e2e/e2e_suite_test.go


## llm-d/llm-d-autoscaling (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #1644 uncached-concurrency P/D configuration (+526518/-0) by @lionelvillard files: benchmark/config/cluster-configs/ocp/vllm-rdma.yaml, benchmark/config/scenarios/staging/pd-disaggregation/uncached-concurrency.yaml, benchmark/config/specification/staging/pd-disaggregation/uncached-concurrency.yaml.j2, benchmark/protocol/verdicts/pd-disaggregation/uncached-concurrency-step2.md, benchmark/protocol/verdicts/pd-disaggregation/uncached-concurrency-step2/d1-stages.csv, benchmark/protocol/verdicts/pd-disaggregation/uncached-concurrency-step2/d1.csv, benchmark/protocol/verdicts/pd-disaggregation/uncached-concurrency-step2/d2-load.csv, benchmark/protocol/verdicts/pd-disaggregation/uncached-concurrency-step2/d2-stages.csv
- #1627 Step 5 evaluation on npd-fcoff.yaml (+172548/-0) by @lionelvillard files: benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5.md, benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5/agentic.py, benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5/agentic/benchmark_report_v0.2,_stage_0_lifecycle_metrics.json.yaml, benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5/agentic/benchmark_report_v0.2,_stage_1_lifecycle_metrics.json.yaml, benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5/agentic/load-vs-supply.csv, benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5/agentic/load-vs-supply.svg, benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5/agentic/load.json, benchmark/protocol/verdicts/optimized-baseline/npd-fcoff-step5/agentic/profile.yaml
- #1632 benchmark: add the coordinator-kv step 3 evaluation in blis (+40014/-0) by @mamy-CS files: benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3.md, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3/agentic/blis-run.json, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3/agentic/command.txt, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3/agentic/load-vs-supply-decode.csv, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3/agentic/load-vs-supply-decode.svg, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3/agentic/load-vs-supply-prefill.csv, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3/agentic/load-vs-supply-prefill.svg, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step3/agentic/policy.json
- :gift: `benchmark/p...
- #1629 benchmark: add the coord-disaggregation coordinator-kv scenario and its step 1 & 2 verdicts (+2626/-0) by @mamy-CS files: benchmark/config/scenarios/staging/coord-disaggregation/baseline.yaml, benchmark/config/scenarios/staging/coord-disaggregation/coordinator-kv.yaml, benchmark/config/specification/staging/coord-disaggregation/baseline.yaml.j2, benchmark/config/specification/staging/coord-disaggregation/coordinator-kv.yaml.j2, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step2.md, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step2/data/checks-s2-s4-s5.txt, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step2/data/load-s3.csv, benchmark/protocol/verdicts/coord-disaggregation/coordinator-kv-step2/data/load-steady.csv
- #1626 step 3: evaluation with blis (+2004/-468) by @lionelvillard files: .claude-plugin/marketplace.json, .claude/skills/blis-evaluation/SKILL.md, .claude/skills/blis-evaluation/scripts/blis_run.py, .claude/skills/blis-evaluation/scripts/so_to_policy.py, .claude/skills/gpu-evaluation/SKILL.md, .claude/skills/gpu-evaluation/scripts/arm.sh, .claude/skills/load-vs-supply/scripts/lvs_adapters.py, README.md
- #1610 Work rate based KEDA config (staging) [approved] (+2306/-10) by @lionelvillard files: .claude/skills/run-benchmark/SKILL.md, Makefile, benchmark/README.md, benchmark/config/cluster-configs/k8s/model-sim-qwen3-8b-npd.yaml, benchmark/config/cluster-configs/ocp/vllm-npd.yaml, benchmark/config/scenarios/staging/optimized-baseline/baseline.yaml, benchmark/config/scenarios/staging/optimized-baseline/npd-fcoff.yaml, benchmark/config/specification/staging/optimized-baseline/baseline.yaml.j2
- #1623 Load-vs-supply figure skill  [approved] (+1435/-0) by @lionelvillard files: .claude/skills/load-vs-supply/SKILL.md, .claude/skills/load-vs-supply/references/stock-run-gaps.md, .claude/skills/load-vs-supply/scripts/load_vs_supply.py, .claude/skills/load-vs-supply/scripts/lvs_adapters.py, .claude/skills/load-vs-supply/scripts/lvs_render.py, .claude/skills/load-vs-supply/scripts/make_mock_llmd_benchmark_run.py, .claude/skills/load-vs-supply/scripts/selftest.py, _typos.toml
- #1612 Add evaluation protocol (+1148/-0) by @lionelvillard files: .claude/skills/static-signal-analysis/SKILL.md, benchmark/README.md, benchmark/protocol/1-per-trigger-how-to.md, benchmark/protocol/1-static-signal-analysis.md, benchmark/protocol/README.md, benchmark/protocol/traps.md, benchmark/protocol/verdicts/pd-disaggregation/kv-early.md
- #1624 step 5: real evaluation on GPU (+1118/-2) by @lionelvillard files: .claude/skills/gpu-evaluation/SKILL.md, .claude/skills/gpu-evaluation/scripts/arm.sh, .claude/skills/gpu-evaluation/scripts/gen_load.py, .claude/skills/gpu-evaluation/scripts/stage.sh, .claude/skills/gpu-evaluation/scripts/trigger_series.py, benchmark/protocol/5-gpu-evaluation.md, benchmark/protocol/README.md
- #1616 evaluation step 2: step 1 verification with CPU [approved] (+1044/-1) by @lionelvillard files: .claude/skills/simulator-verification/SKILL.md, benchmark/protocol/2-simulator-verification.md, benchmark/protocol/README.md, benchmark/protocol/verdicts/pd-disaggregation/kv-early-step2.md, benchmark/protocol/verdicts/pd-disaggregation/kv-early-step2/p7-backlog-vs-replicas.svg, benchmark/protocol/verdicts/pd-disaggregation/kv-early-step2/p9-prefill-kv.svg, benchmark/protocol/verdicts/pd-disaggregation/kv-early-step2/p9-prefill-queue.svg, benchmark/protocol/verdicts/pd-disaggregation/kv-early-step2/plot.py
- #1604 docs(proposals): add validated M2 backlog-driven 0<->N KEDA blueprints (+249/-99) by @jtechapps files: docs/proposals/async-batch-autoscaling.md, docs/proposals/async-batch-autoscaling/README.md, docs/proposals/async-batch-autoscaling/backlog-source-alert-prometheusrule.yaml, docs/proposals/async-batch-autoscaling/m2-backlog-scaledobject.yaml


## llm-d/llm-d-batch-gateway (watch)

### Releases
- [v1.0.1](https://github.com/llm-d/llm-d-batch-gateway/releases/tag/v1.0.1) — 2026-11-16: v1.0.1- [v1.0.1-rc1](https://github.com/llm-d/llm-d-batch-gateway/releases/tag/v1.0.1-rc1) — 2026-11-16: v1.0.1-rc1- [v1.1.0-rc1](https://github.com/llm-d/llm-d-batch-gateway/releases/tag/v1.1.0-rc1) — 2026-11-12: v1.1.0-rc1 (deprecated, use v1.0.1)
### Changes

Summary unavailable (null LLM). Source items:
- #745 feat(files_store): add native GCS file backend [feature] (+3380/-49) by @mstandley-tempus files: .github/workflows/ci-integration-tests.yml, Makefile, charts/batch-gateway/templates/_helpers.tpl, charts/batch-gateway/templates/apiserver-configmap.yaml, charts/batch-gateway/templates/gc-configmap.yaml, charts/batch-gateway/templates/processor-configmap.yaml, charts/batch-gateway/tests/apiserver-configmap_test.yaml, charts/batch-gateway/tests/gc-configmap_test.yaml
- #789 feat(processor): batch media input endpoints through async multipart dispatch [feature, v1.1.0] (+1144/-30) by @aneeshkp files: charts/batch-gateway/README.md, internal/files_store/s3/client.go, internal/processor/config/config.go, internal/processor/config/config_test.go, internal/processor/worker/media.go, internal/processor/worker/media_test.go, internal/processor/worker/planner_content_test.go, internal/processor/worker/preprocessor.go
- #784 feat(scripts): migrate job records from Redis to PostgreSQL [feature, v1.1.0] (+938/-0) by @aneeshkp files: .github/workflows/pre-commit.yml, .pre-commit-config.yaml, scripts/README.md, scripts/migrate-redis-to-postgresql.py, scripts/test_migrate_redis_to_postgresql.py
- #720 fix: check job ownership on every progress interval [bug, lifecycle/stale] (+572/-16) by @jia-gao files: internal/processor/pipeline/progress_tracker.go, internal/processor/pipeline/progress_tracker_test.go, internal/processor/worker/execute_pipeline.go, internal/processor/worker/execute_pipeline_test.go, internal/processor/worker/progress_check_pg_test.go, internal/processor/worker/status_updater.go
- #786 feat(apiserver): verify the auth proxy's shared token [feature, v1.1.0] (+552/-18) by @delete-cloud files: README.md, charts/batch-gateway/templates/apiserver-configmap.yaml, charts/batch-gateway/tests/apiserver-configmap_test.yaml, charts/batch-gateway/values.yaml, cmd/apiserver/config.yaml, docs/guides/deploy-k8s.md, docs/guides/kuadrant-integration.md, docs/guides/security.md
- #785 fix(s3): publish large stream outputs with a server-side multipart copy [bug] (+499/-35) by @dundysm files: internal/files_store/s3/client.go, internal/files_store/s3/client_test.go
- #808 deps: bump go to 1.27.4 + deps [dependencies] (+241/-246) by @zdtsw files: .github/workflows/auto-label-pr.yml, README.md, docker/Dockerfile.apiserver, docker/Dockerfile.gc, docker/Dockerfile.processor, go.mod, go.sum, test/e2e/README.md
- bump 1.27.4 of go
- bump deps in go.mod which has been used in the downstream and most of them are for high confidence updates
- #799 feat(processor): checkpoint async results concurrently [feature, v1.1.0] (+347/-82) by @shimib files: charts/batch-gateway/README.md, charts/batch-gateway/templates/processor-configmap.yaml, charts/batch-gateway/tests/processor-configmap_test.yaml, charts/batch-gateway/values.yaml, docs/design/resumable-jobs.md, internal/processor/config/config.go, internal/processor/config/config_test.go, internal/processor/pipeline/aimd_test.go
- #787 feat(postgresql): add db_client.postgresql.pool.max_connections [feature] (+415/-1) by @delete-cloud files: charts/batch-gateway/README.md, charts/batch-gateway/templates/apiserver-configmap.yaml, charts/batch-gateway/templates/gc-configmap.yaml, charts/batch-gateway/templates/processor-configmap.yaml, charts/batch-gateway/tests/apiserver-configmap_test.yaml, charts/batch-gateway/tests/gc-configmap_test.yaml, charts/batch-gateway/tests/processor-configmap_test.yaml, charts/batch-gateway/values.yaml
- #781 feat(apiserver): reject requests without a tenant header [feature, v1.1.0] (+300/-26) by @Goguzgungor files: README.md, benchmarks/setup.sh, charts/batch-gateway/templates/apiserver-configmap.yaml, charts/batch-gateway/tests/apiserver-configmap_test.yaml, charts/batch-gateway/values.yaml, cmd/apiserver/config.yaml, docs/guides/security.md, internal/apiserver/common/config.go

### Highlights
- New release **v1.0.1** — v1.0.1
- New release **v1.0.1-rc1** — v1.0.1-rc1
- New release **v1.1.0-rc1** — v1.1.0-rc1 (deprecated, use v1.0.1)

## llm-d/llm-d-benchmark (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #2128 Add the artifact base class and kind registry (+2942/-2252) by @Bslabe123 files: benchmark-report/README.md, benchmark-report/llmd_benchmark_report/__init__.py, benchmark-report/llmd_benchmark_report/artifacts/__init__.py, benchmark-report/llmd_benchmark_report/artifacts/base.py, benchmark-report/llmd_benchmark_report/artifacts/benchmark_report/__init__.py, benchmark-report/llmd_benchmark_report/artifacts/benchmark_report/base.py, benchmark-report/llmd_benchmark_report/artifacts/benchmark_report/v0_1/__init__.py, benchmark-report/llmd_benchmark_report/artifacts/benchmark_report/v0_1/schema.py
- #2191 Embed offered load and SLO attainment from the load generator in the benchmark report (+1217/-3) by @mamy-CS files: benchmark-report/README.md, benchmark-report/benchmark_report/__init__.py, benchmark-report/llmd_benchmark_report/artifacts/benchmark_report/v0_2/schema.py, benchmark-report/llmd_benchmark_report/br_v0_2_json_schema.json, benchmark-report/llmd_benchmark_report/load_series.py, benchmark-report/llmd_benchmark_report/metrics_processor.py, config/templates/jinja/20_harness_pod.yaml.j2, config/templates/values/defaults.yaml
**What type of PR is this?**
**What this PR does / why we need it**:
- #2210 Add --per-band-traffic: one harness instance per flow-control band (+1196/-19) by @asm582 files: config/README.md, docs/doe.md, docs/run.md, llmdbenchmark/cli.py, llmdbenchmark/executor/context.py, llmdbenchmark/experiment/README.md, llmdbenchmark/experiment/bands.py, llmdbenchmark/interface/run.py
- #2156 Persist vllm compile cache (+1135/-29) by @ruocco files: config/README.md, config/templates/jinja/13_ms-values.yaml.j2, config/templates/jinja/14_standalone-deployment_yaml.j2, config/templates/jinja/24_fma-deployment.yaml.j2, config/templates/jinja/_macros.j2, config/templates/values/defaults.yaml, docs/developer-guide.md, docs/openshift-setup.md
- #2187 Embed autoscaling signals and replica counts as time series in the benchmark report (+1014/-40) by @mamy-CS files: benchmark-report/README.md, benchmark-report/llmd_benchmark_report/artifacts/base.py, benchmark-report/llmd_benchmark_report/artifacts/benchmark_report/v0_2/schema.py, benchmark-report/llmd_benchmark_report/br_v0_2_json_schema.json, benchmark-report/llmd_benchmark_report/cli.py, benchmark-report/llmd_benchmark_report/core.py, benchmark-report/llmd_benchmark_report/metrics_processor.py, benchmark-report/pyproject.toml
**What type of PR is this?**
**What this PR does / why we need it**:
- #2157 Update FMA to v0.8.0 in the FMA and FMA+KEDA workflows (+418/-200) by @dumb0002 files: config/scenarios/cicd/ocp-keda-fma-hotstart.yaml, config/scenarios/cicd/ocp-keda-fma-warmstart.yaml, config/scenarios/examples/launcher.yaml, config/templates/jinja/18_podmonitor.yaml.j2, config/templates/jinja/24_fma-deployment.yaml.j2, config/templates/values/defaults.yaml, llmdbenchmark/parser/render_plans.py, llmdbenchmark/smoketests/validators/fma.py
- Bump the FMA chart version and launcher/requester image tags from v0.7.1 to v0.8.0 (https://github.com/llm-d-incubation/llm-d-fast-model-actuation/releases/tag/v0.8.0).
- Enab...


## llm-d/llm-d-inference-sim (watch)

### Releases
- [v1.2.0](https://github.com/llm-d/llm-d-inference-sim/releases/tag/v1.2.0) — 2026-11-10: v1.2.0- [v1.2.0-rc.2](https://github.com/llm-d/llm-d-inference-sim/releases/tag/v1.2.0-rc.2) — 2026-11-10: v1.2.0-rc.2- [v1.2.0-rc1](https://github.com/llm-d/llm-d-inference-sim/releases/tag/v1.2.0-rc1) — 2026-11-10: v1.2.0-rc1- [v1.1.0](https://github.com/llm-d/llm-d-inference-sim/releases/tag/v1.1.0) — 2026-11-03: v1.1.0- [v1.1.0-rc.1](https://github.com/llm-d/llm-d-inference-sim/releases/tag/v1.1.0-rc.1) — 2026-11-03: v1.1.0-rc.1
### Changes

Summary unavailable (null LLM). Source items:
- #776 Add fake metrics support for SGLang (+2306/-323) by @mayabar files: docs/configuration.md, docs/engine-backends.md, docs/metrics.md, pkg/common/config.go, pkg/common/config_test.go, pkg/engine/sglang/defaults.go, pkg/engine/sglang/fakemetrics.go, pkg/engine/sglang/flags.go
**New metrics**
- KV-cache gauges: `sglang:token_usage`, `sgl...
- #944 Export vLLM's prompt token source and preemption counters (+442/-8) by @qwert123q files: docs/configuration.md, docs/metrics.md, pkg/api/vllm-models.go, pkg/engine/vllm/fakemetrics.go, pkg/engine/vllm/flags_test.go, pkg/engine/vllm/metrics.go, pkg/engine/vllm/metrics_test.go, pkg/metrics/metrics_bus.go
- `vllm:prompt_tokens_by_source_total{source}` splits the prompt tokens of each successful request. ...
- #937 feat: serve /tokenize through the render service's /tokenize (+432/-11) by @wguo7 files: docs/api.md, docs/tokenization.md, pkg/communication/http.go, pkg/endpoint/chat_tools_test.go, pkg/tests/http_server_test.go, pkg/tokenizer/hf_tokenize_test.go, pkg/tokenizer/hf_tokenizer.go, pkg/tokenizer/render_client.go
- `HFTokenizer.Tokenize` forwards `{model, prom...
- #920 Exit non-zero when the simulator or dataset tool fails to start (+420/-14) by @lkhun9311 files: cmd/dataset-tool/main.go, cmd/dataset-tool/main_test.go, cmd/llm-d-inference-sim/main.go, cmd/llm-d-inference-sim/main_test.go
- #991 fix: run tool_choice checks on the chat and responses render routes (+302/-30) by @wguo7 files: docs/http-endpoints.md, pkg/api/tool_choice.go, pkg/communication/http.go, pkg/endpoint/chat_completion.go, pkg/endpoint/helpers.go, pkg/endpoint/request.go, pkg/endpoint/responses.go, pkg/endpoint/tool_choice_test.go
- `/v1/chat/completions/render` runs the `tool_choice` checks and the `n`, `max_tokens`/`max_completion_tokens` and `min_tokens` checks that `/v1/chat/...
- #777 Add --stream-interval to batch streamed tokens per chunk  (+285/-33) by @YashmitVaish files: docs/configuration.md, pkg/common/config.go, pkg/common/parser.go, pkg/communication/http.go, pkg/communication/response_builder.go, pkg/engine/vllm/flags_test.go, pkg/simulator/simulator.go, pkg/tests/chat_completions_test.go
- #915 Count only started requests in the latency histograms and running gauge (+271/-39) by @lkhun9311 files: docs/metrics.md, pkg/endpoint/decisions.go, pkg/endpoint/request.go, pkg/endpoint/runtime.go, pkg/endpoint/runtime_test.go, pkg/metrics/metrics_bus.go, pkg/metrics/metrics_bus_test.go, pkg/simulator/context.go

### Highlights
- New release **v1.2.0** — v1.2.0
- New release **v1.2.0-rc.2** — v1.2.0-rc.2
- New release **v1.2.0-rc1** — v1.2.0-rc1
- New release **v1.1.0** — v1.1.0
- New release **v1.1.0-rc.1** — v1.1.0-rc.1

## llm-d/llm-d-infra (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #304 ci: add optional nightly router smoke validation (+700/-2) by @Vezio files: .github/workflows/ci-pre-commit.yaml, .github/workflows/reusable-ci-nightly-benchmark.yaml, .github/workflows/reusable-update-badge.yaml, .gitignore, README.md, docs/nightly-validation.md, tests/test_nightly_validation.py


## llm-d/llm-d-kv-cache (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #766 fix(pvc-evictor): accept full-width block hashes in extract_block_hash [size/L] (+131/-7) by @chaitu860 files: kv_connectors/pvc_evictor/processes/deleter.py, kv_connectors/pvc_evictor/tests/test_deleter.py
- #719 test(pvc-evictor): add coverage for Config.from_env() [lifecycle/rotten, size/M] (+60/-0) by @magic-peach files: kv_connectors/pvc_evictor/tests/test_config.py
- #767 fix(ci): build PVC evictor pull requests without privileged access [lgtm, size/M] (+7/-51) by @guygir files: .github/workflows/ci-pvc-evictor-image-pr.yaml


## llm-d/llm-d-latency-predictor (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #109 test: pin unit test settings and run tests in a unit-tests CI job [lifecycle/rotten] (+37/-10) by @LukeAVanDrie files: .github/workflows/ci-pr-checks.yaml, tests/test_dual_server_client.py, tests/test_training_server.py
- Pins `MODEL_TYPE`, `OBJECTIVE_TYPE`, and `ENSEMBLE_MODE` in the `configured_settings` fixture, and makes the ensemble assertions unconditional.
- Ski...


## llm-d/llm-d-router (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #4093 Sync SGLang protos to sgl-project/sglang@b5554189a8b1 [size/XXL, kind/cleanup] (+28014/-586) by @llm-d-router-release-notes files: Makefile.gen.mk, pkg/common/grpc/sglang/gen/apiv1/anthropic.pb.go, pkg/common/grpc/sglang/gen/apiv1/common.pb.go, pkg/common/grpc/sglang/gen/apiv1/control.pb.go, pkg/common/grpc/sglang/gen/apiv1/corpus.pb.go, pkg/common/grpc/sglang/gen/apiv1/finish.pb.go, pkg/common/grpc/sglang/gen/apiv1/ollama.pb.go, pkg/common/grpc/sglang/gen/apiv1/openai.pb.go
**What type of PR is this?**
**What this PR does / why we need it**:
- #4013 [6/7] Support upstream vLLM gRPC P/D and EC disaggregation in coordinator [kind/feature, area/sidecar, size/XXL, area/dev, area/epp, area/scheduling, area/coordinator, area/docs, re-approve] (+6721/-609) by @ahg-g files: cmd/coordinator/main.go, config/coordinator/coordinator.yaml, docs/api-routing.md, docs/coordinator_architecture.md, pkg/coordinator/config/config.go, pkg/coordinator/config/config_test.go, pkg/coordinator/gateway/client_test.go, pkg/coordinator/pipeline/builder/builder.go
**What type of PR is this?**
**What this PR does / why we need it**:
- #4011 [5/7] Support upstream vLLM gRPC P/D and EC disaggregation in sidecar [kind/feature, area/sidecar, size/XXL, area/dev, area/epp, area/scheduling, area/coordinator, area/docs, re-approve] (+4464/-573) by @ahg-g files: docs/api-routing.md, docs/disaggregation.md, pkg/common/grpc/grpcframe/grpcframe.go, pkg/common/grpc/grpcframe/grpcframe_test.go, pkg/sidecar/proxy/connector_ec_mooncake.go, pkg/sidecar/proxy/connector_ec_nixl.go, pkg/sidecar/proxy/connector_ec_shared_storage.go, pkg/sidecar/proxy/connector_mooncake.go
**What type of PR is this?**
**What this PR does / why we need it**:
- #4583 Sanitize client prompt token and KV transfer fields on external text routes [size/XXL, area/dev, area/epp, area/telemetry, area/scheduling, area/coordinator, area/docs, re-approve] (+2736/-112) by @ahg-g files: apix/config/v1/endpointpickerconfig_types.go, apix/config/v1alpha1/endpointpickerconfig_types.go, cmd/epp/runner/runner.go, config/coordinator/coordinator.yaml, docs/architecture.md, docs/coordinator_architecture.md, docs/metrics.coord.md, docs/metrics.md
- #4475 feat(multicluster): rendezvous filter for hub cluster affinity and failover [kind/feature, size/XXL, area/epp, area/scheduling, area/datalayer, area/docs] (+2699/-104) by @kfirtoledo files: cmd/epp/runner/runner.go, docs/metrics.md, docs/operations.md, pkg/epp/framework/plugins/README.md, pkg/epp/framework/plugins/datalayer/attribute/metrics/data_types_multicluster.go, pkg/epp/framework/plugins/datalayer/discovery/file/README.md, pkg/epp/framework/plugins/datalayer/extractor/metrics/README.md, pkg/epp/framework/plugins/datalayer/extractor/metrics/multicluster.go
**What type of PR is this?**


## llm-d/llm-d.github.io (watch)


### Changes

Summary unavailable (null LLM). Source items:
- #549 [Blog] MoRI in llm-d: P/D Disaggregation and Expert Parallelism for Long Context with GLM-5.3 on MI355X [Blog Post] (+526/-2) by @shikamd123 files: blog/2026-11-25_serving-long-context-workloads-with-llm-d-and-mori.md, blog/authors.yml, blog/tags.yml, static/img/blogs/anshu-raina.jpg, static/img/blogs/aswin-mathews.jpg, static/img/blogs/long-context-mori/call-flow.png, static/img/blogs/long-context-mori/f1-prefill-stalls.png, static/img/blogs/long-context-mori/llmd-mori-deploy.png
- #546 deps(npm): bump @tailwindcss/cli from 4.3.3 to 4.3.5 [dependencies] (+291/-232) by @dependabot files: package-lock.json, package.json
- #507 [Blog]: add agent trace formats comparison (+501/-1) by @lenadankin files: blog/2026-10-06_from-agent-traces-to-replay.mdx, blog/authors.yml, static/img/blogs/lenadankin.webp, static/img/blogs/michaljacovi.webp, static/img/blogs/michalshmu.webp, static/img/blogs/trace-formats-comparison/schema-comparison.html
- An interactive comparison of agent trace schemas
- Author profiles and image...
- #496 [Blog]: Multi-Tenant and Multi-Priority Model Serving with llm-d [Blog Post, approved] (+424/-0) by @shimib files: blog/2026-11-16_multi-tenant-multi-priority-model-serving-llm-d.md, blog/authors.yml, blog/tags.yml, static/img/blogs/multitenant-async/architecture.jpg, static/img/blogs/multitenant-async/ttft-chart.svg
- #530 [Blog]: Bringing First-Class SGLang Serving to llm-d [approved] (+219/-0) by @tyuchn files: blog/2026-11-02_serving-glm-5-2-sglang-tiered-kv-cache-on-llm-d.mdx, blog/authors.yml, blog/tags.yml, static/img/blogs/glm52-sglang-tiered-kv/hbm-and-tier-capacity.png, static/img/blogs/glm52-sglang-tiered-kv/multi-replica-shared-l3.png, static/img/blogs/glm52-sglang-tiered-kv/tiered-offloading-scaling.png, static/img/blogs/glm52-sglang-tiered-kv/topology-tiered-architecture.png, static/img/blogs/nishjain.webp
- #482 [Blog]: Skills for llm-d [Blog Post] (+198/-0) by @rachelt44 files: blog/2026-09-20_skills-for-llm-d-deployment-and-benchmarking.md, blog/authors.yml, blog/tags.yml, static/img/blog-assets/autoconfig-example-benchmark.png, static/img/blog-assets/autoconfig-example-discovery.png, static/img/blog-assets/autoconfig-example-questionnaire.png, static/img/blog-assets/autoconfig-example-recap.png, static/img/blog-assets/skills-autoconfig-flow.webp
- Description of existing llm-d skills and...
- #535 [Blog] Serving Moonshot AI's Kimi K3.1 Pro with llm-d across TPUs and GPUs [Blog Post] (+165/-0) by @achandrasekar files: blog/2026-11-04_deploy-kimi-k3-1-pro-with-llm-d.md, blog/authors.yml
- #551 fix: redirect released workload autoscaling guide URL (+32/-0) by @runzhen files: redirects.js, scripts/redirects.test.mjs
- #537 [Blog] Point Kimi K3.1 Pro and foundation guide links to llm-d.ai docs [Blog Post] (+8/-8) by @achandrasekar files: blog/2026-11-04_deploy-kimi-k3-1-pro-with-llm-d.md

### Highlights
- Breaking: #542 [Blog]: Remove duplicate ashokchandrasekar author entry breaking the build

