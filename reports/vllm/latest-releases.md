# vllm releases — 2026-12-02

_Generated 2026-12-02T10:17:10Z_

**Docs:** [https://docs.vllm.ai](https://docs.vllm.ai) · [https://vllm.ai/blog](https://vllm.ai/blog) · [https://vllm-sr.ai](https://vllm-sr.ai)
## TL;DR

- vllm-project/semantic-router v0.4.0: 1 feature(s)
- vllm-project/semantic-router next milestone: v0.4
- vllm-project/vllm v0.34.0: 15 feature(s)
- vllm-project/vllm next RC/train: v0.33.0rc3
- vllm-project/DeepGEMM next RC/train: archive/dev-pre-squash
- vllm-project/afd-plugin next RC/train: v0.34.0rc1
- vllm-project/agentic-api v0.10.0: 15 feature(s)
- vllm-project/agentic-api next milestone: 1.0.0

## vllm-project/semantic-router (core)

Release page: [https://github.com/vllm-project/semantic-router/releases](https://github.com/vllm-project/semantic-router/releases)

### Shipped (what went in)

#### [v0.4.0](https://github.com/vllm-project/semantic-router/releases/tag/v0.4.0) — 2026-09-27
- **Release blog:** [blog](https://vllm-sr.ai/blog/v0.4-vllm-sr-hermes-release)

#### [v0.3.0](https://github.com/vllm-project/semantic-router/releases/tag/v0.3.0) — 2026-06-05
- security: sanitize error responses to prevent infrastructure leakage by @yossiovadia in https://github.com/vllm-project/semantic-router/pull/1451
- [Dashboard]Polish dashboard auth and setup flow by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1494
- [Doc] Update paper: Add author, Kubernetes note by @srampal in https://github.com/vllm-project/semantic-router/pull/1493
- [Doc] tolerate README admonition list style by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1495
- [Dashboard]: Fix OpenClaw room chat history management by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1503
- project: add roadmap for v0.3 by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1527
- [Misc] Fix memory E2E tests with black by @drivebyer in https://github.com/vllm-project/semantic-router/pull/1543
- [CLI][CI/Build] Support isolated local stacks and harness routing by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1542
- website: refine homepage system-brain narrative by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1545
- [Bugfix][Router] Wrong /v1-suffixed OpenAI base URLs for vector store search by @drivebyer in https://github.com/vllm-project/semantic-router/pull/1541
- feat(classification): add entropy-based multi-category domain matching and signal confidence scores by @noalimoy in https://github.com/vllm-project/semantic-router/pull/1497
- observability: add Prometheus metric and tracing for cache write skips by @mkoushni in https://github.com/vllm-project/semantic-router/pull/1529
- feat(domain-signal): add UseModernBERT factory branch for category classifier by @noalimoy in https://github.com/vllm-project/semantic-router/pull/1532
- Revert "feat(domain-signal): add UseModernBERT factory branch for category classifier" by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1561
- [Bugfix][Router] Enforce per-decision semantic-cache opt-out on store paths by @Djanghao in https://github.com/vllm-project/semantic-router/pull/1558

#### [v0.2.0](https://github.com/vllm-project/semantic-router/releases/tag/v0.2.0) — 2026-03-10
- [Bugfix] Fix getRecommendedModel to return real model names from config by @henschwartz in https://github.com/vllm-project/semantic-router/pull/933
- [CI] test(response-api): add E2E translation tests for Response API by @tao12345666333 in https://github.com/vllm-project/semantic-router/pull/881
- [Doc] Fix installation typo by @shernshiou in https://github.com/vllm-project/semantic-router/pull/965
- [CI] ci(e2e): add Response API K8s integration test workflow by @tao12345666333 in https://github.com/vllm-project/semantic-router/pull/882
- [CI/Build][Dashboard] Fix OpenShift config map paths and dashboard build by @nerdalert in https://github.com/vllm-project/semantic-router/pull/951
- [Doc] website versions multilingual for release v0.1 by @samzong in https://github.com/vllm-project/semantic-router/pull/925
- feat(vllm-sr): add dashboard support to Python CLI by @yehuditkerido in https://github.com/vllm-project/semantic-router/pull/960
- [Bugfix] Fix PII mapping path to match deployed model directory by @nerdalert in https://github.com/vllm-project/semantic-router/pull/970
- feat: re-enable EmbeddingGemma-300m support by @liavweiss in https://github.com/vllm-project/semantic-router/pull/816
- feat [llm-katan] Support running llm-katan on XPU Platform by @chaojun-zhang in https://github.com/vllm-project/semantic-router/pull/969
- [Misc] 🔧 chore(pre-commit): show file count instead of list by @samzong in https://github.com/vllm-project/semantic-router/pull/968
- [Misc] 🔧 chore(make): add deps.mk for func-e and unified external binary tool management by @samzong in https://github.com/vllm-project/semantic-router/pull/886
- feat(dashboard): add Python CLI config format support by @yehuditkerido in https://github.com/vllm-project/semantic-router/pull/1019
- feat(cli): add Podman container runtime support by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/982
- [Misc]: remove legacy Kustomize manifests in favor of Helm chart by @abdallahsamabd in https://github.com/vllm-project/semantic-router/pull/978

#### [v0.1.0](https://github.com/vllm-project/semantic-router/releases/tag/v0.1.0) — 2026-01-05
- feat: support auto-enable reasoning mode based on intention by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/1
- project: add bench and site owners by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/4
- project: add code of conduct by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/5
- Removed redundant / from code img by @tao12345666333 in https://github.com/vllm-project/semantic-router/pull/13
- project: add acknowledgements to huggingface-candle by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/28
- feat: implement batch classification API by @OneZero-Y in https://github.com/vllm-project/semantic-router/pull/24
- feat: Add comprehensive monitoring metrics for batch classification API by @OneZero-Y in https://github.com/vllm-project/semantic-router/pull/58
- feat: reasoning model controller by @tao12345666333 in https://github.com/vllm-project/semantic-router/pull/56
- feat: add test framework for classifier with dependency injection by @aeft in https://github.com/vllm-project/semantic-router/pull/57
- project: add vllm semantic router v0.1 roadmap by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/22
- feat: code polish on classifier by @yuluo-yx in https://github.com/vllm-project/semantic-router/pull/67
- feat: robust model name filter for DeepSeek by @tao12345666333 in https://github.com/vllm-project/semantic-router/pull/69
- project: add blog section by @Xunzhuo in https://github.com/vllm-project/semantic-router/pull/70
- feat(observability): structured JSON logs and event fields by @tao12345666333 in https://github.com/vllm-project/semantic-router/pull/66
- pricing: add currency label and change the metric name to llm_model_cost_total by @tao12345666333 in https://github.com/vllm-project/semantic-router/pull/80


### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [v0.4](https://github.com/vllm-project/semantic-router/milestone/6) _(milestone · due 2026-09-18 · 20/20 issues closed · 0 open PRs)_ — Current open-source stability gate. Scope is limited to accepted release-blocking security, correctness, configuration, and validation outcomes for supported surfaces.
## vllm-project/vllm (core)

Release page: [https://github.com/vllm-project/vllm/releases](https://github.com/vllm-project/vllm/releases)

### Shipped (what went in)

#### [v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0) — 2026-11-16
- **10 new models** (Mistral Large 4, MiniMax-M3.1-Flash, Nemotron-3.5-Transcribe, and more!)
- **Extensible KV cache is on by default:** vLLM sizes the KV cache from memory actually free after warmup, so most models get a bigger cache and more throughput - in most cases you should now **remove `gpu_memory_utilization`** from your configs.
- **Model Runner V1 is gone.** Model Runner V2 is now the only GPU runner.
- **Big speedups** on Blackwell and MI355X: up to 1.95× decode (Step5 on GB200), 1.6× throughput (GLM-5.3-Flash), 1.24–1.40× faster long-prompt TTFT (GLM-5.3).
- **Upgrade check:** default block size is now 64, ROCm 7.2 images are gone, and `huggingface_hub >= 2.0.0` is required. See [Before you upgrade](#before-you-upgrade).
- On CUDA and ROCm, the KV cache is sized from memory actually free **after** CUDA graph capture and warmup, not from an estimate (#56492).
- **Result:** a larger cache (e.g. MiniMax-M3 on H200: 433k → 672k tokens), so throughput is higher and TTFT lower at high concurrency.
- **Trade-off:** per-token decode latency can rise on some models (TPOT +6–18% on some H200 models at concurrency 128). Opt out with `--gpu-memory-utilization 0.9` or `--no-enable-extensible-kv-cache`.
- Hardened with fixes for allocator fragmentation, startup OOMs and KV connectors (#67296, #67485, #66731, #66523, #66197, #65137, #66605, #66674).
- Model Runner V1 is removed (#63373).
- Dual-batch overlap now runs on MRV2, including with speculative decoding and DCP (#61464).
- **Suffix decoding** runs on MRV2 with a GPU speculator; Arctic Inference is no longer needed (#60339).
- **Custom speculators:** declarative configs plus a `register_speculative_method` plugin API (#63205).
- **CUDA graphs** for MRV2 draft-model speculators (#60989).
- **Adaptive verification** works with XPress (#65175).

#### [v0.32.0](https://github.com/vllm-project/vllm/releases/tag/v0.32.0) — 2026-10-18
- **Structured decisions and generic parsers**: the new `POST /v1/systemone` endpoint answers `choice`, `noul` and `score` questions over a structured state (#59299), is served by default (#60677, #60696), and also runs on `Cloudflare/clef-omni` (#61064), `LiquidAI/d1-3B` (#60676) and DiffusionGemma (#60466). The new `hf` tool and reasoning parser (`--tool-call-parser hf`, `--reasoning-parser hf`) reads the checkpoint's `response_template`, so models that ship it need no model-specific parser (#58604, #58602), in both the Python and Rust frontends (#59005).
- **Low-precision KV cache everywhere**: NVFP4 KV cache now runs on SM8x and SM12x (#46963), SM90 (#60620) and with XQA decode on SM12x (#60452), and on MiniMax-M3 sparse attention on SM100 (#59300); GLM-5.x defaults to an FP8 KV cache on SM100, halving KV memory per rank with 2.3-5.5% more throughput at a 7-11% TTFT cost in the PR's benchmark (#60140, #60281); `fp8_ds_mla` on SM90 gives GLM-5.3-Flash up to 31% more output throughput (#59246); ROCm gains the 4-bit `ultraquant_4bit` KV cache with about 2x the density of FP8 (#57057).
- **Model Runner V2**: a GPU n-gram speculator with variable-length drafts (#40704), Elastic EP (#53934), pipeline parallelism with prefill context parallelism for MLA models (#59139), a stock torch.compile mode (#59079), and MRV2 is now the default on ROCm with the model-specific MRV1 exceptions removed (#56360).
- **Faster startup and serving**: `vllm download-kernels` installs FlashInfer's precompiled kernels (#58765); `vllm preload --preload-autotune` keeps the FlashInfer autotune table warm across restarts (#60085); a shared-memory tensor arena broadcasts large multimodal tensors to workers with one copy (#51207); tokenizers and processors load from the local snapshot (#60825); and with `--api-server-count` above 1 each connection goes to the least-loaded API worker, for 43-85% more req/s on short requests (Qwen3-0.6B, 32 input / 1 output tokens) in the PR's benchmark (#60723).
- **Model support**: new EmbeddingGemma 2 omni-modal embeddings (#60254), MiniCPM-V 4.7 (#58674) and Nemotron 3.5 ASR (#59827); video input in the Transformers modeling backend (#57441); GLM-5.3 sparse MLA index conversions reused across layers (3.5-3.9x on that kernel, #59464) and fused multi-step draft decode (13.3% at concurrency 1, #57443); HiSparse per-request residency caching for up to 58% more throughput on GLM-5.3-NVFP4 on B200 with long, fully GPU-resident contexts at high concurrency (#60083).
- **Security**: fixes for GHSA-4hhp-h66f-j5j7 (chat template resource exhaustion, #50300), GHSA-q97c-p368-75c4 (tokenizer `max_token_id`, #59491) and GHSA-frvg-qw88-hww9 (P2P ZMQ socket exhaustion, #51504); CORS no longer allows every origin by default (#61009); untrusted images are limited to raster formats (#60022); shared-memory multimodal cache handles are signed (#59357); and JSON schemas nested deeper than 64 levels are rejected (#60036).
- **Breaking changes**: Python 3.10 dropped (#60402); default CORS origins restricted (#61009); `transformers>=5.16.1,<5.20.0` and `tokenizers>=0.23.2` (#57387, #59796); torch.compile sequence parallelism and AsyncTP passes removed (#60517); cascade attention removed (#61126); `mamba_cache_mode="all"` removed (#58997); `max_tokens` no longer reserved from the context window (#57035); Responses API reasoning stream events renamed (#59652).
- **New models**: EmbeddingGemma 2 (`google/embeddinggemma-2`), an omni-modal text/image/audio/video embedding model, with unused modality encoders skipped through `--limit-mm-per-prompt` (#60254, #60289); MiniCPM-V 4.7 (#58674); Nemotron 3.5 ASR (`nvidia/nemotron-3.5-asr-streaming-0.6b`) complete-audio transcription; native realtime streaming is not yet supported (#59827); `Cloudflare/clef-omni` (#61064) and `LiquidAI/d1-3B` (#60676) on `/v1/systemone`; PLaMo 3 reasoning and tool parsers (#56575); and the zerank-2 reranker score template (#60415).
- **Transformers modeling backend**: video inputs (#57441), and Glm, Arcee, CWM, Mellum (#59679), GPT-NeoX, Phi, Seed-OSS and Jais2 (#59701) now served through it.
- **New model capabilities**: LoRA for BERT, RoBERTa and XLM-RoBERTa embedding models (#61033); Granite as an EAGLE3/DFlash target (#60855); Qwen3-ASR EAGLE3 (#52824); Sarvam MLA EAGLE3/DSpark with PP (#55902); GLM-5.3-Flash with the DFlash2 drafter (#56983); and MiniMax-M3 EAGLE3 at PP > 1 on MRV2 (#57197) with MTP sharing target embeddings under PP (#58648).
- **Sleep and RL**: sleep releases workspace scratch (up to 4.5 GiB/GPU, #59156) and KV-init state (about 4.6 GiB/GPU, #59158), opt-in `sleep_mode_offload_cudagraph` (#59160, #59523); token-level weight-version spans on outputs (#59582, #61070); weight-transfer communicators released without stopping inference (#61060); `--sleep-preserve-parameter-names 'draft.*'` (#61046); `modelexpress` weight-transfer backend (#58399); `POST /weight_checker` (#51350); weight-transfer metrics (#55781); `--enable-nccl-comm-suspend` releasing the MNNVL workspace (#59360); and `sleep(level=2)` keeping FP8 KV scales (#57163).
- **Startup and memory**: shared-memory tensor arena (`--enable-shm-tensor-arena`, on by default, #51207), Fast Start with PP (#55477), daemon-held weights counted against `gpu_memory_utilization` (#57298), autotune preload (#60085), local tokenizer snapshots (#60825), `sparse_mla_prefill_workspace_factor` saving several GiB at 1M context (#61023), cached memory reclaimed during weight loading (#57516), fewer Triton sampler warmup compiles (#58605), sharded state loader with PP (#52110), and `reload_weights` with Run:ai streamer (#58124).
- **Kernels and runtime**: MoE weighted-sum tuning (1.17-2.37x, #59731), flash-maxsim kernels for ColBERT/ColPali scoring (#40337), fallback detokenization with 69% less CPU at 32K tokens (#60497), faster KV block free queue (#60269), Triton kernels off `tl.make_block_ptr` (#60502), fusion passes restored under PyTorch 2.15 (#57299) and static FP8 quant fusion on recent torch (#61108).
- **Batch invariance**: custom all-reduce under `VLLM_BATCH_INVARIANT=1` (#58623), deterministic split-K LoRA shrink (#59377), every attention backend checked (#60271), SM120 TP configs (#58495), and ROCm support (#52231).
- **Observability**: `vllm:prompt_tokens_cached_by_source_total` (#56318), `vllm:num_requests_kv_fetch_by_stage` (#58874), `vllm:admission_rejections_total` (#55812), `vllm:watermark_requests` (#58715), `--custom-histogram-buckets` (#48867), a JSON log formatter via `LoggingConfig.formatter` (#58739), and per-session profiling controls (#57875).

#### [v0.31.0](https://github.com/vllm-project/vllm/releases/tag/v0.31.0) — 2026-10-05
- **DeepSeek-V4.1-Flash performance**: FlashMLA mega attention with the V4.1 NVFP4 compressed KV cache is now the SM100 default (#56935); DeepGEMM sparse MQA logits for the indexer (#56254) and Mega-Gate fusing the gate GEMM with expert selection (#56266); decoder boundaries fuse the TP all-reduce, mHC input preparation (#57643) and the MoE finalize (#58586); a fused small-batch WO-A with inverse RoPE and MXFP8 quant on SM100/SM103 (#58634); the MXFP8 `wo_b` GEMM fused with the sequence-parallel reduce-scatter (#57428); Engram `wkv` sharded across TP ranks (#58678) and Engram host tables shared across co-located DP replicas by default (#57651); encoder CUDA graphs for the vision tower (#56625); and SWA bounded replay that keeps the sliding-window KV out of prefix caching (#56227).
- **Fast restart**: the new `vllm preload` CLI launches the weight-cache daemon that keeps post-quantized weights resident in GPU memory across engine restarts (#56680), now with data parallelism (#57386), MTP draft models (#57312), a `/health` endpoint (#58552) and a readiness wait (#58370). Experimental initialized-engine snapshots (`vllm snapshot create/restore`) use CRIU to restore a fully initialized TP1 engine (#51360).
- **Model Runner V2 and speculative decoding**: draft-model speculative decoding (#43091) and custom logits processors (#56497) on Model Runner V2; the new LiLiCorr drafter (#57934); async scheduling for DFlash (#58065) with the context K/V precompute captured in the draft CUDA graph (#57632); DSpark adaptive verification for Gemma4 (#57263) and variable-length decode for Kimi-K3 (#52988); a DCP target with a non-DCP DSpark draft (#56723); and MoE memory now counted during MRV2 profiling, avoiding OOMs on WideEP deployments (#57270, #58411).
- **Large scale serving**: MoonEP balanced EP all2all backend via `--all2all-backend moonep` (#52101), prefill context parallelism with data parallelism (#57075), a low-SM multimem reduce-scatter for SM100/SM103 (#55072), DeepEPv2 with sequence parallelism (#57210) and EPLB with shared-expert overlap (#57236), a sharding-aware NCCL M2N weight-transfer backend for RL (#51520), and KV offloading back-pressure detection (#50045).
- **Scheduling controls**: `--max-num-active-seqs` caps RUNNING admission independently of `max_num_seqs` (#56758), `--long-prefill-token-threshold` now adapts to the number of waiting prefills instead of chunking a lone request (#57951, #58459), the waiting queue was reworked so requests already holding KV blocks are scheduled first (#58947), and the KV connector + MTP deadlock under KV pressure was fixed (#57104).
- **HiSparse hardening**: MTP verification rows resolved with a union residency kernel (#59235), MTP acceptance collapse under FULL graphs fixed (#59309), no GPU pages without host backing (#59036), a chunked-prefill preemption livelock fixed (#59494), KV cache sized from the groups HiSparse allocates (#59450), and host prefix publication and GPU prefix adoption fixes (#59007, #59282).
- **Security**: per-request `mm_processor_kwargs` and `media_io_kwargs` are rejected unless `--trust-request-mm-kwargs` is set (#58830); prefix-cache extra keys are tagged by source so a LoRA name and a `cache_salt` can no longer collide (#51899), and the LoRA path is part of the block hash (#59335); stale multimodal receiver-cache entries can no longer replace fresh payloads (#57833).
- **Breaking changes**: per-request multimodal kwargs gated (#58830); `tokenizer_mode="slow"` removed (#58545); `--enable-mamba-fine-grained-prefix-cache` renamed to `--enable-mamba-shared-prefix-checkpoint` (#57382); online quantization through `quantization="fp8"` replaced by the `fp8_per_tensor` shorthand (#53585) and Quark silent online quantization removed (#51800); the AllSpark INT8 W8A16 backend removed (#58001); `--enforce-eager` now also disables JIT kernel warmup (#58197); XPU graphs enabled by default with `VLLM_XPU_ENABLE_XPU_GRAPH` removed (#51600).
- **Multimodal**: Triton `mm_input_norm` kernel (#56798, #56711), raw pixels kept through the DP-sharded ViT path (#56872), Qwen2.5-VL video fps honored for temporal M-RoPE (#47736), Whisper and Qwen2-Audio clips longer than 30s (#57769, #56912), Mistral3 placeholder grid (#53758), Idefics3 unsplit patches (#48760), Ovis2.5 tokens (#52623), Aria expert weights (#57487), MiMo-V2.5 fused FP8 `qkv_proj` sharding (#57508), Gemma4 `AutoWeightsLoader` (#55911) and buffer scalars (#54213), Gemma4 FP8 KV with FA4 at head dim 512 (#53175), Laguna RoPE (#57189), Mistral-Large-3 accuracy regression (#57563), malformed EXIF (#56527, #57234), JinaVL labels (#57347), Sarvam MLA routing with FP32 router logits (#56034), fused CohereASR attention scores (#55190), and fused DFlash2 grouped convolution (#55960).
- **LoRA**: Nemotron VL language models (#56231), ModernBert (#57148), VoyageQwen3 embeddings (#57708), RoBERTa sequence classification (#58884), and `modules_to_save` sequence-classification heads (#53555) with per-adapter `num_labels` (#57766).
- **Scheduler**: `--max-num-active-seqs` (#56758), adaptive `--long-prefill-token-threshold` (#57951, #58459), `skipped_waiting` replaced by a KV-holding waiting queue (#58947), atomic admission of `n > 1` requests (#53936), KV connector + MTP deadlock (#57104), a throughput cliff when `max_num_seqs` is not a multiple of 8 (#57355), streaming continuations keeping logprobs and refreshing max tokens (#57447, #57676), a resumable request + async scheduling race (#58259), and a non-blocking structured-output grammar poll (#55931).
- **Startup and memory**: parallel Triton warmup compilation (#58582), JIT warmup disabled under `--enforce-eager` (#58197) unless fault tolerance is on (#58593), DeepGEMM warmup reusing the MoE workspace (#57268), allocator fragmentation no longer shrinking the KV cache during profiling (#58430), sparse prefill buffers reserved before KV sizing (#57575), stale FlashMLA workspace views released (#56902), DeepGEMM FP8 workspace halved (#53914), shared Marlin/Humming workspaces (#57421), FlashInfer BF16 MoE weights converted in place (#54699), UniProc startup threads bounded by the CPU quota (#58946), and runtime threads set before profiling (#55891).
- **Batch invariance**: breakable CUDA graphs without torch.compile by default under `VLLM_BATCH_INVARIANT` (#57586), sequence parallelism and async TP disabled (#56377), and NCCL 2.31 collectives kept enabled (#58179).
- **Sleep and RL**: `release_kv_cache_memory()` frees only KV cache memory (#44890), `--sleep-preserve-parameter-names` retains frozen weights across level-2 sleep (#57891), NCCL M2N weight transfer (#51520), dense DP weight updates by DP index (#56950), allocator config kept when toggling expandable segments (#57982), and cache reset failures propagated during sleep (#54581).
- **Fast restart**: `vllm preload` (#56680), DP (#57386), MTP drafts (#57312), readiness wait (#58370), `/health` (#58552), ModelOpt MXFP8 pre-processed weights (#57316), and initialized-engine snapshots (#51360).

#### [v0.30.0](https://github.com/vllm-project/vllm/releases/tag/v0.30.0) — 2026-09-22
- **New models**: DeepSeek-V4.1-Flash (#56214, #56228, #56208) with the whole KV stored in MXFP8 through the FlashMLA V4.1 record on SM100 (#56893), DeepGEMM Mega-mHC (#56962), and async Engram prefetch with Engram DP sharding (#56512); DeepSeek-V4-Flash-Vision-Exp (#54566), also on ROCm (#55107) and with LoRA (#55897); GLM-5.3-Flash (#53906) with EPLB (#55119); K2-Horizon (#55063); Cohere Compass (#54774); Bailing V3 VL (#55921); Nanbeige4.2 via the Transformers backend (#56071); and a DeepSeek-V4 CPU backend with AVX512/AMX sparse MLA, indexer, mHC and compressor kernels (#55355).
- **Fast Start**: a persistent per-GPU weight-cache daemon holds post-quantized, TP-sharded weights in GPU memory so restarting engines map them over CUDA IPC with `--load-format ipc_cache` instead of reloading from disk (#54921), now covering FP4 checkpoints (#55465) and multi-node TP (#55468).
- **Watermarking**: Gumbel-max watermarked generation and detection with a keyed PRF, per-request opt-out and an example detection endpoint (#54053); dual-key Gumbel-max makes it compatible with speculative decoding (#56122); the Rust frontend forwards the per-request controls (#56338).
- **HiSparse**: a host-resident tier for sparse-MLA decode that spills KV pages to pinned host memory under GPU pressure and serves top-k misses from a per-request GPU hot buffer, enabled through `HiSparseConnector` (#53781), with Prometheus counters (#56061), a host cache shared across TP ranks (#56629), and the attention config inferred from the connector (#57041).
- **Model Runner V2**: dual-batch overlap in eager mode (#50945) and with FULL CUDA graphs for microbatched steps (#51700); MTP (#46994) and EAGLE3/DFlash/DSpark (#50514) speculative decoding under pipeline parallelism; adaptive verification for every draft-model speculator through an online acceptance estimator (#52228); gc frozen during graph capture, cutting capture from 12s to 2s and engine init from 28.9s to 8.2s on H200 (#54646); `--return-sampling-mask` compacted on GPU, fixing an about 2x RL step-time regression (#54901).
- **Qwen3.8-Flash-Next performance**: separate prefill and decode QSA indexer kernels (#54513), fused PLE kernels (#54517), FP8 indexer cache (#54890), padded-index skipping in sparse GQA (#54873), fused PLE residual and QSA output gate (#55309), UVA PLE offload and Engram tensor parallelism via `--engram-config` (#54371), and torch.compile removed from the NVIDIA implementation so FP8 fits on a single GB300 (#55272).
- **Kimi K3 performance**: native CUDA AttnRes default on SM100 (#54261), KDA mixed-batch gather/scatter removed (5.2-7.7% E2E throughput, #56159), grouped FP8 MLA cache insertion (4-6x kernel speedup at small batch, #55356), DSV3 low-latency GEMM on strided tensors (12-81% kernel speedup, #54565), overlapped TP8 KDA projections (#54697), FlashInfer KDA kernels (#55364), internal prefix checkpoints with partial prefix caching and speculative decoding (#53614), and symmetric DCP disaggregation for hybrid Mamba models (#55531).
- **Large scale serving**: PCP+DCP on sparse-MLA models (#56157), PCP with single-module MTP and replicated DSpark (#56107) and decode-only FULL CUDA graphs (#53867), Elastic EP reusing CUDA graphs across reconfiguration (#54985), an opt-in FlashInfer PCIe IPC all-reduce for NVLink-less boxes (#53576), DeepEP v2 async finalize overlapping shared experts with combine (#52781), Mooncake Store heterogeneous TP sharing (#53129), a KVCR secondary-tier adapter (#53624), and encoder-cache sharing over NIXL (#47941) and Mooncake (#41567).
- **Quantization**: targeted online quantization through `quantization_config.targets` (#51285) and on partially pre-quantized checkpoints from any quant method (#51392), W4A16 DSA with the `nvfp4_fp8_ds_mla` KV cache (#51724), FlashInfer CuTeDSL NVFP4 W4A16 default over Marlin on SM100/103 (#53014), NVFP4 in the torch linear backend (#53319), per-quantization linear backend overrides (#51204), AutoRound 2/3/5/6/7-bit on CUDA (#52890), and DeepSelect top-k for the DSA sparse indexer (#56464).
- **Breaking changes**: scale-out endpoints are opt-in on plain `vllm serve` via `--enable-scale-out`, replacing `VLLM_ENABLE_SCALE_OUT_ENDPOINTS` (#54579, #55176); GPTQ activation ordering (`g_idx`) removed (#54809); items deprecated for 0.29 removed, including the `VLLM_PREFIX_CACHE_RETENTION_INTERVAL` and `VLLM_MM_HASHER_ALGORITHM` env vars (#55353); the `all` Mamba cache mode deprecated (#55041); `python -m vllm.entrypoints.grpc_server` deprecated in favor of `vllm serve --grpc` (#56746); YaRN aligned with Transformers so vendor YaRN aliases no longer re-scale `max_model_len` (#56446).
- **New models**: DeepSeek-V4.1-Flash (#56214, #56228, #56208), DeepSeek-V4-Flash-Vision-Exp (#54566) with ROCm support (#55107) and LoRA (#55897), GLM-5.3-Flash (#53906), K2-Horizon with its reasoning and tool parsers (#55063), Cohere Compass (#54774, #55949), Bailing V3 VL with MTP (#55921), Nanbeige4.2 via the Transformers backend (#56071), and a DeepSeek-V4 CPU backend (#55355).
- **DeepSeek-V4.1-Flash**: whole KV in MXFP8 through the FlashMLA V4.1 record on SM100 (#56893), Mega-mHC from the DeepGEMM fork (#56962), mHC post block folded into the delayed pre projection (#56633), Triton-fused input metadata preparation (#56562), async prefetch for CPU-offloaded Engram lookups and Engram DP sharding (#56512), DSpark draft states collapsed before the SP all-gather (#56903), DSpark drafter no longer inheriting uninitialized EPLB state (#56387), XGrammar V4.1 schema constraints for strict tool parameters (#56408), Responses text parts (#56299), and image sentinel padding scoped to the Vision-Exp checkpoint (#56554).
- **GLM-5.3-Flash**: EPLB support (#55119), FlashKDA for KDA chunked prefill (1.7-3.8x faster than the Triton chunk path, #55737), dense and masked-MHA sparse prefill for the NoPE (256, 0, 256) layout (#55738), decode hot-path cleanups removing per-layer copies and a duplicate router GEMM (#55736), and the `glm5next` NVIDIA subtree now packaged in wheels (#55214).
- **Transformers backend**: attention found with a fuser and vLLM's layer attached to it (#54941), generic merged-column linear fusion (#55301), QKV fuser for Gemma4 (#55690), all vocab embeddings replaced including Gemma 3n/4 per-layer tables (#54760, #55083), and attention sinks applied (#52156).
- **Speculative decoding for models**: EAGLE3 for Sarvam MLA (#53052), Nemotron-H MTP with a separate, possibly quantized lm_head (#54574), NVFP4 DSpark gathered top-k projection for quantized Markov heads (#55713), Qwen3.5/3.6 multimodal MTP resolving `n_predict` from the text config (#55369), Qwen3 DSpark padded-vocab drafts (#55133), and GLM-OCR MTP weight loading (#49869) and position masking under CUDA graphs (#56447).

#### [v0.29.0](https://github.com/vllm-project/vllm/releases/tag/v0.29.0) — 2026-09-09
- **Model Runner V2 is now the default for all models** (#53183), completing the rollout that began with pooling models (#48290). MRV2 also gained CUDA graph memory profiling for KV cache auto-sizing (#53306), batch-sharded sampling that cuts per-step logits memory by 1/TP (#50465), prompt embeds (#42963), `extract_hidden_states` speculation (#49811), padded FULL cudagraph dispatch for uniform decode under spec decode (#53407), and DP-sync skipping before EAGLE/MTP draft prefill (#53694). MRV1 remains in use for a few ROCm models and features MRV2 does not yet support.
- **New models**: Hy4-preview, Tencent's 770B/49B-active MoE with Gated DeepSeek Sparse Attention and native MTP (#54160); Qwen3.8-Flash-Next with BF16/FP8/NVFP4 and MTP (#53896); GraniteSWA and GraniteMoeSWA (#52706); NemotronH_Omni_Reasoning_V3 with MTP (#52929, #53121); Kimi K3 NVFP4 checkpoints (#53132).
- **Kimi-K3 and DeepSeek V4 performance**: fused MXFP4 top-k finalization in the K3 latent tail (about 5% E2E latency, #53152), K3 Mamba metadata preparation in one Triton launch (6.6-7.6x kernel speedup, #52388), tuned Hopper low-latency GEMM (#54088) now also dispatched on SM100 (#53534) and used for `eh_proj` (12.9-25.2% kernel speedup, #53942), GEMM-RS extended to GEMM-AR (#53053), MLA gate merged into the QKV-A projection (#54015), K3 DCP with DSpark (#52188) and DCP partial prefix cache hits (#50493); DeepSeek V4 shared experts fused into MegaMoE (#53040), adaptive top-k width re-landed (#52823), a native SwiGLU clamp kernel for Humming MoE (#53685), and an opt-in FlashInfer `moe_ep` expert backend (#49636).
- **Speculative decoding**: per-request acceptance stats in OpenAI API responses via `--per-request-spec-decode-metrics` (#48915), adaptive verification extended to logprobs (#52242), SM100 sparse MLA for GLM-5.2 (#52783) and DeepSeek V4 on SM90 (#52795), Qwen3-Omni DSpark drafts (#52560), PLaMo3 EAGLE-3/DFlash (#54239), and DFlash2 loading from speculators format (#53797).
- **RL weight sync**: a new `sharded_rdt` P2P backend where each worker pulls only its TP/EP slice over NIXL or Ray Direct Transport (#43375), rank-local IPC weight updates (#52497), sparse checkpoint-coordinate updates through native weight loaders (#50723, #53751), and routed expert loading for gpt-oss (#52209).
- **Mamba prefix caching**: internal prefill checkpoints deliver a 9%-25% TTFT improvement (#52789); `prefix_cache_retention_interval` is now a CLI argument defaulting to 0 (#52216), with dense retention automatically restored for hybrid models using EAGLE/MTP (#55760, #55861).
- **New defaults**: FlashInfer all-reduce enabled by default for TP CUDA groups, opt out with `VLLM_ALLREDUCE_USE_FLASHINFER=0` (#52998); prefix-cache `NONE_HASH` is deterministic by default so distributed KV cache users no longer need to pin `PYTHONHASHSEED` (#51875); new `--max-num-queued-reqs` / `--max-num-queued-tokens` admission-control flags (#49445).
- **Breaking changes**: ten deprecated model architectures removed (#53608); FlexOlmo, Olmo3 and Hunyuan V1/VL migrated to the Transformers modeling backend (#53615); PyAV video decoder backend removed (#54231); `python -m vllm.entrypoints.openai.api_server` deprecated in favor of `vllm serve` (#52131); `VLLM_TEST_FORCE_FP8_MARLIN` (#52182) and `VLLM_ROCM_USE_AITER_FP4_ASM_GEMM` (#53141) removed.
- **New models**: Hy4-preview (#54160), Qwen3.8-Flash-Next (#53896), GraniteSWA and GraniteMoeSWA via the existing Granite implementation (#52706), NemotronH_Omni_Reasoning_V3 (#52929) with MTP for Nemotron VL models (#53121), bidirectional attention for DeepSeek-backbone embedding models (#52948), FP8 ModernBERT (#53101), and Kimi K3 NVFP4 checkpoints (#53132).
- **Weight loading**: weight tying now inspects the checkpoint so a real `lm_head` is loaded even when the config claims tied embeddings (#51665, #53170).
- **Model Runner V2**: default for all models (#53183) and pooling models (#48290), CUDA graph memory reservation (#53306), batch-sharded sampling (#50465), prompt embeds (#42963), `extract_hidden_states` (#49811), padded FULL cudagraph dispatch (#53407), DP-sync skipping for drafts (#53694), decoupled draft/target gumbel noise streams (#54282), encoder-only path split out (#53176), and memory released correctly on shutdown and sleep (#53508, #54246, #54162, #53955, #53682).
- **RL workflows**: `sharded_rdt` P2P weight sync (#43375), rank-local IPC updates (#52497), sparse checkpoint updates (#50723, #53751), gpt-oss routed expert loading (#52209), stable DeepSeek V4 mHC broadcast buffers across weight sync (#52626), and packed weight transfer stream reuse capping reserved-memory waste (#52951).
- **Determinism**: `trace_decode_token_ids` for deterministic decode replay (#46701), per-arch tuned batch-invariant matmul configs (about 3x decode kernels on RTX 4090D/H20, #53247), Blackwell autotuning with 33.6% E2E latency reduction (#53649), deterministic MoE combine under DP+EP (#45683), and `fuse_allreduce_rms` disabled under batch invariance (#51292).
- **Kernels**: fused embedding kernel (#53677), FA4 re-enabled for head_size=256 on Blackwell (#52980), vectorized sparse MLA mask loads (#52217), masked MHA prefill for GLM-5 head dimensions (#53785), GLM-5.2 sparse MLA Q concatenation fused with head padding (#53878), fused QK-norm + partial MRoPE + gate for Qwen3.6 (#52676), FlashInfer CuTeDSL BF16 low-latency GEMM as opt-in `--linear-backend flashinfer_cutedsl` (#50572), replicated embedding and norm fusion for DSV3 flat models (#48484), standardized fused shared-expert selection (#51695), GPT-OSS MoE topk metadata reuse (#45457), tuned cooperative topk (#53382), and tuned FP8 fused_moe for Qwen3.5 on L40S (+7%, #53819).
- **Elastic EP**: reduced eager-mode reconfiguration downtime (#51885), AOT cache reuse preserved during scaling (#53378), and scale-below-minimum rejected (#52702).

#### [v0.28.0](https://github.com/vllm-project/vllm/releases/tag/v0.28.0) — 2026-08-26
- **Kimi-K3 performance push**: a major optimization effort for Kimi-K3 across the stack — Decode Context Parallel (DCP) support (#50484), fused FlashKDA decode and prefill kernels (#50654, #51311, #52458), SiTU activation support for MegaMoE (#50510), GEMM-RS for sequence parallelism (#52079), combined all-gathers with 1.5~3x kernel-level speedup (#51070), an adaptive speculative token budget delivering ~60% better DSpark TTFT (#51725), and optional shared-expert sharding saving ~17 GiB of memory per GPU (#50912). Kimi-K3 also now runs on ROCm with the V2 model runner (#51653).
- **DeepSeek V4**: sparse MLA now works end-to-end for plain decode, MTP, and DSpark speculative decoding (#51538), joined by AMD Quark NVFP4 support (#47972), reasoning-effort prompts and mappings (#50580), sparse top-k metadata kernel optimizations (#52084, #51967), narrowed eager CUDA graph regions (#51430, #52401), and ROCm enablement on gfx11 and gfx950 (#47017, #52212).
- **Speculative decoding advances**: DFlash2 with local convolution and a candidate selector (#52816), DSpark confidence-scheduled verification (#47808), and async scheduling auto-enabled for draft models (#48341).
- **Model Runner V2 maturation**: E/P/D disaggregation (#38390), weight offloading (#51413), multi-layer MTP KV cache support (#50062), encoder CUDA graphs (#49852), decoder token-wise pooling (#50931) plus Transformers pooling models (#52425), attention-free models (#52374), and `thinking_token_budget` support (#46727).
- **Tiered KV cache offloading**: disk offloading support (#49644), out-of-tree secondary tier managers via `module_path` (#51007), partial secondary-tier load results (#50321), tiering metrics (#48798), and a canonical CPU layout for parallelism-agnostic offload (#48414).
- **Rust frontend & gRPC**: a standalone renderer (#50289), multimodal image inference over gRPC (#50368), explicit data-parallel rank routing (#51178), and RL lifecycle control (#51316), with protobuf schemas now published to Buf (#51276).
- **New defaults**: `max_num_batched_tokens` raised from 8192 to 16384 (#51726), prefix caching enabled by default for Mamba models (#50991), and the Blackwell CUDA graph capture default raised to 1024 (#49390).
- **Breaking changes**: bitsandbytes support migrated to an out-of-tree plugin (#43529); Transformers bumped to 5.15.0 (#51668); the deprecated `calculate_kv_scales` runtime KV scale calculation was removed (#49389); `override_attention_dtype` was removed (#48684).
- **New models**: Muse Glimmer (#51655), Ling 3.0 Flash with BF16, MTP, and parser support (#51045) plus an FP8 variant (#51265) and hybrid MXFP4 routed experts (#52114), Dots3 NOTE native multimodal support (#51255), and Interns2mobius (#51149).
- **Transformers modeling backend**: MLA support (#48250), hardware-agnostic model definition (#49458), fully generalized input embedding handling (#51247), logit softcapping (#52173), and a hardened multimodal path (#51408, #51657).
- **LoRA**: vision tower LoRA for Gemma4 (#42662), tower/connector LoRA for Keye (#51780) and Ultravox (#48215).
- **Vision encoders**: ViT full CUDA graph for Kimi-K2.5 (#50929) and Ernie-4.5-VL (#45254, #51461), torch.compile for the Qwen3-VL encoder (#40116), and long-blocking H2D copies avoided in ViT (#51841).
- **MoE**: extended EPLB support for Mistral Large 3 and additional MoE backends (#48355), CuTe DSL skinny GEMM extended to GLM-5.2 (#49791).
- **Speculative decoding coverage**: EAGLE3 support declared on KimiLinear (#52171), Qwen3.6 dSpark acceptance coverage (#51310).
- **Correctness**: MiniMax-M3 NVFP4 inference (#48929) and compressed-tensors FP8 MoE SwiGLU params (#46845), Gemma3n/Gemma4 variable-length audio batch padding (#50958), Gemma 4 compatibility with the upcoming Transformers version (#49797), and a Qwen3-Omni crash on video without an audio track (#48420).


### Next community release (planned)

**Release candidates / trains in flight**
- [v0.33.0rc3](https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3) (2026-11-02)  - **New models**: Reflection Beam-1.0 (501B MoE, 23B active) with its DFlash2 drafter (#62074), Yandex AliceAI-Foundation-80B-A3B (#57963), Recursive Flint (40B MoE, 2.5B active) (#62938), Muse Spark Open (#61879), Step-5 Preview (#61727, #63147), NVIDIA Alpamayo 2 Super (#62957), Nemotron-Labs Dory1.0-4B (#60149), Nemotron Parse 3.5 (#61651), MiniCPM-OCR 1.0 (#63095), Domyn Edge (#62544) and the ColUltraVBERT visual document retriever (#62237).
  - **PyTorch 2.14**: vLLM is upgraded to PyTorch 2.14.0, with torchvision 0.29.0 and Triton 3.8.0 (#52183).
  - **CUDA 12.9 dropped**: release wheels and images are CUDA 13.0 only. The CUDA 12.9 wheels and the `-cu129` / `-cu129-ubuntu2404` images are no longer published (#62575); use the default CUDA 13.0 artifacts instead.
  - **libtorch ABI stable CUDA wheel**: the CUDA wheel is now ABI stable with libtorch.
  - **AWS EFA image**: a new `vllm/vllm-openai:v0.33.0-efa` image (x86_64 and aarch64) bundles the AWS EFA libraries and the EFA build of the Mooncake transfer engine, for KV transfer and multi-node serving on EFA-enabled EC2 instances (#58768).
  - **`vllm/vllm` image alias**: every release image is now also published under the shorter `vllm/vllm` name, e.g. `vllm/vllm:v0.33.0`, `vllm/vllm:v0.33.0-efa` and `vllm/vllm:v0.33.0-rocm`.

**Milestones, roadmaps & open RFCs feeding the next drop**
- [v0.35.0 cherry picks](https://github.com/vllm-project/vllm/milestone/42) _(milestone · due TBD · 0/0 issues closed · 6 open PRs)_- [#71273 [Tracking] Context Parallelism (PCP / DCP) Feature Parity & Performance Roadmap](https://github.com/vllm-project/vllm/issues/71273) _(roadmap · roadmap)_ — ## Overview

This issue tracks remaining **Context Parallelism (PCP / DCP)** capability gaps, feature-combination parity, validation coverage, and performance optimizations on MRV2 (`main` baseline...- [#44280 [Roadmap] Rust Frontend Feature Parity](https://github.com/vllm-project/vllm/issues/44280) _(roadmap · roadmap)_ — ## Motivation

The Rust frontend has landed in the vLLM repository as a drop-in alternative to the Python API server process. It is enabled through `VLLM_USE_RUST_FRONTEND=1` and uses the existing ...- [#61024 [Roadmap] vLLM Roadmap Q4 2026](https://github.com/vllm-project/vllm/issues/61024) _(roadmap · roadmap)_ — In [#32455](https://github.com/vllm-project/vllm/issues/32455), we broke down vLLM's goals into various special interest groups (SIGs). Building on the [Q3 roadmap](https://github.com/vllm-project/...- [#48633 `NixlPushMode` Roadmap - Reliability Issue Inventory](https://github.com/vllm-project/vllm/issues/48633) _(roadmap · roadmap)_ — List of planned enhancements and fixes for the `NixlPushModeConnector`, aimed at solidifying the implementation for large-scale operational deployments and for use behind an orchestration layer (ll...- [#48193 [Roadmap] Weight-loading-bound startup](https://github.com/vllm-project/vllm/issues/48193) _(roadmap · roadmap)_ — The goal is to prepare a serving configuration once, then activate additional compatible replicas in roughly the time needed to make their weights usable, with a small, measured remainder. Preserve...- [#69789 [Tracking Issue] HY4 / HY4-Flash support and performance roadmap](https://github.com/vllm-project/vllm/issues/69789) _(roadmap · roadmap)_ — ## Overview

This issue tracks support, correctness, performance, and deployment work for HY4 and HY4-Flash in vLLM, consolidating completed work and ongoing PRs.

Status below is as of November 25...- [#61423 [RFC]: Re-evaluate per-iteration metrics as a foundation for orchestrator observability](https://github.com/vllm-project/vllm/issues/61423) _(rfc · open RFC/proposal)_ — ## Motivation

Orchestrators such as NVIDIA Dynamo need consistent observations of scheduled work and execution time, as described in [#38760](https://github.com/vllm-project/vllm/issues/38760) and...- [#58697 [RFC]: Shared JSON Schema structure for structured-output checks and transformations](https://github.com/vllm-project/vllm/issues/58697) _(rfc · open RFC/proposal)_ — This RFC describes the target design. Illustrative interfaces below are not implemented APIs.

## Motivation

The core problem is that vLLM's pre-compilation JSON Schema checks and configuration-dr...- [#52113 [RFC]: Session-Aware KV Cache Hints for Agentic Workloads](https://github.com/vllm-project/vllm/issues/52113) _(rfc · open RFC/proposal)_ — ### Motivation.

Agentic applications often know more about future KV cache reuse than the inference engine:

- a child agent is waiting for a tool and will probably resume soon;
- several agents s...- [#69844 [RFC][Multimodal]: Preemptible vision encoding via zero-cross-frame micro-chunking and layer-boundary yields on colocated GPUs](https://github.com/vllm-project/vllm/issues/69844) _(rfc · open RFC/proposal)_ — ### Motivation

In vLLM V1, LLM prefill is chunked via `max_num_batched_tokens` to bound decode inter-token latency (ITL). However, vision encoding remains atomic per multimodal item (`vllm/v1/core...- [#69928 [RFC]: NixlConnector: KV block metadata pool for transfer content validation](https://github.com/vllm-project/vllm/issues/69928) _(rfc · open RFC/proposal)_ — ### Motivation.

This RFC proposes a **KV block metadata pool** for `NixlConnector`. Each KV
data block gets a small metadata entry that records which content it holds
(its prefix-caching block has...- [#70892 [RFC]: Decouple expert-load visibility from EPLB](https://github.com/vllm-project/vllm/issues/70892) _(rfc · open RFC/proposal)_ — ### Motivation.

- EPLB owns placement and rebalancing. Balancedness logging is configured and
  collected by EPLB, so it is unavailable when EPLB is off and follows its
  rearrangement cadence whe...- [#70766 [RFC]: A fast Hopper path for 4-bit KV caches (UltraQuant falls back to Triton on NVIDIA): NVFP4 decode kernel in FlashInfer, thin backend wiring in vLLM](https://github.com/vllm-project/vllm/issues/70766) _(rfc · open RFC/proposal)_ — ### Motivation.

**UltraQuant is fast on AMD only.** vLLM's 4-bit KV-cache option `ultraquant_4bit` (#57057) has its fast decode
kernel only on AMD gfx950 (FlyDSL, scaled MFMA with hardware block s...- [#70539 [RFC]: Landing QuACK kernels in vLLM](https://github.com/vllm-project/vllm/issues/70539) _(rfc · open RFC/proposal)_ — ### Motivation.

Use QuACK's fused GEMM epilogues in vLLM's dense MLPs: replace `GEMM → SiLU-and-mul (→ quantize)` with one QuACK gated GEMM for batches above a token threshold. Also add a QuACK W4...
## vllm-project/DeepGEMM (watch)

Release page: [https://github.com/vllm-project/DeepGEMM/releases](https://github.com/vllm-project/DeepGEMM/releases)

### Shipped (what went in)

_No stable releases stored yet. Run fetch / releases with a GitHub token._

### Next community release (planned)

**Release candidates / trains in flight**
- [archive/dev-pre-squash](https://github.com/vllm-project/DeepGEMM/releases/tag/archive/dev-pre-squash) (2026-10-10)

## vllm-project/afd-plugin (watch)

Release page: [https://github.com/vllm-project/afd-plugin/releases](https://github.com/vllm-project/afd-plugin/releases)

### Shipped (what went in)

_No stable releases stored yet. Run fetch / releases with a GitHub token._

### Next community release (planned)

**Release candidates / trains in flight**
- [v0.34.0rc1](https://github.com/vllm-project/afd-plugin/releases/tag/v0.34.0rc1) (2026-12-01)  - **Runtime upgrade:** Aligns GPU and Ascend backends with vLLM `0.34.0` (`62d4bc3c`) and vLLM-Ascend `7dcdb690` (CANN 9.3.0), removes vLLM 0.32 compatibility shims, and uses native device selection for microbatch threads. ([#654](https://github.com/vllm-project/afd-plugin/pull/654), [#655](https://github.com/vllm-project/afd-plugin/pull/655), [#656](https://github.com/vllm-project/afd-plugin/pull/656))
  - **Standalone FFN services (GPU & NPU):** Adds `python -m afd_plugin.ffn_faas serve` to run routed experts without a full vLLM Worker, EngineCore, scheduler, or KV cache—supporting Ascend CAM DeepSeek-V4 Flash W4A8 and GPU DeepEP M2N Qwen3 / Qwen3.6 MoE. See the [GPU](https://github.com/vllm-project/afd-plugin/blob/v0.34.0rc1/docs/gpu/STANDALONE_FFN_SERVICE.md) and [NPU](https://github.com/vllm-project/afd-plugin/blob/v0.34.0rc1/docs/npu/STANDALONE_FFN_SERVICE.md) standalone service guides. ([#490](https://github.com/vllm-project/afd-plugin/pull/490), [#578](https://github.com/vllm-project/afd-plugin/pull/578))
  - **GPU M2N and transports:** Adds Qwen3.5/3.6 MoE routing over DeepEP M2N, flexible multi-pod placement, vLLM-bundled DeepGEMM (removing the external DeepGEMM dependency), afdEP-comm's role API, selectable M2N transport backends, and the initial NVSHMEM symmetric window / CUDA transport extension (`_C_gpu_async`). ([#555](https://github.com/vllm-project/afd-plugin/pull/555), [#586](https://github.com/vllm-project/afd-plugin/pull/586), [#588](https://github.com/vllm-project/afd-plugin/pull/588), [#657](https://github.com/vllm-project/afd-plugin/pull/657), [#666](https://github.com/vllm-project/afd-plugin/pull/666), [#634](https://github.com/vllm-project/afd-plugin/pull/634))
  - **Ascend NPU execution and A5 support:** Adds Pull-based MegaMoE execution for A3 Async CAM, native Attention target and DSpark draft decode graphs, shared-expert DP on DeepSeek-V4 Async CAM, Attention-side BF16/MXFP8 routing with native DBO in sync CAMP2P, Ascend 950 compact MTE `afd_async` operators, and experimental A5 `CAMAsyncMegaAFDConnector` integration. See the [CAM async Mega guide](https://github.com/vllm-project/afd-plugin/blob/v0.34.0rc1/docs/npu/CAM_ASYNC_MEGA_CONNECTOR_USER_GUIDE.md). ([#517](https://github.com/vllm-project/afd-plugin/pull/517), [#545](https://github.com/vllm-project/afd-plugin/pull/545), [#503](https://github.com/vllm-project/afd-plugin/pull/503), [#506](https://github.com/vllm-project/afd-plugin/pull/506), [#627](https://github.com/vllm-project/afd-plugin/pull/627), [#642](https://github.com/vllm-project/afd-plugin/pull/642), [#603](https://github.com/vllm-project/afd-plugin/pull/603))
  - **Architecture, E2E, and documentation:** Unifies GPU and Ascend MoE runners through vLLM's `FusedMoEFactory` and `AFDConnectorFactory`, refactors E2E suites into model-owned Cases with decode-only recipe benchmarking and weekly M2N CI, retires the DeepSeek-V2 Async CAM path and outdated V3.2 recipes, and consolidates repository documentation. ([#561](https://github.com/vllm-project/afd-plugin/pull/561), [#592](https://github.com/vllm-project/afd-plugin/pull/592), [#597](https://github.com/vllm-project/afd-plugin/pull/597), [#619](https://github.com/vllm-project/afd-plugin/pull/619), [#624](https://github.com/vllm-project/afd-plugin/pull/624), [#639](https://github.com/vllm-project/afd-plugin/pull/639), [#660](https://github.com/vllm-project/afd-plugin/pull/660), [#672](https://github.com/vllm-project/afd-plugin/pull/672), [#673](https://github.com/vllm-project/afd-plugin/pull/673), [#674](https://github.com/vllm-project/afd-plugin/pull/674))
  - [Misc] Add @ronenkat as code owner for GPU backend and E2E by @hsliuustc0106 in https://github.com/vllm-project/afd-plugin/pull/536
- [v0.32.0rc1](https://github.com/vllm-project/afd-plugin/releases/tag/v0.32.0rc1) (2026-11-04)  - **GPU M2NConnector:** `DeepEPM2NAFDConnector` uses afdEP-comm to route tokens from M Attention ranks directly to the N FFN ranks owning their selected experts, with Attention-side gate/top-k and DeepGEMM expert execution. Supports Hopper (SM90+) GPUs, BF16/FP8 payloads, CUDA graphs, two-stage DBO, and Attention TP. This release includes Qwen3 MoE and DeepSeek-V2 support (validated with DeepSeek-V2-Lite), plus vLLM 0.32 integration. See the [connector guide](https://github.com/vllm-project/afd-plugin/blob/v0.32.0rc1/docs/gpu/DEEPEP_M2N_CONNECTOR_USER_GUIDE.md).
  - **GPU M2N performance versus P2P:** Contributor benchmarks on H200 with Qwen3-235B-A22B-FP8 report **up to 1.80× p50 ITL speedup and 1.85× p90 ITL speedup** for decode, and **23%–45% higher output-token throughput** for the reported combined prefill/decode workloads. Detailed conditions and source results are below.
  - **Runtime upgrade:** Aligns GPU and Ascend runtime contracts with vLLM 0.32.0 and updates M2N integration for the new runtime. ([#511](https://github.com/vllm-project/afd-plugin/pull/511), [#516](https://github.com/vllm-project/afd-plugin/pull/516))
  - **NPU execution and performance:** Adds async FFN two-stream execution with Attention DBO, optimizes layered W2 scheduling and adaptive W13 tiles, and adds W8A8 Async CAM layered execution. DSpark gains eager A/F decoding, layered target/draft experts, and reuse of the FFN FULL graph. ([#481](https://github.com/vllm-project/afd-plugin/pull/481), [#477](https://github.com/vllm-project/afd-plugin/pull/477), [#527](https://github.com/vllm-project/afd-plugin/pull/527), [#520](https://github.com/vllm-project/afd-plugin/pull/520), [#525](https://github.com/vllm-project/afd-plugin/pull/525), [#532](https://github.com/vllm-project/afd-plugin/pull/532))
  - **Correctness and tooling:** Restores layered W4A8 SwiGLU limits, keeps profile-time routing decisions out of compiled live routing, groups GPU P2P exchanges, and adds multi-node E2E and recipe benchmarking tooling.
  - [NPU] Remove unused PP transport adaptations by @jiaran-king in https://github.com/vllm-project/afd-plugin/pull/469
- [v0.30.0rc1](https://github.com/vllm-project/afd-plugin/releases/tag/v0.30.0rc1) (2026-10-19)  - **Runtime upgrade and ModelRunnerV2 migration:** Aligns with the vLLM 0.30.0 runtime contract, retires legacy ModelRunnerV1 execution on GPU and NPU, and uses native MRV2 Attention execution with AFD-owned FFN runners.
  - **Expanded NPU Async CAM execution:** Adds MRV2 Async CAM and layered GMM support, reuses upstream Attention-side DBO for microbatching, and introduces FFN FULL graph execution for supported DeepSeek V4 layered W4A8 configurations on A3/910C while Attention remains eager.
  - **Graph and DBO integration:** Preserves NPU synchronous CAMP2P eager/graph execution and native two-stage DBO, with fixes for FFN-group padding and stable DSA RoPE metadata during graph replay. CUDA retains supported eager/graph and DBO paths; Qwen3.5/3.6 GDN DBO is temporarily withdrawn.
  - **Performance and reliability:** Batches Async CAM dispatch prefix writes, resolves combine-send peers lazily, fixes unbounded GPU P2P NCCL receive-buffer cache growth, and corrects NPU layered GMM input validation and Async CAM sequence-parallel configuration.
  - **Deployment and documentation:** Adds multi-node Kubernetes deployment recipes and a deployment skill, refreshes GPU/NPU runtime and architecture guides, and fixes NPU unit tests for environments without Ascend dependencies.
  - Integrate vLLM 0.30.0 upgrade with current main by @jiaran-king in https://github.com/vllm-project/afd-plugin/pull/425

**Milestones, roadmaps & open RFCs feeding the next drop**
- [#513 [RFC]: M2N connector and communication roadmap](https://github.com/vllm-project/afd-plugin/issues/513) _(roadmap · roadmap)_ — ## Summary

`DeepEPM2NAFDConnector` (M2N) is the expert-routed GPU connector for Attention–FFN Disaggregation: Attention computes the gate and top-k and dispatches each token only to the FFN ranks ...- [#543 [RFC]: Afd-plugin 2026 Q4 Roadmap](https://github.com/vllm-project/afd-plugin/issues/543) _(roadmap · roadmap)_ — ## Motivation

Focus Q4 2026 on NPU CamAsync, CAMP2P, GPU M2NConnector, and Elastic AFD: model support, communication optimization, and end-to-end validation.

## Proposed change

### 1. NPU CamAsy...- [#679 [RFC]: Run the routed-experts FFN on vLLM's modular experts kernels](https://github.com/vllm-project/afd-plugin/issues/679) _(rfc · open RFC/proposal)_ — ### Motivation

On a routed-experts FFN (`DeepEPM2NAFDConnector`), routing runs on Attention
and the FFN receives only the rows routed to its local experts. Today the
**connector** runs those exper...- [#641 [RFC]: GPU: run the FFN role only as the standalone FFN service and retire the `vllm serve` FFN worker path](https://github.com/vllm-project/afd-plugin/issues/641) _(rfc · open RFC/proposal)_ — # [RFC]: GPU: run the FFN role only as the standalone FFN service and retire the `vllm serve` FFN worker path

## Summary

The GPU FFN role can run in two ways today:

1. **Worker path.** `vllm ser...- [#573 [RFC]: Track and reduce GPU Attention-side vLLM patches.](https://github.com/vllm-project/afd-plugin/issues/573) _(rfc · open RFC/proposal)_ — ### Motivation

On the GPU Attention side, the plugin changes vLLM in about 70 marked patch blocks, in about 40 vLLM functions: model classes, the Attention model runner and worker, and five compat...- [#630 [RFC]: Drop the copied MoE-block constructors on the GPU Attention role.](https://github.com/vllm-project/afd-plugin/issues/630) _(rfc · open RFC/proposal)_ — ### Motivation

On the Attention role, every MoE layer uses vLLM's MoE block, but its experts have to be remote: no expert weights, and the tokens go to the FFN. vLLM's block constructors always bu...- [#632 [RFC]: Share AFD runner hooks through model mixins](https://github.com/vllm-project/afd-plugin/issues/632) _(rfc · open RFC/proposal)_ — ### Feature, motivation, and pitch

Every AFD model re-implements the same five runner hooks on both the outer
`get_model()` class and the inner model: about 160 lines of pure delegation
with drift...- [#608 [RFC]: Full AFD: Function-Level inference base on persistent kernel](https://github.com/vllm-project/afd-plugin/issues/608) _(rfc · open RFC/proposal)_ — ## Motivation

### Background: large-EP is evolving toward explicit Attention/FFN disaggregation

LLM inference evolved PD disaggregation to isolate Prefill/Decode workloads and satisfy their diffe...- [#537 [RFC]: Support DeepSeek-V4.1 Flash AFD on Ascend A5 with async-megamoe](https://github.com/vllm-project/afd-plugin/issues/537) _(rfc · open RFC/proposal)_ — ### Motivation

DeepSeek-V4.1 Flash already completes colocated DP8/EP8 prefill requests on Ascend A5 with vLLM `v0.32.0`. This RFC extends that setup to Attention–FFN Disaggregation (AFD), using t...- [#541 [RFC]: Support DeepSeek-V4-Flash with CAMAsyncAFDConnector and CAMAsyncMegamoeAFDConnector on Ascend A5](https://github.com/vllm-project/afd-plugin/issues/541) _(rfc · open RFC/proposal)_ — ### Motivation

DeepSeek V4 support is tracked by #169, the NPU CAMAsyncAFDConnector integration is tracked by #227, and the CAMAsyncMegamoeAFDConnector integration is tracked by #540. This RFC pro...
## vllm-project/agentic-api (watch)

Release page: [https://github.com/vllm-project/agentic-api/releases](https://github.com/vllm-project/agentic-api/releases)

### Shipped (what went in)

#### [v0.10.0](https://github.com/vllm-project/agentic-api/releases/tag/v0.10.0) — 2026-11-09
- Files and vector-store APIs, sqlite-vec retrieval, pluggable repository/blob storage, and Responses `file_search` with citations across JSON, streaming, persistence, and continuation.
- Asynchronous client tools, Responses WebSocket multi-agent execution and steering, and opt-in durable Messages threads.
- Expanded API compatibility, request rate limits, OpenTelemetry metrics, MCP trace propagation, and additional web-search providers.
- OGX-guided citation fixtures and official OpenAI client integration coverage. The fixtures are synthetic regression coverage; they do not establish live-provider parity.
- feat: preserve service_tier across Responses execution by @skyloevil in https://github.com/vllm-project/agentic-api/pull/389
- feat: execute Claude's native web_fetch tool on /v1/messages by @StevenWang-CY in https://github.com/vllm-project/agentic-api/pull/414
- feat: support multi-agent Responses over WebSocket by @maralbahari in https://github.com/vllm-project/agentic-api/pull/407
- feat: type reasoning items and fail closed on corrupt stored history by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/384
- feat(tool): add SearXNG as a selectable web_search provider (#326) by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/328
- feat: support max_tool_calls in single-agent Responses by @haoshan98 in https://github.com/vllm-project/agentic-api/pull/422
- feat: make conversation canonical in Responses API by @avinashsingh77 in https://github.com/vllm-project/agentic-api/pull/410
- feat: Pass through /v1/embeddings and serve GET /v1/models/{model}. by @Mohammad-nassar10 in https://github.com/vllm-project/agentic-api/pull/430
- feat: accept later web search and web fetch versions on /v1/messages by @StevenWang-CY in https://github.com/vllm-project/agentic-api/pull/424
- feat(telemetry): request, stage, and delivery metrics with a local Collector (#340) by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/375
- feat: Agentic API playground by @maralbahari in https://github.com/vllm-project/agentic-api/pull/446

#### [v0.9.0](https://github.com/vllm-project/agentic-api/releases/tag/v0.9.0) — 2026-09-30
- feat: add OpenAI-compatible Conversations API by @avinashsingh77 in https://github.com/vllm-project/agentic-api/pull/351
- feat: preserve prompt_cache_key in Responses execution by @skyloevil in https://github.com/vllm-project/agentic-api/pull/347
- feat(telemetry): add execution traces and upstream context propagation by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/349
- [refactor] Move tool search tests out of production module by @dancher00 in https://github.com/vllm-project/agentic-api/pull/371
- feat(tool): add Tavily as a selectable web_search provider (#327) by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/329
- feat: [1/2] Model multi-agent Responses items and event lifecycles by @maralbahari in https://github.com/vllm-project/agentic-api/pull/372
- feat: support code interpreter as gateway execution tool by @haoshan98 in https://github.com/vllm-project/agentic-api/pull/368
- Forward Chat Completions to the upstream. by @Mohammad-nassar10 in https://github.com/vllm-project/agentic-api/pull/369
- feat: [2/2] Execute multi-agent HTTP Responses and verify recorded contracts by @maralbahari in https://github.com/vllm-project/agentic-api/pull/373

#### [v0.8.0](https://github.com/vllm-project/agentic-api/releases/tag/v0.8.0) — 2026-09-19
- Opt-in OpenTelemetry traces and HTTP metrics, OTLP HTTP/protobuf export with optional gzip, W3C trace context, and correlated local logs.
- Brave Search as a selectable web-search provider, with provider concurrency limits.
- Image preservation across Responses requests, stored continuations, and HTTP/WebSocket transports; consistent image capabilities in Codex catalogs and launchers.
- MCP tool discovery across paginated `tools/list` responses.
- Response-size accounting independent of SSE framing, configurable retained/wire limits, and complete Messages token usage across tool rounds.
- Portable Python wheels and Docker Hub release/nightly publishing fixes.
- feat: add generated CLI references, roadmap, and community resources by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/310
- [Release] [CI] Add release github action by @tjtanaa in https://github.com/vllm-project/agentic-api/pull/322
- feat(tool): add Brave Search as a selectable web_search provider (#294) by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/324
- [Release] Fix docker release by @tjtanaa in https://github.com/vllm-project/agentic-api/pull/337
- feat: OpenTelemetry foundation (#338 Phrase 1 of #279) by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/341

#### [v0.7.0](https://github.com/vllm-project/agentic-api/releases/tag/v0.7.0) — 2026-09-15
- feat: add per-request context to the /v1/messages loop (#137) by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/249
- feat: add Agentic API website and versioned docs navigation by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/272
- feat: add shell tool wire types by @bojiang3 in https://github.com/vllm-project/agentic-api/pull/264
- feat: add interactive spotlight and lighting effects by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/287
- feat: make max request body size configurable (#254) by @Zheng-Lu in https://github.com/vllm-project/agentic-api/pull/260
- feat: improve website quickstart and agent documentation by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/297

#### [v0.6.0](https://github.com/vllm-project/agentic-api/releases/tag/v0.6.0) — 2026-09-09
- feat: add attached Claude Code and Codex workflows by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/210
- Add NVIDIA Dynamo upstream guide, cassettes, and CI replay tests by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/212
- benchmark: add response_provider benchmark for Agentic API vs vLLM by @maralbahari in https://github.com/vllm-project/agentic-api/pull/185
- feat: add agentic-api Python distribution by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/201
- Allow configuring streaming chunk timeout by @jtechapps in https://github.com/vllm-project/agentic-api/pull/221
- feat: add parallel tool calling support by @maralbahari in https://github.com/vllm-project/agentic-api/pull/214
- Add hydrate and persist endpoints. by @Mohammad-nassar10 in https://github.com/vllm-project/agentic-api/pull/216
- feat: add client tool search support by @haoshan98 in https://github.com/vllm-project/agentic-api/pull/186
- feat: multiplex response streams over WebSocket by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/240
- feat: add compile-time OpenAPI spec generation via utoipa by @avinashsingh77 in https://github.com/vllm-project/agentic-api/pull/229
- feat: add SGLang conformance recordings and CI replay by @franciscojavierarceo in https://github.com/vllm-project/agentic-api/pull/267

#### [v0.5.0](https://github.com/vllm-project/agentic-api/releases/tag/v0.5.0) — 2026-08-25
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/agentic-api/releases/tag/v0.5.0)._


### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [1.0.0](https://github.com/vllm-project/agentic-api/milestone/1) _(milestone · due TBD · 0/0 issues closed · 0 open PRs)_ — Major Stable release version.- [#241 [RFC]: one linear ingest pipeline for the executor streaming path](https://github.com/vllm-project/agentic-api/issues/241) _(rfc · open RFC/proposal)_ — ### Problem statement / motivation

The llm-d split stream relay landed in
[#235](https://github.com/vllm-project/agentic-api/pull/235) and
[#236](https://github.com/vllm-project/agentic-api/pull/2...
## vllm-project/aibrix (watch)

Release page: [https://github.com/vllm-project/aibrix/releases](https://github.com/vllm-project/aibrix/releases)

### Shipped (what went in)

#### [v0.8.0](https://github.com/vllm-project/aibrix/releases/tag/v0.8.0) — 2026-10-13
- **Release blog:** [AIBrix v0.8.0 Release Blog](https://aibrix.github.io/posts/2026-10-12-v0.8.0-release/)
- 📖 [AIBrix v0.8.0 Release Blog](https://aibrix.github.io/posts/2026-10-12-v0.8.0-release/)⁠￼ — overview of the major features and improvements.
- 🧩 [ModelClaim: Serving Multiple Models on Shared GPUs](https://aibrix.github.io/posts/2026-10-12-modelclaim-gpu-sharing/)⁠￼ — a deep dive into the new ModelClaim architecture.
- ModelClaim (Experimental): Decouple model lifecycle from Pod lifecycle and enable multiple models to share GPU runtimes.
- ModelWarmup (Experimental): Prepare nodes ahead of workload placement by preloading container images and running custom preparation actions.
- StormService: Improved multi-node inference lifecycle management, rollout, scale-in, failure handling, and Volcano integration.
- Least-Request-Top-K: Better request distribution across replicas in distributed Gateway deployments.
- Per-Replica Capacity: RPS and in-flight capacity-aware routing with aggregate capacity that adjusts as deployments scale.
- Session Affinity: Redis-backed session pinning across Gateway replicas.
- External Routing (Experimental): Support for integrating custom routing and scheduling logic.
- Scheduled replica bounds and predictive autoscaling APIs.
- Improved autoscaling correctness and metric handling.
- Improved LoRA and ModelAdapter management.
- More elastic and resilient batch inference.
- Continued improvements to heterogeneous GPU load balancing.

#### [v0.7.0](https://github.com/vllm-project/aibrix/releases/tag/v0.7.0) — 2026-06-18
- **Web-based control plane**: A new React frontend + Go backend that lets users register models, deploy from reusable versioned templates, submit and track batch jobs, and download results — no `kubectl`/YAML required. (#2094, #2095, #2176)
- **Model & template-centric UX**: `ModelDeploymentTemplate` with model-centric workflows, `CreateModel` API with HDFS path support, and provider-agnostic templates. (#2141, #2144, #2175, #2214)
- **Enterprise & auth**: OIDC login/callback with real user avatar rendering, MySQL backend, file proxy, and feature flags to gate Deployments/Playground. (#2100, #2177, #2178, #2187, #2188, #2314)
- **Batch experience in console**: job execution details, pagination, owner filtering, owner-only downloads, cursor-based listing, and an error-injection framework for resilience testing. (#2244, #2268, #2272, #2274, #2317, #2336)
- **Storage backends**: URI-based store factory with pure-Go SQLite driver and a hardened DB schema for self-hosted deployments. (#2174, #2182, #2208, #2209, #2212)
- **Wire-compatible Batch API**: Self-hosted async batch processing for `/v1/chat/completions`, `/v1/completions`, and `/v1/embeddings`, backed by a persistent metadata store and an async job state machine. (#2136, #2147, #2185, #2203)
- **Config-driven deployment**: `ModelDeploymentTemplate` + `BatchProfile`, inline template specs end-to-end, and the optional `aibrix.model_template` extension to specify deployment. (#2134, #2207, #2236, #2306)
- **Execution engine rebuild**: Reworked around a `Runtime` + `compute.provider` model (retiring kopf/JobCache), with SSH-launch runtimes for cloud providers and a smart client with transport retry. (#2257, #2261, #2267, #2339)
- **Robust job lifecycle**: scheduling concurrency fixes, double-release prevention, job informer + pagination, and improved resilience across scheduler, console, and engine adapter. (#2217, #2218, #2226, #2240, #2270, #2322)
- **New API surface**: OpenAI **Responses API** support. (#2312)
- **Pluggable provider model**: Resource Manager interfaces with a GORM-backed store and k8s-backed provisioning. (#2171, #2172, #2183)
- **Cloud GPU providers**: **Lambda Cloud** and **RunPod** via a registry/provider pattern, enabling batch jobs to burst to cloud GPUs. (#2248)
- **Non-blocking planner**: policy-plugin planner with exponential backoff on provisioning failures and provider-agnostic core. (#2239, #2280, #2319)
- **TensorRT-LLM as a first-class engine**: tensor-rt inference engine support, TRT-LLM v1.1.0 metrics integration, and PD support for TRT-LLM 1.3.x. (#2000, #2005, #2043)
- **Engine-aware routing & metrics**: model validation and routing context carry engine information; per-engine metrics fixes for load- and KV-aware routing. (#2022, #2118)

#### [v0.6.0](https://github.com/vllm-project/aibrix/releases/tag/v0.6.0) — 2026-03-03
- Improvements to **gateway routing and traffic management** for LLM inference services.
- Enhancements to **distributed serving and orchestration**, enabling more flexible multi-node deployments.
- Updates to **batch request processing and OpenAI-compatible APIs**.
- Better **metrics and observability** support.
- Various **bug fixes, stability improvements, and CI/CD updates**.
- **Audio & Classification APIs**: Added support for OpenAI-style audio endpoints (/v1/audio/transcriptions, /v1/audio/translations) along with the new /v1/classify inference API. (#1859, #1905)
- **Image Generation Endpoint**: Introduced OpenAI-compatible generation APIs for images and videos (/v1/images/generations, /v1/video/generations), allowing multimodal generation workloads to run through the same gateway. (#1867)
- **Rerank Model Support**: Added support for rerank models via the /v1/rerank endpoint, enabling improved ranking and retrieval pipelines. (#1837)
- **Session Affinity Routing**: Add plugin-based session affinity routing strategies for sticky workloads. (#1751, #1823)
- **Advanced Routing Filters**: Support external header filters for advanced routing scenarios. (#1804)
- **Custom HTTPRoute Paths**: Allow custom path configuration through annotations. (#1841)
- **Multi-Deployment Router Support**: Enable router configuration across multiple deployment targets. (#1835)
- **Least-Request Routing Strategy**: Introduce distributed DP API server routing using least-request algorithms. (#1866)
- **PD + KVCache Routing Compatibility**: Enable routing that supports both KVCache and P/D disaggregation within a single runtime image. (#1781)
- **Prefix Cache Optimizations**: Introduce asynchronous prefix cache updates and shared indexers across routing strategies. (#1914, #1939)

#### [v0.5.0](https://github.com/vllm-project/aibrix/releases/tag/v0.5.0) — 2025-11-09
- **Batch API Support**: Add OpenAI-style Batch API with simple LLM workers, Envoy/Gateway integration, JSONL & File List support, job pool sizing, and robust validation to safely offload large asynchronous workloads. (#1298, #1617, #1671, #1698, #1700, #1701)
- **Embeddings API and Moltimodal API**: Introduce OpenAI-compatible embeddings endpoint so online inference, search, and RAG traffic can share the same AIBrix control plane and routing. (#1570) Support multimodality deployments and for image/video generation for other engines. (#1678, #1679, #1603, #1584)
- **Files API & Unified Storage**: Implement OpenAI Files API plus a pluggable storage layer (local, S3, TOS, Redis metadata) to standardize artifact and batch job management across backends. (#1583, #1571)
- **High-Performance KVCache**: Adds GDR support, optimized collective communications, configurable max sequence length and batched tokens, multi-threading for higher concurrency, and block-hash based APIs plus external cache handles for flexible distributed deployments. (#1411, #1446, #1453, #1451, #1627, #1628, #1545, #1531, #1542)
- **Deep Engine Integrations**: Provide official AIBrix KVCache Dockerfiles and integration paths for vLLM and SGLang plus correctness fixes (head size, metrics, types) to make KV offloading a first-class option. (#1641, #1696, #1705, #1473, #1450, #1689)
- **New StormService Primitives**: Add PodSet API, PodGroup support, FullRecreate strategy, role upgrade sequences, roleStatuses, and richer RoleSet/PodSet fields to model multi-pod workers, shard groups, and safer rollout/rollback for complex topologies. (#1475, #1506, #1511, #1432, #1599, #1560)
- **P/D-Aware & Topology-Aware Routing**: Prefer P/D workers in the same RoleSet in replication mode, score candidates by locality/load, and harden PD routing behavior for Nixl-based setups. (#1409, #1634, #1429, #1601, #1703, #1693)
- **Role-Level Autoscaling for StormService**: Introduced the "subTargetSelector" field in the PodAutoscaler API, allowing independent autoscaling of specific roles (e.g., prefill, decode) within a StormService resource, particularly in pooled mode. (#1625)
- **Unified Runtime & Metadata**: Migrate metadata server from golang to Python for a simpler, lighter control path. Add liveness/readiness probes and shrink runtime image sizes. Improve downloader reliability and recursive object-store fetch support. (#1391, #1639, #1548, #1702, #1571)
- **LoRA & Model Adapter Reliability**: Support adapter scaling to desired replicas, refactor replica management, add wrappers, and enable LoRA downloading via the runtime to stabilize multi-adapter hosting.
- **Autoscaling**: Unify and harden metrics fetching by adding retryable RestMetricsFetcher, shared client/aggregator and fixing race-condition for configuration updates (#1466, #1487, #1620, #1621, #1709), Tune KPA defaults, support metric label selectors, and ensure PodAutoscaler emits events only when replica counts actually change. (#1624, #1629, #1630) scaling history decision has been supported in the status spec (#1618)
- **AIBrixRuntime Injection**: Deployment & StormService webhooks and wrapper libraries to auto-inject the runtime sidecar, standardizing metrics, downloads, and admin controls across engines.
- Feat: add liveness & readiness probes to metadata service by @omerap12 in https://github.com/vllm-project/aibrix/pull/1391
- Feat(autoscaler): Add retry delays to RestMetricsFetcher by @omerap12 in https://github.com/vllm-project/aibrix/pull/1466
- add least_request_test by @jiangxiaobin96 in https://github.com/vllm-project/aibrix/pull/1463

#### [v0.4.1](https://github.com/vllm-project/aibrix/releases/tag/v0.4.1) — 2025-08-19
- [Misc] KVCache bugfixes cherry-picks for v0.4.1 by @DwyaneShi in https://github.com/vllm-project/aibrix/pull/1458
- [Cherry-Pick] fix: align envoy pod template labels with controller selector by @omerap12 in https://github.com/vllm-project/aibrix/pull/1462
- Cherry picks #1409 #1412 #1425 #1436 #1429 #1427 #1442 #1441 to release-0.4 branch by @Jeffwan in https://github.com/vllm-project/aibrix/pull/1468
- KVCache integration cherry picks by @DwyaneShi in https://github.com/vllm-project/aibrix/pull/1474
- Cut release v0.4.1 against release-0.4 by @Jeffwan in https://github.com/vllm-project/aibrix/pull/1478

#### [v0.4.0](https://github.com/vllm-project/aibrix/releases/tag/v0.4.0) — 2025-08-05
- **Prefill/Decode (P/D) Disaggregation Support**: Introduces StormService and RoleSet CRDs to enable fine-grained orchestration of P/D roles, along with routing to unlock disaggregated inference at scale. (#1209, #1226, #1229, #1256, #1258, #1259, #1268, #1280, #1309, #1311, #1354, #1355, #1377, #1399, #1402)
- **KVCache V1 Connector Optimizations**: Delivers a major refactor with v1 Connector integration, CUDA kernel separation from vllm downstream, compact memory layout, connector integration for PrisDB and InfiniStore(/w TCP), tunable block sizes, RDMA auto-detection support and few performance optimizations to boost throughput and deployment density. ( #1174, #1194, #1247, #1274, #1276, #1278, #1286, #1287, #1288, #1295, #1303, #1312, #1318)
- **KV Event Synchronization**: Introduces remote tokenizer support to ensure tokenization consistency between client and server and implements a comprehensive KV cache event synchronization system that shares KV cache state between vLLM instances and aibrix gateway for improved prefix caching efficiency (#1307, #1328, #1349, #1362)
- **Multi-Engine Deployment Support**: Adds unified regression test suites and Helm values to support heterogeneous backends including vLLM, SGLang, and Dynamo, enabling flexible model deployment across engines. (#1293, #1319, #1322, #1341, #1346)
- SLO-aware router with profile support (#1192, #1305, #1368)
- Adds custom inference port and metrics port support (#1140, #1313).
- Make httproute timeout configurable and checks missing httproute before request start(#1212, #1344).
- Adds metrics server support and adds ready-to-use sample dashboard (#1211).
- Enhance the CRD existence check and improve webhook support (#1170, #1187).
- Ensure cache sync before starting controller reconcile and resync object on component restarts (#1146, #1219).
- Use worker pool management for periodic metrics update (#1096)
- Add read lock for h.histogram (#1147)
- Add support for custom inference engine port by @varungup90 in https://github.com/vllm-project/aibrix/pull/1140
- Add unit test code coverage by @varungup90 in https://github.com/vllm-project/aibrix/pull/1156
- feat: simplfy router interface by @Xunzhuo in https://github.com/vllm-project/aibrix/pull/1163


### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [v0.9.0](https://github.com/vllm-project/aibrix/milestone/16) _(milestone · due 2026-12-15 · 6/25 issues closed · 0 open PRs)_- [#3055 v0.9.0 Roadmap](https://github.com/vllm-project/aibrix/issues/3055) _(roadmap · roadmap)_ — ### 🚀 Feature Description and Motivation
 
- https://github.com/vllm-project/aibrix/issues/1966
- https://github.com/vllm-project/aibrix/issues/2962

### Use Case

share with community on the progr...- [#3651 [RFC]: Eliminate PrefixHashTable Global Lock Serialization and O(N) LRU Eviction Stalls](https://github.com/vllm-project/aibrix/issues/3651) _(rfc · open RFC/proposal)_ — ### Summary

`PrefixHashTable` (`GetSharedPrefixHashTable()`) is the default in-memory prefix cache index shipped in AIBrix gateway deployments (`config/gateway/gateway-plugin/gateway-plugin.yaml:1...- [#3652 [RFC] Async video jobs invisible to request counts, admission, drain, and RPS](https://github.com/vllm-project/aibrix/issues/3652) _(rfc · open RFC/proposal)_ — ## Summary

Async `POST /v1/videos` returns a job id almost immediately, while generation continues for minutes on the creating pod. Gateway request accounting, admission, routing, drain, and most ...- [#3552 [RFC]: Detect a gateway replica's stale discovery, and take it out of rotation safely](https://github.com/vllm-project/aibrix/issues/3552) _(rfc · open RFC/proposal)_ — ### Summary

A gateway replica that cannot reach the API server keeps reporting ready, and keeps routing on the pod list it had before. I reproduced this on main (`3aebef9c`). Nothing in the gatewa...- [#3681 [RFC]: Batch: Parent-Scoped RedisStorage v4 Without Global Ordering](https://github.com/vllm-project/aibrix/issues/3681) _(rfc · open RFC/proposal)_ — ### Summary

This RFC proposes a RedisStorage v4 schema that removes the global
`timestamps:all` sorted set and limits ordered listing to parent-qualified key
families only. Under v4, Redis stores ...- [#3296 [RFC] Review and merge rules for a fast-growing, AI-assisted contributor base](https://github.com/vllm-project/aibrix/issues/3296) _(rfc · open RFC/proposal)_ — ## Summary

AIBrix is getting far more contributions than ever. In October we merged about 11 PRs a day from 52 authors, and 27 of those authors were first-time contributors. That is great for the ...- [#3620 [RFC]: Scale PD Disaggregated Routing to Large Fleets (Lock-Free Metric Precomputation & RoleSet-Aligned Candidate Stage)](https://github.com/vllm-project/aibrix/issues/3620) _(rfc · open RFC/proposal)_ — ### Summary

RFC #3188 (`AIBRIX_ROUTING_CANDIDATE_K`, default `K=64`) bounded non-PD gateway routing to `O(K)` Redis reads and `O(K)` in-process scoring regardless of fleet size. Disaggregated PD r...- [#3507 [RFC]: Upgrade Envoy Gateway (v1.2.8 → v1.9.4) and Envoy proxy (v1.33.2 → v1.39.6)](https://github.com/vllm-project/aibrix/issues/3507) _(rfc · open RFC/proposal)_ — ### Summary

Upgrade the Envoy Gateway control plane and the Envoy proxy that AIBrix deploys by default, together with the manifest changes the upgrade needs.

| Component | Today | Proposed |
|---...- [#3188 [RFC]: Don’t Rank the Entire Fleet for Every Request](https://github.com/vllm-project/aibrix/issues/3188) _(rfc · open RFC/proposal)_ — ### Summary

As inference fleets grow, evaluating every replica for routing decisions introduces unacceptable latency. This RFC proposes a two-stage, candidate-based routing architecture that selec...
## vllm-project/bart-plugin (watch)

Release page: [https://github.com/vllm-project/bart-plugin/releases](https://github.com/vllm-project/bart-plugin/releases)

### Shipped (what went in)

#### [v0.6.3](https://github.com/vllm-project/bart-plugin/releases/tag/v0.6.3) — 2026-11-09
- **Faster encoder:** all encoder inputs scheduled in a step now run as one packed varlen encoder forward instead of one forward per request (#30).
- Serving throughput rises up to ~1.8x under load (e.g. bart-large with the beam-search plugin: 153 → 270 req/s at TP=1). Latency at concurrency 1 is unchanged.
- Outputs are identical to 0.6.2 in fp32. In fp16/bf16 they differ only by rounding-level near-tie flips, and accuracy is unchanged (ROUGE within ±0.03; teacher-forced log-prob error vs fp32 is the same).
- **Behavior change for over-long encoder inputs:** inputs longer than `max_position_embeddings` (1024 for BART) are now rejected with HTTP 400 (`VLLMValidationError`). Previously they crashed the engine, or at TP>1 silently returned garbage.
- **Removed `VLLM_BART_ENCODER_MAX_SEQ_PADDING`:** its padded path leaked pad tokens into attention, and packing makes it unnecessary.

#### [v0.6.0](https://github.com/vllm-project/bart-plugin/releases/tag/v0.6.0) — 2026-08-14
- Migrate to Model Runner v2 for compatibility with https://github.com/neuralmagic/vllm-beamsearch-plugin

#### [v0.5.0](https://github.com/vllm-project/bart-plugin/releases/tag/v0.5.0) — 2026-07-16
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/bart-plugin/releases/tag/v0.5.0)._

#### [v0.4.0](https://github.com/vllm-project/bart-plugin/releases/tag/v0.4.0) — 2026-05-20
- vLLM v0.19.1 & 0.21, support, maintaining retro-compatibility until v0.13.0
- Dropped Transformers < v5 guard since old versions of vLLM generally require < v5 anyway, and its needed for 0.21.0

#### [v0.3.4](https://github.com/vllm-project/bart-plugin/releases/tag/v0.3.4) — 2026-04-30
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/bart-plugin/releases/tag/v0.3.4)._

#### [v0.3.3](https://github.com/vllm-project/bart-plugin/releases/tag/v0.3.3) — 2026-04-10
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/bart-plugin/releases/tag/v0.3.3)._


### Next community release (planned)


_Nothing explicit queued (no open milestones / roadmap RFCs in cache)._

## vllm-project/compressed-tensors (watch)

Release page: [https://github.com/vllm-project/compressed-tensors/releases](https://github.com/vllm-project/compressed-tensors/releases)

### Shipped (what went in)

#### [0.20.1](https://github.com/vllm-project/compressed-tensors/releases/tag/0.20.1) — 2026-10-28
- [Bugfix] Keep block-quantized compressed weights contiguous by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/990
- [Bugfix] Skip meta-device check for non-persistent buffers in from_accelerate by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/989

#### [0.20.0](https://github.com/vllm-project/compressed-tensors/releases/tag/0.20.0) — 2026-10-27
- **MXFP6 (E2M3):** Introduces a new 6-bit floating-point format with `mxfp6-pack-quantized` and `MXFP6A16` / `MXFP6A8` presets. Quark/OCP-compatible packing is consumed directly by existing vLLM kernels. [#941](https://github.com/vllm-project/compressed-tensors/pull/941)
- **MXFP4xFP8:** Adds a new `MXFP4xFP8` preset, enabling MXFP4 weights with DeepSeek-style FP8 block-quantized activations. [#940](https://github.com/vllm-project/compressed-tensors/pull/940)
- **MoE expert sparsity:** Introduces `ExpertSparsityConfig` for prune (REAP) and novice (MoNe) checkpoints. `MagnitudeExpertPruner` now also prunes per-expert router bias vectors. [#938](https://github.com/vllm-project/compressed-tensors/pull/938), [#978](https://github.com/vllm-project/compressed-tensors/pull/978)
- **Layerwise compression:** `apply_quantization_config` now accepts `allowed_modules`. Setting `leave_decompressed=False` fully removes quantization metadata, enabling per-layer decompress/recompress pipelines. [#867](https://github.com/vllm-project/compressed-tensors/pull/867)
- **Faster disk onloading:** `disk_load_context` supports grouped subgraph reads. Weights can also be staged in CPU or pinned memory before being onloaded to GPUs. [#883](https://github.com/vllm-project/compressed-tensors/pull/883), [#910](https://github.com/vllm-project/compressed-tensors/pull/910), [#944](https://github.com/vllm-project/compressed-tensors/pull/944), [#976](https://github.com/vllm-project/compressed-tensors/pull/976)
- **Batched distributed offload:** Uses one metadata broadcast and barrier per dispatch instead of per tensor. Tied weights now share a single storage allocation on every rank. [#925](https://github.com/vllm-project/compressed-tensors/pull/925)
- **Conversion improvements:** `max_workers="auto"` is now the default for checkpoint conversion jobs. `FP8BlockDequantizer.from_pretrained` discovers FP8 block targets, and MTP export accepts an explicit weight map. [#911](https://github.com/vllm-project/compressed-tensors/pull/911), [#897](https://github.com/vllm-project/compressed-tensors/pull/897), [#933](https://github.com/vllm-project/compressed-tensors/pull/933)
- **Python compatibility:** Python 3.11 or newer is now required. [#946](https://github.com/vllm-project/compressed-tensors/pull/946)
- **Faster disk reads:** `disk_load_context` reuses safetensors handles across reads, delivering **2.8×–6.3× faster shard reads**. Staging a single Qwen3-MoE layer drops from **11.0 ms to 4.4 ms**. [#883](https://github.com/vllm-project/compressed-tensors/pull/883), [#910](https://github.com/vllm-project/compressed-tensors/pull/910)
- **Improved staging and caching:** Adds `OffloadCache.stage`, memory pinning, `DeviceCache` staging, and support for `device_map="disk"`. [#903](https://github.com/vllm-project/compressed-tensors/pull/903), [#906](https://github.com/vllm-project/compressed-tensors/pull/906), [#904](https://github.com/vllm-project/compressed-tensors/pull/904)
- **Offloading correctness and efficiency:** `set_onload_device` no longer onloads children to discover the offload device. Disk dtype casts preserve `Parameter` metadata, and qparams can be initialized on disk. [#886](https://github.com/vllm-project/compressed-tensors/pull/886), [#907](https://github.com/vllm-project/compressed-tensors/pull/907), [#936](https://github.com/vllm-project/compressed-tensors/pull/936), [#967](https://github.com/vllm-project/compressed-tensors/pull/967)
- **Faster NVFP4 quantization:** A fused NVFP4 quantize-and-pack Triton kernel is **1.07×–1.77× faster per weight**. [#815](https://github.com/vllm-project/compressed-tensors/pull/815)
- **Faster 4-bit unpacking:** Splits bytes instead of gathering words, reducing Llama-3.1-8B W4A16 loading time on CPU from approximately **11.5 seconds to 3.8 seconds**. [#944](https://github.com/vllm-project/compressed-tensors/pull/944), [#976](https://github.com/vllm-project/compressed-tensors/pull/976)
- max_workers="auto" sizes the worker pool from shard count, per-job memory, free accelerator memory, and available CPUs.[ #911](https://github.com/vllm-project/compressed-tensors/pull/911)
- FP8BlockDequantizer.from_pretrained scans the checkpoint weight map for weight_scale_inv targets.[ #897](https://github.com/vllm-project/compressed-tensors/pull/897)

#### [0.19.0](https://github.com/vllm-project/compressed-tensors/releases/tag/0.19.0) — 2026-09-21
- **Multi-GPU Checkpoint Conversion** [#849](https://github.com/vllm-project/compressed-tensors/pull/849), [#869](https://github.com/vllm-project/compressed-tensors/pull/869), [#889](https://github.com/vllm-project/compressed-tensors/pull/889): A dynamic, capacity-first multi-GPU scheduler is now built into `entrypoints/convert`. Conversion jobs are scheduled across accelerators based on measured free memory, with a profiler-based (`TorchDispatchMode`) memory estimator replacing heuristic multipliers.
- **Magnitude Expert Pruner Converter** [#834](https://github.com/vllm-project/compressed-tensors/pull/834): New `MagnitudeExpertPruner` converter that structurally prunes MoE experts by magnitude, with a Qwen3-VL example. Built on the new multi-converter chaining interface ([#805](https://github.com/vllm-project/compressed-tensors/pull/805)), which lets conversion pipelines chain multiple converters (e.g. prune → quantize) with validate/config propagation through the chain.
- **Distributed Decompression** [#878](https://github.com/vllm-project/compressed-tensors/pull/878): `model_compressor` now supports decompression under distributed execution, with fixes for dtype mismatch ([#851](https://github.com/vllm-project/compressed-tensors/pull/851)) and tensor-shape reconciliation in the distributed CPU/disk offload caches ([#857](https://github.com/vllm-project/compressed-tensors/pull/857)).
- **Meta-Device (Model-Free) Pipeline Improvements** [#810](https://github.com/vllm-project/compressed-tensors/pull/810), [#870](https://github.com/vllm-project/compressed-tensors/pull/870), [#837](https://github.com/vllm-project/compressed-tensors/pull/837): Fast NVFP4 compression on meta tensors, qparam calculation on meta device, and fixed pack-quantized decompression on meta, enabling resumable model-free PTQ runs where already-processed shards are accounted as meta tensors without recomputing.
- **Removed GPTQ Group/Dynamic Activation Ordering** [#840](https://github.com/vllm-project/compressed-tensors/pull/840): The GPTQ-specific activation ordering code paths have been removed from the quantization lifecycle.
- **Transformers >= 5.16** [#848](https://github.com/vllm-project/compressed-tensors/pull/848): `requires_version` now requires `transformers>=5.16`.
- A dynamic multi-GPU scheduler (`exec_jobs_dynamic`, `_pick_device`, `_free_bytes`) was ported from llm-compressor as a reusable, protocol-agnostic building block for PTQ pipelines ([#849](https://github.com/vllm-project/compressed-tensors/pull/849)).
- Checkpoint conversion is now scheduled across devices by default, with a meta-tensor job memory estimator that profiles each job and schedules it to a device with sufficient free memory ([#869](https://github.com/vllm-project/compressed-tensors/pull/869)).
- The `x3` multiplier heuristic was replaced by a `TensorProfiler` (`TorchDispatchMode`) that measures true peak memory during the converter validate pass, falling back to a `2.5x` input footprint estimate with a warning if profiling fails ([#889](https://github.com/vllm-project/compressed-tensors/pull/889)).
- A warning is now emitted when an existing quantization config is found before being passed into the converter chain.
- The new `MagnitudeExpertPruner` converter (`compressed_tensors.entrypoints.convert.converters.MagnitudeExpertPruner`) removes low-magnitude MoE experts structurally ([#834](https://github.com/vllm-project/compressed-tensors/pull/834)), with a Qwen3-VL expert-pruning example. New MoE pruning utilities were added under `compressed_tensors/utils/moe.py`.
- The converter interface gained multi-converter chaining support ([#805](https://github.com/vllm-project/compressed-tensors/pull/805)): pipelines accept a list of converters and chain validation and config updates through each, enabling compound conversions such as prune-then-quantize.
- **Distributed Decompression** [#878](https://github.com/vllm-project/compressed-tensors/pull/878): support for decompressing models under distributed execution, with the decompression hooks running as a single thread.
- **Distributed Cache Fixes** [#851](https://github.com/vllm-project/compressed-tensors/pull/851), [#857](https://github.com/vllm-project/compressed-tensors/pull/857): fixed dtype mismatch in the distributed CPU/disk offload caches, and tensor shapes are now broadcast so meta-init ranks match the source rank's checkpoint tensor shape (fixes `setStorage: out of bounds` on tied/multimodal models).
- **Distributed Hang Fix** [#803](https://github.com/vllm-project/compressed-tensors/pull/803): prevents a distributed hang in `_estimate_tensor_count`.

#### [0.18.0](https://github.com/vllm-project/compressed-tensors/releases/tag/0.18.0) — 2026-08-08
- Add Buildkite pipeline for test-check workflow on H100 duo and L4 solo by @deepak-kumar-neu in https://github.com/vllm-project/compressed-tensors/pull/722
- Rename upload step label in pipeline.yml by @dsikka in https://github.com/vllm-project/compressed-tensors/pull/725
- [Converters] Support loading safetensors on meta device by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/726
- [Offload] Use explicit class patching for `load_offloaded_model` by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/728
- Ignore non-linear MoE gate layers by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/733
- [Offload] Skip device-map entries with no local module in dispatch_with_map by @waynehacking8 in https://github.com/vllm-project/compressed-tensors/pull/737
- Add runner selection dropdown for manual Buildkite triggers by @deepak-kumar-neu in https://github.com/vllm-project/compressed-tensors/pull/744
- CT support for humming by @HDCharles in https://github.com/vllm-project/compressed-tensors/pull/732
- [Offload] Force offloading of buffers by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/731
- [Offload] Better error for disk offloaded transformers models by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/729
- Add tqdm to `apply_quantization_config` by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/730
- Revert default GPU runner to H100duo by @deepak-kumar-neu in https://github.com/vllm-project/compressed-tensors/pull/745
- Add XPU support to Buildkite pipeline and scripts by @chensuyue in https://github.com/vllm-project/compressed-tensors/pull/736
- [Bugfix] Fix cast_to_fp4 per-rank torch.compile recompilation (#734) by @Yatimai in https://github.com/vllm-project/compressed-tensors/pull/741
- [Offloading] Speedup `to_accelerate` by only instantiating `OffloadedWeightsLoader` once by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/752

#### [0.17.1](https://github.com/vllm-project/compressed-tensors/releases/tag/0.17.1) — 2026-06-11
- Add Buildkite pipeline for test-check workflow on H100 duo and L4 solo by @deepak-kumar-neu in https://github.com/vllm-project/compressed-tensors/pull/722
- Rename upload step label in pipeline.yml by @dsikka in https://github.com/vllm-project/compressed-tensors/pull/725
- [Converters] Support loading safetensors on meta device by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/726
- [Offload] Use explicit class patching for `load_offloaded_model` by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/728
- Ignore non-linear MoE gate layers by @kylesayrs in https://github.com/vllm-project/compressed-tensors/pull/733

#### [0.17.0](https://github.com/vllm-project/compressed-tensors/releases/tag/0.17.0) — 2026-06-03
- Support arbitrary 1-8 bit INT weight packing in pack-quantized by @mgoin in https://github.com/vllm-project/compressed-tensors/pull/715
- Support compress/decompress for Embedding layers by @mgoin in https://github.com/vllm-project/compressed-tensors/pull/718


### Next community release (planned)


_Nothing explicit queued (no open milestones / roadmap RFCs in cache)._

## vllm-project/dllm-plugin (watch)

Release page: [https://github.com/vllm-project/dllm-plugin/releases](https://github.com/vllm-project/dllm-plugin/releases)

### Shipped (what went in)

_No stable releases stored yet. Run fetch / releases with a GitHub token._

### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [MVP LLaDA2.0](https://github.com/vllm-project/dllm-plugin/milestone/1) _(milestone · due TBD · 21/22 issues closed · 0 open PRs)_
## vllm-project/flash-attention (watch)

Release page: [https://github.com/vllm-project/flash-attention/releases](https://github.com/vllm-project/flash-attention/releases)

### Shipped (what went in)

#### [v2.6.2](https://github.com/vllm-project/flash-attention/releases/tag/v2.6.2) — 2024-09-05
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/flash-attention/releases/tag/v2.6.2)._

#### [v2.6.1](https://github.com/vllm-project/flash-attention/releases/tag/v2.6.1) — 2024-08-01
- Adds Python 3.12 to publish.yml by @mgoin in https://github.com/vllm-project/flash-attention/pull/10
- Sync with FA v2.6.0 to support soft capping by @WoosukKwon in https://github.com/vllm-project/flash-attention/pull/13
- Support non-default CUDA version by @WoosukKwon in https://github.com/vllm-project/flash-attention/pull/14

#### [v2.6.0](https://github.com/vllm-project/flash-attention/releases/tag/v2.6.0) — 2024-07-29
- Upgrade to torch 2.3.1 by @WoosukKwon in https://github.com/vllm-project/flash-attention/pull/5
- Upgrade to v2.5.9.post1 by @WoosukKwon in https://github.com/vllm-project/flash-attention/pull/6
- use global function rather than lambda by @youkaichao in https://github.com/vllm-project/flash-attention/pull/7
- Update torch to 2.4 by @SageMoore in https://github.com/vllm-project/flash-attention/pull/8
- Add CUDA 11.8 by @WoosukKwon in https://github.com/vllm-project/flash-attention/pull/9

#### [v2.5.9.post1](https://github.com/vllm-project/flash-attention/releases/tag/v2.5.9.post1) — 2024-06-07
- Upgrade to torch 2.3.1 by @WoosukKwon in https://github.com/vllm-project/flash-attention/pull/5
- Upgrade to v2.5.9.post1 by @WoosukKwon in https://github.com/vllm-project/flash-attention/pull/6

#### [v2.5.9](https://github.com/vllm-project/flash-attention/releases/tag/v2.5.9) — 2024-05-31
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/flash-attention/releases/tag/v2.5.9)._

#### [v2.5.8.post3](https://github.com/vllm-project/flash-attention/releases/tag/v2.5.8.post3) — 2024-05-27
- Expose out in python API by @Yard1 in https://github.com/vllm-project/flash-attention/pull/2
- Don't use kwargs in autograd functions by @Yard1 in https://github.com/vllm-project/flash-attention/pull/3


### Next community release (planned)


_Nothing explicit queued (no open milestones / roadmap RFCs in cache)._

## vllm-project/guidellm (watch)

Release page: [https://github.com/vllm-project/guidellm/releases](https://github.com/vllm-project/guidellm/releases)

### Shipped (what went in)

#### [v0.8.1](https://github.com/vllm-project/guidellm/releases/tag/v0.8.1) — 2026-10-08
- Add deprecations for list based rate/constraint by @sjmonson in https://github.com/vllm-project/guidellm/pull/1213
- Add a new benchmark status to indicate post-processing state by @sjmonson in https://github.com/vllm-project/guidellm/pull/1236
- Feature: knee detection with adaptive concurrency runs by @Rehan164 in https://github.com/vllm-project/guidellm/pull/1199
- Added metrics-based configurable warning system. by @jaredoconnell in https://github.com/vllm-project/guidellm/pull/1246

#### [v0.8.0](https://github.com/vllm-project/guidellm/releases/tag/v0.8.0) — 2026-09-30
- websockets backend now tracks round-trip metrics
- vLLM in-process batch processing
- rhaiis/concurrent-100k-1k-equal.json -- very large context
- rhaiis/concurrent-1k-1k-equal.json -- prefill/decode balanced
- rhaiis/concurrent-1k-1k-multiturn.json --- Multi-turn with prefix caching
- rhaiis/concurrent-2ki-128-equal.json -- Prefill-heavy
- rhaiis/concurrent-512-2ki-norm.json -- Generation-heavy
- rhaiis/concurrent-8k-1k-equal.json -- Large context
- rhaiis/concurrent-8k-800-norm.json -- Large context with sequence length
- Partial WEKA Trace Format Support (without subagents) by @SkiHatDuckie in https://github.com/vllm-project/guidellm/pull/972
- Subagent Conversation Support by @jaredoconnell in https://github.com/vllm-project/guidellm/pull/935
- feat: capture cached_tokens from prompt_tokens_details in usage metrics by @flexwang in https://github.com/vllm-project/guidellm/pull/994
- Add WebSocket round-trip metrics (Time To Last Round Trip and Avg RTT) by @dreamer-89 in https://github.com/vllm-project/guidellm/pull/850
- Switch current trace formats to use a DAG by @SkiHatDuckie in https://github.com/vllm-project/guidellm/pull/1012
- Add vLLM Python batch backend for micro-batched inference by @maryamtahhan in https://github.com/vllm-project/guidellm/pull/736

#### [v0.7.4](https://github.com/vllm-project/guidellm/releases/tag/v0.7.4) — 2026-09-16
- Change to the methodology around tracking token latency and throughput events. See #1078 for full details of the problem.
- Bound token events by when they occur in https://github.com/vllm-project/guidellm/pull/1079
- Pull pending requests into a worker only when a consumer is waiting in https://github.com/vllm-project/guidellm/pull/1042
- [GitHub Actions]: Bump docker/setup-qemu-action from 4.2.0 to 4.3.0 in https://github.com/vllm-project/guidellm/pull/1129
- [GitHub Actions]: Bump redhat-actions/buildah-build from 3.0.2 to 3.1.0 in https://github.com/vllm-project/guidellm/pull/1062
- [GitHub Actions]: Bump redhat-actions/buildah-build from 2.13 to 3 in https://github.com/vllm-project/guidellm/pull/1036
- [GitHub Actions]: Bump redhat-actions/push-to-registry from 2.8 to 3 in https://github.com/vllm-project/guidellm/pull/1037

#### [v0.7.3](https://github.com/vllm-project/guidellm/releases/tag/v0.7.3) — 2026-07-31
- A minor improvement reports unusable LLM responses more gracefully.
- bug(openai): support structured chat content metadata for OpenAI backend endpoint by @Prasannajaga in https://github.com/vllm-project/guidellm/pull/947
- Add py.typed marker for PEP 561 compliance by @arijitroy003 in https://github.com/vllm-project/guidellm/pull/951

#### [v0.7.2](https://github.com/vllm-project/guidellm/releases/tag/v0.7.2) — 2026-07-23
- Restored the ability to configure a default directory for report outputs, with the GUIDELLM_DEFAULT_RESULTS_DIR environment variable.
- Added support for synthetic image and video data generation.
- Added support for generating graph images using `--output kind=plot,path=<file>`. The image type is inferred from the file extension, including SVG, PNG, and PDF.
- Added support for early exit from multi-strategy benchmarks when errors occur. (For example, when running a constant profile with multiple increasing rates, the benchmark will exit when the first rate fails rather than continuing to run higher rates which are likely to fail as well.). For example, `--constraint kind=max_errors,count=1,stopping_scope=all` will exit the benchmark when the first error occurs.
- feat: synthetic image and video data generation for VLM benchmarking by @zakariaelh in https://github.com/vllm-project/guidellm/pull/732
- Feat/cross rate early exit by @ushaket in https://github.com/vllm-project/guidellm/pull/605
- feat: Add graph plotting support for benchmarks by @Prasannajaga in https://github.com/vllm-project/guidellm/pull/923
- Modernize benchmark from-file by @dbutenhof in https://github.com/vllm-project/guidellm/pull/927
- Handle repeated `--output` specifications consistently across run and from-file by @Pragadeesh122 in https://github.com/vllm-project/guidellm/pull/936
- Update `guidellm preprocess dataset` syntax to 0.7.x CLI style by @dbutenhof in https://github.com/vllm-project/guidellm/pull/943
- Added more useful error messages for kind inputs by @jaredoconnell in https://github.com/vllm-project/guidellm/pull/949
- Renamed `guidellm benchmark from-file` to `guidellm export` by @jaredoconnell in https://github.com/vllm-project/guidellm/pull/960
- Add a setting to configure the default working dir by @sjmonson in https://github.com/vllm-project/guidellm/pull/916
- Add example: benchmarking with local tokenizer and custom JSONL dataset by @miglis in https://github.com/vllm-project/guidellm/pull/915

#### [v0.7.1](https://github.com/vllm-project/guidellm/releases/tag/v0.7.1) — 2026-07-02
- The `--override` option now supports overriding sub-benchmark (per-strategy) constraints. For example, `--constraint kind=max_duration,seconds=30 --override constraint[0].seconds 10,20` will apply a 10 second constraint to the first strategy, and a 20 second constraint to the second strategy.
- Support for per sub-benchmark constraints by @sjmonson in https://github.com/vllm-project/guidellm/pull/877


### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [Backlog](https://github.com/vllm-project/guidellm/milestone/4) _(milestone · due TBD · 8/16 issues closed · 0 open PRs)_ — The Backlog milestone collects issues which have been triaged and determined not to fit within the currently planned release milestones.- [v0.9.0](https://github.com/vllm-project/guidellm/milestone/19) _(milestone · due 2026-12-07 · 8/12 issues closed · 0 open PRs)_ — vLLM OMNI TTS support plus short-term enhancements we need before RHAI 3.7 timeframe- [v1.0.0](https://github.com/vllm-project/guidellm/milestone/13) _(milestone · due 2027-01-12 · 11/41 issues closed · 3 open PRs)_ — Tasks for the v1.0 release: align with RHAI 3.7 GA. Planning freeze 12/11/2026, code freeze 1/20/2027
## vllm-project/humming (watch)

Release page: [https://github.com/vllm-project/humming/releases](https://github.com/vllm-project/humming/releases)

### Shipped (what went in)

#### [v0.1.20](https://github.com/vllm-project/humming/releases/tag/v0.1.20) — 2026-11-16
- feat(weight): add packed weight type conversion by @jinzhen-lin in https://github.com/vllm-project/humming/pull/207

#### [v0.1.19](https://github.com/vllm-project/humming/releases/tag/v0.1.19) — 2026-10-30
- Add Windows support to CI/CD pipeline. by @chinazhangchao in https://github.com/vllm-project/humming/pull/141

#### [v0.1.18](https://github.com/vllm-project/humming/releases/tag/v0.1.18) — 2026-10-21
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/humming/releases/tag/v0.1.18)._

#### [v0.1.17](https://github.com/vllm-project/humming/releases/tag/v0.1.17) — 2026-10-14
- feat: add `AGENTS.md` by @jinzhen-lin in https://github.com/vllm-project/humming/pull/88
- feat(schema): add Quark checkpoint support by @jinzhen-lin in https://github.com/vllm-project/humming/pull/93
- [Perf] Optimize Hopper MXFP4 × FP8_BLOCK grouped MoE prefill by @LopezCastroRoberto in https://github.com/vllm-project/humming/pull/95
- feat(umma): add umma fp8/fp4/int8 support by @jinzhen-lin in https://github.com/vllm-project/humming/pull/105
- [Perf] Optimize Hopper MXFP4 × FP8_BLOCK indexed MoE prefill by @LopezCastroRoberto in https://github.com/vllm-project/humming/pull/115
- feat(kernel): add e0mx types and mixed-precision GEMM by @jinzhen-lin in https://github.com/vllm-project/humming/pull/135
- feat(cuda): add ldmatrix integer dequantization by @jinzhen-lin in https://github.com/vllm-project/humming/pull/139

#### [v0.1.16](https://github.com/vllm-project/humming/releases/tag/v0.1.16) — 2026-09-22
- [CI] Hook up humming to vLLM Buildkite CI by @mgoin in https://github.com/vllm-project/humming/pull/83
- [CI] Hook up DGX Spark runner and add cubin patching to sm121 by @mgoin in https://github.com/vllm-project/humming/pull/84
- [CI] Align B200/Spark images and fix Spark runner issue by @mgoin in https://github.com/vllm-project/humming/pull/86
- Add PyPI package metadata and installation instructions by @mgoin in https://github.com/vllm-project/humming/pull/90

#### [v0.1.15](https://github.com/vllm-project/humming/releases/tag/v0.1.15) — 2026-09-15
- feat(ppu): add ppu zw810/zw810e support by @jinzhen-lin in https://github.com/vllm-project/humming/pull/82


### Next community release (planned)


_Nothing explicit queued (no open milestones / roadmap RFCs in cache)._

## vllm-project/llm-compressor (watch)

Release page: [https://github.com/vllm-project/llm-compressor/releases](https://github.com/vllm-project/llm-compressor/releases)

### Shipped (what went in)

#### [0.9.0.6](https://github.com/vllm-project/llm-compressor/releases/tag/0.9.0.6) — 2026-11-10
- [Hotfix for 0.9.0] Relax dependency upper bounds by @dhuangnm in https://github.com/vllm-project/llm-compressor/pull/3424

#### [0.10.0.5](https://github.com/vllm-project/llm-compressor/releases/tag/0.10.0.5) — 2026-11-09
- [Hotfix for 0.10.0] Relax dependency upper bounds by @dhuangnm in https://github.com/vllm-project/llm-compressor/pull/3422

#### [0.15.0](https://github.com/vllm-project/llm-compressor/releases/tag/0.15.0) — 2026-10-29
- **HIGGS autoquantization (#3028):** `get_higgs_config` selects optimal quantization schemes for each layer to maximize estimated accuracy under a target average bitwidth.
- **Block-wise QAD (#3029):** `QADModifier` distills against cached, unquantized subgraph outputs without requiring a teacher model.
- **Layerwise compression and offloading (#3162, #3221, #3228):** Converts large checkpoints one subgraph at a time using CPU/pinned-memory staging and background prefetching.
- **REAP and MoNe (#3281, #3343):** Enables direct checkpoint pruning using per-expert saliency reports. MoNe collapses low-saliency experts into "novice" vectors for higher throughput.
- **Faster observers (#3348, #3233):** Exponential E8M0 grids make MXFP4 MSE observation approximately 6× faster. A shared MSE/iMatrix Triton kernel delivers 1.2–3.4× NVFP4A16 speedups.
- **Model-free PTQ and MXFP6 (#3262, #3250, #3286):** Adds offline SpinQuant R1/R2 rotations, converter chains, `max_workers="auto"`, and MXFP6A16/A8 support.
- **Expanded model and hardware coverage:** Adds a GPTQ Triton kernel for Intel XPU (#3339) and Transformers `MtpModel` loading for MTP layers (#3225).
- **AWQ integration:** The supported composition order is `AWQ → Quantization → QAD`.
- **Shared calibration:** Reuses one calibration dataset with the preceding modifier.
- **Joint training:** Supports training N targets per subgraph.
- **Loss and optimization:** Supports FP32 MSE loss, AdamW with FP32 master weights, dynamic loss scaling, gradient accumulation, and gradient clipping.
- **Validation:** Uses a deterministic 10% validation hold-out.
- **Weight observation:** Re-observes weights before training, at each epoch, and before finalization.
- **Layerwise decompression:** Added to the sequential pipeline, avoiding upfront decompression of quantized models before passing them to `oneshot`.
- **Layerwise compression:** Subgraphs can be eagerly compressed after calibration.

#### [0.12.0.3](https://github.com/vllm-project/llm-compressor/releases/tag/0.12.0.3) — 2026-10-29
- [Hotfix for llmcompressor 0.12.0] Relax dependency upper bounds by @dhuangnm in https://github.com/vllm-project/llm-compressor/pull/3392

#### [0.7.1.5](https://github.com/vllm-project/llm-compressor/releases/tag/0.7.1.5) — 2026-10-27
- [Hotfix for llmcompressor 0.7.1] Relax dependency upper bounds by @dhuangnm in https://github.com/vllm-project/llm-compressor/pull/3399

#### [0.14.0.1](https://github.com/vllm-project/llm-compressor/releases/tag/0.14.0.1) — 2026-10-22
- [Hotfix for 0.14.0] Remove upper bounds for a few dependencies by @dhuangnm in https://github.com/vllm-project/llm-compressor/pull/3350


### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [#2905 [RFC] AutoRound Q3 2026 Roadmap](https://github.com/vllm-project/llm-compressor/issues/2905) _(roadmap · roadmap)_ — In Q3 2026, the AutoRound team will continue contributing to LLM Compressor, with a focus on strengthening serving-oriented quantization validation and enablement.


Focus areas:

-  Broad low-bit ...- [#3452 [RFC] Sequential Pipeline Calibration Performance Improvements](https://github.com/vllm-project/llm-compressor/issues/3452) _(rfc · open RFC/proposal)_ — # RFC: Sequential Pipeline Calibration Performance

Looking for feedback on the following ideas for better performance in LLM-Compressor

## Motivation

This RFC proposes a collection of performanc...- [#2974 [RFC] Reasoning-Aware Compression (RAC): on-policy CoT calibration for reasoning models](https://github.com/vllm-project/llm-compressor/issues/2974) _(rfc · open RFC/proposal)_ — (see [@HDCharles comment below,](https://github.com/vllm-project/llm-compressor/issues/2974#issuecomment-6292253664) the task has been altered ~~pray i do not alter it further~~)

# [RFC] Reasoning...- [#3412 [RFC] Add OSFP4 to LLM Compressor](https://github.com/vllm-project/llm-compressor/issues/3412) _(rfc · open RFC/proposal)_ — ## Summary and scope

[OSFP4](https://arxiv.org/abs/2610.08231) jointly optimizes diagonal smoothing
and NVFP4 block scales. This RFC proposes upstreaming the existing
[OSFP4 modifier](https://gith...- [#3479 [RFC] [Perf] [Help Wanted] Automatic batch size selection, better data collators](https://github.com/vllm-project/llm-compressor/issues/3479) _(rfc · open RFC/proposal)_ — ## Purpose ##
* Greatly improve LLM-Compressor performance by setting better defaults for batching
* Decide a default choice for the data collator and batch size which maximizes calibration through...- [#3487 [RFC] NVFP4+ support: FP4 E2M1 with UE5M3 block scales](https://github.com/vllm-project/llm-compressor/issues/3487) _(rfc · open RFC/proposal)_ — ## Summary

Standard NVFP4 uses **UE4M3 block scales**, whose limited range can reduce precision for small blocks or cause scale underflow without a per-tensor FP32 global scale. Global scaling mit...- [#3508 [RFC][Perf] Simulated quantized forwards for calibration](https://github.com/vllm-project/llm-compressor/issues/3508) _(rfc · open RFC/proposal)_ — Part of the Q4 roadmap (#3268) → Performance Improvements → **1. Quantized forwards**.

I have done some tests and results are shown below.

## Problem

Calibration runs in full precision today: `c...- [#3387 [RFC] QuaRot and FlexSmooth integration in llm-compressor](https://github.com/vllm-project/llm-compressor/issues/3387) _(rfc · open RFC/proposal)_ — # [RFC] Integrating QuaRot and FlexSmooth into LLM Compressor

## Summary

I implemented `QuaRotModifier` and `FlexSmoothModifier` in LLM Compressor and completed the GLM-5.2 workflow, from model t...- [#3484 [RFC] A command-line interface for llm-compressor: `llmcompressor <verb>` over the existing Python entrypoints](https://github.com/vllm-project/llm-compressor/issues/3484) _(rfc · open RFC/proposal)_ — **Status:** proposal / request for comment
**Repo:** vllm-project/llm-compressor
**Type:** RFC
**Scope:** one new `console_scripts` entry and one new `cli/` package. No change to any library API, n...
## vllm-project/production-stack (watch)

Release page: [https://github.com/vllm-project/production-stack/releases](https://github.com/vllm-project/production-stack/releases)

### Shipped (what went in)

#### [vllm-stack-0.1.14](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.14) — 2026-11-07
- _No feature bullets extracted — see [full notes](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.14)._

#### [vllm-stack-0.1.13](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.13) — 2026-09-29
- feat(helm): support externally-managed PVC via pvcExistingClaimName (#938) by @Anai-Guo in https://github.com/vllm-project/production-stack/pull/988
- [Bugfix][Helm] skip lmcache dashboard when cache server is disabled by @bitnik in https://github.com/vllm-project/production-stack/pull/987
- [BugFux] Fix help text formatting for Sentry sample rates in argument parser t… by @xiaoajie738 in https://github.com/vllm-project/production-stack/pull/946
- [CI/Build] Add Gatekeeper aggregate status check for auto-merge by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/1015
- [Router][Bugfix] Handle all router types correctly in proxy_multipart_request by @shernshiou in https://github.com/vllm-project/production-stack/pull/1021
- [Bugfix] Align vllm version in requirements-test.txt with pyproject.toml by @arijitroy003 in https://github.com/vllm-project/production-stack/pull/1009
- feat(operator): support shmSize on VLLMRuntime for tensor parallelism (#899) by @Anai-Guo in https://github.com/vllm-project/production-stack/pull/994
- [CI/Build] Add CODEOWNERS for automated PR review assignment by @arijitroy003 in https://github.com/vllm-project/production-stack/pull/1011
- Feat(helm): Modify the existing serviceAccount for use by router and lora-controller by @ghkdwlgns612 in https://github.com/vllm-project/production-stack/pull/1005
- [CI/Build] Move test scripts and assets from .github/ to tests/ (part of #531) by @ighutake-debug in https://github.com/vllm-project/production-stack/pull/1024
- [Doc] Fix references to non-existent tutorial values files by @latent-9 in https://github.com/vllm-project/production-stack/pull/1026
- [CI/Build] Add checkout to Helm functionality jobs by @lfsun02 in https://github.com/vllm-project/production-stack/pull/1027
- [Router][Bugfix] Return 400 for malformed request payloads by @lfsun02 in https://github.com/vllm-project/production-stack/pull/1017
- [CI/Build] Clean up timed-out K8s E2E runs and fail fast on backend exits by @lfsun02 in https://github.com/vllm-project/production-stack/pull/1031
- [Feat] Migrate inference kgateway to agentgateway by @danehans in https://github.com/vllm-project/production-stack/pull/1033

#### [vllm-stack-0.1.12](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.12) — 2026-07-24
- [CI/Build] Anchor Chart.yaml version grep to start of line by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/944
- Add per-model vLLM observability dashboard by @brokedba in https://github.com/vllm-project/production-stack/pull/948
- [Bugfix][Router] Fix stale Prometheus endpoint health metrics (#888) by @prashansapkota in https://github.com/vllm-project/production-stack/pull/936
- [Bugfix][Dashboard] Dedup healthy_pods_total across router replicas by @banlor in https://github.com/vllm-project/production-stack/pull/943
- [Bugfix] fix tutorial wrong link by @jinjiaKarl in https://github.com/vllm-project/production-stack/pull/947
- [FEAT] add support for customiziable runtimeClass & podAnnotaions by @mahmoudk1000 in https://github.com/vllm-project/production-stack/pull/958
- [FEAT][Helm] Support setting env for router by @treydock in https://github.com/vllm-project/production-stack/pull/954
- [Doc] Add V100 (CC 7.0) legacy GPU deployment tutorial by @amit-chaubey in https://github.com/vllm-project/production-stack/pull/973
- [Bugfix][Router] Sanitize prefiller payload in disagg-prefill (stream, min_tokens) by @lcz1998 in https://github.com/vllm-project/production-stack/pull/971
- [Bugfix] Upgrade multipart to 0.0.32 by @shernshiou in https://github.com/vllm-project/production-stack/pull/956
- [Bugfix] Correct default runtime class to nvidia by @immanuel-peter in https://github.com/vllm-project/production-stack/pull/974
- [Feat] Add extraVolumes/extraVolumeMounts to routerSpec for readOnlyRootFilesystem by @immanuel-peter in https://github.com/vllm-project/production-stack/pull/975
- [Feat] Add per-model custom labels and podLabels to modelSpec by @NasAmin in https://github.com/vllm-project/production-stack/pull/949
- [Router] Add prefix_min_match_length threshold to PrefixAwareRouter by @ywc668 in https://github.com/vllm-project/production-stack/pull/959
- feat(helm/raycluster): pass through annotations and podAnnotations (#962) by @Anai-Guo in https://github.com/vllm-project/production-stack/pull/980

#### [vllm-stack-0.1.11](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.11) — 2026-05-07
- feat(helm) add PDB per deployment by @enneitex in https://github.com/vllm-project/production-stack/pull/851
- Add production-ready vLLM CoreWeave CKS terraform stack by @brokedba in https://github.com/vllm-project/production-stack/pull/834
- [Feat][Router] Add disaggregated prefill orchestrated routing by @yahavb in https://github.com/vllm-project/production-stack/pull/777
- [bugfix] deprecate disable log request by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/885
- feat(helm): add configurable NodePort to router service by @keyuchen21 in https://github.com/vllm-project/production-stack/pull/875
- [bugfix] fix cache server start command by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/872
- feat(helm) add monitoring conf as a sub chart by @enneitex in https://github.com/vllm-project/production-stack/pull/860
- [Bugfix] Forward backend Content-Type in StreamingResponse by @shernshiou in https://github.com/vllm-project/production-stack/pull/880
- bugfix: omit replicas field when autoscaling is enabled by @Isakgicu in https://github.com/vllm-project/production-stack/pull/891
- [Feat][Operator] Add prefixaware and kvaware routing options to VLLMRouter CRD by @keyuchen21 in https://github.com/vllm-project/production-stack/pull/881
- [Bugfix] Reduce RBAC permissions for secrets to least privilege by @EzgiTastan in https://github.com/vllm-project/production-stack/pull/894
- [CI/Build] Add .dockerignore to exclude test files from Docker builds by @EzgiTastan in https://github.com/vllm-project/production-stack/pull/895
- [Feat] Add generic cache-server resources support for InfiniBand/RDMA by @happytreees in https://github.com/vllm-project/production-stack/pull/898
- [Feat][Router] make healthcheck values configurable by @max-wittig in https://github.com/vllm-project/production-stack/pull/906
- [Router] Add reply and heartbeat port options for KV-aware routing by @can-sun in https://github.com/vllm-project/production-stack/pull/908

#### [vllm-stack-0.1.10](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.10) — 2026-02-27
- Add servingEngineSpec environment variable by @shernshiou in https://github.com/vllm-project/production-stack/pull/799
- [Fix] Handle missing max_tokens in disaggregated prefill requests by @keyuchen21 in https://github.com/vllm-project/production-stack/pull/797
- [Router]: add routes for Image and Audio API by @nmiguel in https://github.com/vllm-project/production-stack/pull/820
- [Router][Fix]: fixed name of images/edits endpoint by @nmiguel in https://github.com/vllm-project/production-stack/pull/822
- Update contact information in README.md by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/821
- mention resources at the values.yaml as valid option by @eladmotola in https://github.com/vllm-project/production-stack/pull/806
- [Doc] Update README for global env on servingEngineSpec by @shernshiou in https://github.com/vllm-project/production-stack/pull/814
- feat(helm): add standard Kubernetes labels to deployments and services by @keyuchen21 in https://github.com/vllm-project/production-stack/pull/810
- [BugFix][Feat]: fix serviceEngineSpec probe field and improve probe management in helm template by @emanuelecassese in https://github.com/vllm-project/production-stack/pull/809
- [Bugfix] Increase router default memory size by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/804
- [FEAT] Add per-model token and error Prometheus metrics (part of #699) by @ardecode in https://github.com/vllm-project/production-stack/pull/813
- [CI/CD] Add stable router image by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/823
- [Feat] Add toleration for vllmRunTimes by @mahmoudk1000 in https://github.com/vllm-project/production-stack/pull/825
- [Feat] Operator : add GPUType for resources to replace "nvidia.com/gpu" in vllmruntime by @dotmobo in https://github.com/vllm-project/production-stack/pull/829
- [Bugfix] Update aiohttp and python-multipart by @shernshiou in https://github.com/vllm-project/production-stack/pull/831

#### [vllm-stack-0.1.9](https://github.com/vllm-project/production-stack/releases/tag/vllm-stack-0.1.9) — 2026-01-30
- [Feat] Add imagePullSecrets support for router and cache-server deplo… by @HanFa in https://github.com/vllm-project/production-stack/pull/762
- [Feat] Add production-ready vLLM Nebius MK8s terraform tutorial by @brokedba in https://github.com/vllm-project/production-stack/pull/748
- [Feat] Allow declaring modelSpec resources directly by @danhubern in https://github.com/vllm-project/production-stack/pull/729
- [Router] Introduction of /v1/responses endpoint by @sebastiaanvduijn in https://github.com/vllm-project/production-stack/pull/691
- [Bugfix][Router] Fix router startup race when using multiple replicas by @bcdonadio in https://github.com/vllm-project/production-stack/pull/768
- [Docs] Correct parameter in transcription API tutorial by @davidgao7 in https://github.com/vllm-project/production-stack/pull/685
- [Bugfix] Concurrent requests to model are currently limited to 100 due to aiohttp default by @dermodmaster in https://github.com/vllm-project/production-stack/pull/767
- Update nixlPeerHost to pd-llama-decode-engine-service by @Xunzhuo in https://github.com/vllm-project/production-stack/pull/771
- [Feat] Production Stack Router: Add OpenTelemetry tracing support with W3C context propagation by @HanFa in https://github.com/vllm-project/production-stack/pull/772
- [Feat]: Add support for chatTemplates by @mahmoudk1000 in https://github.com/vllm-project/production-stack/pull/779
- [Build][Router] Update vllm to v0.13.0 by @shernshiou in https://github.com/vllm-project/production-stack/pull/770
- [Feat] Add nodeSelectorTerms for vllmRunTimes by @mahmoudk1000 in https://github.com/vllm-project/production-stack/pull/778
- Update calendar link for community meetings by @ruizhang0101 in https://github.com/vllm-project/production-stack/pull/783
- Update the documentation of the semantic router deployment to use helm by @szedan-rh in https://github.com/vllm-project/production-stack/pull/786
- [Build][Router] Update aiohttp by @shernshiou in https://github.com/vllm-project/production-stack/pull/793


### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [#855 [Roadmap] vLLM Production Stack 2026 Roadmap](https://github.com/vllm-project/production-stack/issues/855) _(roadmap · roadmap)_ — ## Router

- [ ] (P0) XpYd disaggregated prefill support
- [ ] (P1) Routing to external providers like OpenAI or Anthropic (#883 #902 )
- [ ] (P1) Router-side request queuing support (#876 #905 )
-...
## vllm-project/recipes (watch)

Release page: [https://github.com/vllm-project/recipes/releases](https://github.com/vllm-project/recipes/releases)

### Shipped (what went in)

_No stable releases stored yet. Run fetch / releases with a GitHub token._

### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [#1128 [RFC] Add Moore Threads MUSA / MTT S5000 support to vLLM Recipes](https://github.com/vllm-project/recipes/issues/1128) _(rfc · open RFC/proposal)_ — ## Summary

Add Moore Threads MUSA / MTT S5000 support to vLLM Recipes in one PR, including the shared command-generation support and one concrete model recipe.

## Scope

- Add a restricted `mtt_s...
## vllm-project/router (watch)

Release page: [https://github.com/vllm-project/router/releases](https://github.com/vllm-project/router/releases)

### Shipped (what went in)

#### [v0.1.18](https://github.com/vllm-project/router/releases/tag/v0.1.18) — 2026-11-30
- **Prefix reuse on full and hybrid attention models.** The router uses the engine’s block hashes to find the longest prompt prefix that all required cache groups can restore. A missing sliding-window block limits reuse even when the full-attention group has a longer match. This also improves partial-prefix accounting for compressed MLA layouts and adds HTTP layouts for HY4 Flash FP8 and BF16. [#493](https://github.com/vllm-project/router/pull/493) [#554](https://github.com/vllm-project/router/pull/554) [#517](https://github.com/vllm-project/router/pull/517)
- **Prefill/decode (P/D) worker selection.** In sequential P/D, eligible policies can choose the decode worker when prefill completes, using the load at dispatch time. Transfers that need a decode destination up front keep their original worker. KV-aware decode ranks workers by their projected context-token load, including the incoming tokens they would need to process. Equal projections favor the worker that can reuse more of the prefix. [#500](https://github.com/vllm-project/router/pull/500) [#519](https://github.com/vllm-project/router/pull/519)
- **Agent scheduling.** Program scheduling can learn the interval between a completed request and the next call in the same Program, then use that interval to set KV retention. DeepSeek Harness clients can identify successive turns with `x-deepseek-harness-session-id`. [#546](https://github.com/vllm-project/router/pull/546) [#636](https://github.com/vllm-project/router/pull/636)
- **gRPC completions.** Regular gRPC pools accept a single text or token-ID prompt on `/v1/completions`. Static gRPC P/D pools forward the same single token-ID prompt to both stages for streaming and non-streaming requests. [#592](https://github.com/vllm-project/router/pull/592) [#563](https://github.com/vllm-project/router/pull/563)
- **Data-parallel E/P/D serving.** In encoder/prefill/decode deployments, the router selects the receiving replica before encoding and pins the HTTP request to that rank. Mooncake PUSH accepts a control address for each consumer rank. [#507](https://github.com/vllm-project/router/pull/507)
- **Worker discovery and cache compatibility.** The router can discover HTTP worker cache metadata through `/metrics` and checks prefix-hash compatibility per rank during registration. If a worker reports a new vLLM instance ID at the same address, the router can check it again and restore cache credit. [#520](https://github.com/vllm-project/router/pull/520) [#514](https://github.com/vllm-project/router/pull/514) [#515](https://github.com/vllm-project/router/pull/515)
- **Recovery from missed KV events.** The index tracks recovery separately for each event source. Replay retries from the first unapplied sequence and reconciles buffered live events before restoring cache credit. Regular and P/D routing also recheck cache credit at selection time, while preserving the known input cost when cache information becomes stale after a worker registration change. [#531](https://github.com/vllm-project/router/pull/531) [#622](https://github.com/vllm-project/router/pull/622) [#513](https://github.com/vllm-project/router/pull/513) [#594](https://github.com/vllm-project/router/pull/594)
- **Token counts for admission.** On colocated workers, Program scheduling can use prepared input-token counts for admission and retained-context accounting. The default `exact` mode applies a count after verification against engine-reported usage and falls back to estimation when verification is unavailable. HTTP chat tokenization is a separate opt-in. The P/D Program scheduler continues to estimate. [#460](https://github.com/vllm-project/router/pull/460)
- **Affinity and tie-breaking.** P/D decode session affinity distinguishes named LoRA adapters, so requests for different adapters can maintain separate bindings. Cache-aware and KV-aware routing spread otherwise equal choices across eligible workers. [#510](https://github.com/vllm-project/router/pull/510) [#534](https://github.com/vllm-project/router/pull/534) [#583](https://github.com/vllm-project/router/pull/583)
- **Health probes.** With `--api-key` configured, the router sends its bearer token on health probes to trusted HTTP workers, including static and Kubernetes-registered P/D workers. IGW-discovered workers receive no router credentials on those probes. [#225](https://github.com/vllm-project/router/pull/225) [#581](https://github.com/vllm-project/router/pull/581)
- **Proxy limits.** Fallback routes now receive the global body limits, request IDs and CORS handling. Oversized streamed requests to the transparent proxy return HTTP 413. [#485](https://github.com/vllm-project/router/pull/485) [#529](https://github.com/vllm-project/router/pull/529)
- **Worker load.** Canceling a P/D request while reading a decode error response releases only that request’s load, and the per-URL gauge tracks in-flight work across worker replacement. [#200](https://github.com/vllm-project/router/pull/200) [#466](https://github.com/vllm-project/router/pull/466)
- **Streaming and token offsets.** Merged P/D log probabilities use Unicode character offsets for multibyte text. Appending a token after text emits only the new text. The gRPC frontend waits for generated output before signaling the first output and ignores aborted responses. [#288](https://github.com/vllm-project/router/pull/288) [#287](https://github.com/vllm-project/router/pull/287) [#596](https://github.com/vllm-project/router/pull/596)

#### [v0.1.17](https://github.com/vllm-project/router/releases/tag/v0.1.17) — 2026-11-04
- **Extended KV-aware routing** with cost-based worker selection, affinity routing, held-block TierMatch segments, and P/D disaggregation support, plus stricter KV-index event decoding and live/replay validation. ([#371](https://github.com/vllm-project/router/pull/371), [#392](https://github.com/vllm-project/router/pull/392), [#386](https://github.com/vllm-project/router/pull/386), [#370](https://github.com/vllm-project/router/pull/370), [#352](https://github.com/vllm-project/router/pull/352), [#401](https://github.com/vllm-project/router/pull/401))
- **Grew the Rust gRPC frontend**: L0 encoding cache wiring, L1 prefix encoding cache, `/v1/completions` with token-id prompts, P/D disaggregation on the gRPC path, and shared cached L0 token IDs with `PreparedChat`. ([#340](https://github.com/vllm-project/router/pull/340), [#374](https://github.com/vllm-project/router/pull/374), [#409](https://github.com/vllm-project/router/pull/409), [#410](https://github.com/vllm-project/router/pull/410), [#389](https://github.com/vllm-project/router/pull/389))
- **Advanced Program-scoped PD scheduling** with bounded prefill permits and warm remote KV reuse with automatic TTL, plus workflow-prediction shadow profiles. ([#388](https://github.com/vllm-project/router/pull/388), [#461](https://github.com/vllm-project/router/pull/461), [#375](https://github.com/vllm-project/router/pull/375))
- **Added `sticky_least_loaded`** for sticky routing with load balancing. ([#347](https://github.com/vllm-project/router/pull/347))
- **Added EPD routing with JSON metadata**. ([#266](https://github.com/vllm-project/router/pull/266))
- Prepared exact single-prompt Completion inputs and used them for KV-aware HTTP routing. ([#339](https://github.com/vllm-project/router/pull/339), [#396](https://github.com/vllm-project/router/pull/396))
- Cut redundant JSON copies on `/v1/chat/completions` across chat parsing, Rust gRPC request paths, and SSE. ([#449](https://github.com/vllm-project/router/pull/449))
- Used `parking_lot` Mutex in `TokenBucket`, and sent `Retry-After` with rate-limit 429 responses. ([#385](https://github.com/vllm-project/router/pull/385), [#281](https://github.com/vllm-project/router/pull/281))
- Stripped hop-by-hop headers named by `Connection` in both directions and treated `Proxy-Connection` as hop-by-hop. ([#358](https://github.com/vllm-project/router/pull/358), [#456](https://github.com/vllm-project/router/pull/456))
- Skipped unhealthy workers in proxy GET endpoints and cache-aware load stats; restored prefix affinity for token and chat prompts; reported initial health for registered workers; deregistered workers on Kubernetes `Ready=False` or selector mismatch. ([#232](https://github.com/vllm-project/router/pull/232), [#319](https://github.com/vllm-project/router/pull/319), [#454](https://github.com/vllm-project/router/pull/454), [#274](https://github.com/vllm-project/router/pull/274), [#379](https://github.com/vllm-project/router/pull/379))
- Fixed premature stop in prefill-only requests, decode request counting while prefill is pending, and end-to-end PD Decode response handling; forwarded user message content parts verbatim. ([#360](https://github.com/vllm-project/router/pull/360), [#373](https://github.com/vllm-project/router/pull/373), [#382](https://github.com/vllm-project/router/pull/382), [#327](https://github.com/vllm-project/router/pull/327))
- **Program-scoped PD scheduling remains opt-in** and is landing as a multi-PR series (`feat(pd)[1/N]`, `[2/N]`). Warm remote KV reuse uses an automatic TTL; calibrate for production workloads. ([#388](https://github.com/vllm-project/router/pull/388), [#461](https://github.com/vllm-project/router/pull/461))
- **Images and packages target vLLM 0.30.0**. Align worker images when enabling newly unskipped gRPC P/D accuracy paths. ([#490](https://github.com/vllm-project/router/pull/490))

#### [v0.1.16](https://github.com/vllm-project/router/releases/tag/v0.1.16) — 2026-10-09
- **Added a Rust gRPC worker backend**, with router-side chat rendering and tokenization, token-ID dispatch through vLLM’s `Inference.GenerateStream` API, and OpenAI-compatible JSON/SSE responses. ([#283](https://github.com/vllm-project/router/pull/283))
- **Introduced opt-in Program-level Progress-TTL scheduling**, grouping related LLM–tool–LLM requests into a Program and controlling admission, pause, and resume decisions to preserve cache continuity across short tool calls. ([#286](https://github.com/vllm-project/router/pull/286))
- **Added pluggable WASM OnRequest middleware**, allowing request modification or rejection before forwarding, with digest pinning, bounded execution queues, and fail-closed error handling. ([#251](https://github.com/vllm-project/router/pull/251))
- **Expanded prefill/decode disaggregation**, adding concurrent dispatch for NIXL push mode and remote TP/DP metadata support for the MoRI IO connector. ([#187](https://github.com/vllm-project/router/pull/187), [#192](https://github.com/vllm-project/router/pull/192))
- Added **homogeneous gRPC worker pools**, model-specific frontend caching, reusable request preparation across retries, and gRPC health checks. Clients continue using HTTP `/v1/chat/completions`, while workers receive prepared token IDs. ([#283](https://github.com/vllm-project/router/pull/283))
- Added a **Program registry and RequestPool** with capacity-aware admission, configurable initial binding, Rank-local resume ordering, and optional cross-Rank placement. Scheduling diagnostics and Prometheus metrics expose runtime decisions and capacity observations. ([#286](https://github.com/vllm-project/router/pull/286))
- Added an **engine-event-driven multi-tier KV placement index**, tracking block residency across device, pinned host memory, disk, and external storage. The implementation supports ownership-aware updates, prefix matching, and replay recovery for event sequence gaps. ([#326](https://github.com/vllm-project/router/pull/326))
- Added **`sha256_cbor` block-sequence hash conformance utilities** and independent Python-generated fixtures, establishing a reproducible identity contract for future request-to-KV-event matching. ([#332](https://github.com/vllm-project/router/pull/332))
- Enabled **`TCP_NODELAY` on client-facing connections**, addressing delayed first SSE chunks and bursty streaming delivery on keep-alive connections. ([#314](https://github.com/vllm-project/router/pull/314))
- Improved **plain-text prompt deserialization**, avoiding unsuccessful sequence parsing and discarded error construction before accepting string prompts. This removes unnecessary parsing overhead for long inputs. ([#325](https://github.com/vllm-project/router/pull/325))
- Added a **bounded L0 exact-match tokenizer cache library**, with entry and estimated-byte limits, LRU eviction, and occupancy and hit/miss metrics. ([#270](https://github.com/vllm-project/router/pull/270))
- Expanded accepted **`reasoning_effort` values** with `none`, `minimal`, `xhigh`, and `max` for Chat Completions and Responses API request types. Preserved assistant reasoning history supplied through the `reasoning_content` compatibility alias, while retaining `reasoning` as the canonical serialized field. ([#234](https://github.com/vllm-project/router/pull/234), [#194](https://github.com/vllm-project/router/pull/194))
- Preserved **model-specific chat roles and extension fields** when forwarding HTTP requests, including roles such as `latest_reminder`. Made JSON Schema key-order preservation an explicit dependency guarantee with regression coverage. ([#301](https://github.com/vllm-project/router/pull/301), [#334](https://github.com/vllm-project/router/pull/334))
- Fixed **repeated response-header preservation**, UTF-8 panics in partial stop checks, and GET proxy URLs containing internal DP `@rank` suffixes. ([#271](https://github.com/vllm-project/router/pull/271), [#272](https://github.com/vllm-project/router/pull/272), [#221](https://github.com/vllm-project/router/pull/221))
- Added **router CPU overhead benchmarks**, expanded ROCm MoRI test coverage, and moved fast checks to GitHub Actions. ([#290](https://github.com/vllm-project/router/pull/290), [#202](https://github.com/vllm-project/router/pull/202), [#282](https://github.com/vllm-project/router/pull/282))


### Next community release (planned)


**Milestones, roadmaps & open RFCs feeding the next drop**
- [#505 [RFC] Rust gRPC EPD roadmap](https://github.com/vllm-project/router/issues/505) _(roadmap · roadmap)_ — Serves #244 roadmap and related to #296 

(Updated on 2026/11/04; First version)

# Rust gRPC EPD roadmap

Encoder-disaggregated serving (E→PD and E→P→D) over the Rust gRPC frontend, on a released ...- [#440 [RFC] first class anthropic /v1/messages routing (roadmap #244 issue 6)](https://github.com/vllm-project/router/issues/440) _(roadmap · roadmap)_ — tracking: #244 (issue 6, native api compatibility). related: #341, #344, #361, #381.

## motivation

vllm serves the anthropic messages api (`POST /v1/messages`), and clients such as claude code an...- [#244 [Help Wanted] vLLM Router 2026 Roadmap](https://github.com/vllm-project/router/issues/244) _(roadmap · roadmap)_ — # vLLM Router 2026 Roadmap Issues

> Planning date: September 8, 2026  
> Code baseline: vLLM Router `main@1d10e71` (identical to upstream `main` at the time of review)  
> Objective: define an act...- [#635 [RFC]: Session affinity as a separate routing module](https://github.com/vllm-project/router/issues/635) _(rfc · open RFC/proposal)_ — > A–D are open. C ([#658](https://github.com/vllm-project/router/pull/658)) and
> D ([#659](https://github.com/vllm-project/router/pull/659)) are drafts.
> They target `main` while stacked on B, so...- [#422 [RFC] Offline fleet capacity simulation and configuration search](https://github.com/vllm-project/router/issues/422) _(rfc · open RFC/proposal)_ — **Proposed parent:** [vLLM Router 2026 Roadmap #244](https://github.com/vllm-project/router/issues/244)  
**Related:** Program scheduling [#285](https://github.com/vllm-project/router/issues/285),...- [#574 [RFC] Direct Mooncake Store event ingestion for shared KV-aware routing](https://github.com/vllm-project/router/issues/574) _(rfc · open RFC/proposal)_ — # RFC #574 Direct Mooncake Store events for KV-aware routing

Parent [#294](https://github.com/vllm-project/router/issues/294) · Router [`main` baseline `3b8c415`](https://github.com/vllm-project/r...- [#294 [RFC]: Event-driven Exact KV-aware Routing](https://github.com/vllm-project/router/issues/294) _(rfc · open RFC/proposal)_ — # Event-driven Exact KV-aware Routing

## Purpose and scope

A Router chooses which inference worker should handle each request. A cache-aware policy can send a request to a worker that is likely t...- [#402 [RFC] Workflow-Conditioned Output Prediction for KV-Capacity Admission](https://github.com/vllm-project/router/issues/402) _(rfc · open RFC/proposal)_ — - **Related changes:**
  - [vllm-project/router#375 — Workflow prediction shadow profiles](https://github.com/vllm-project/router/pull/375)
  - [spencerr221/router#1 — Active output prediction rese...- [#602 [RFC]: Incremental-Benefit TTL Retention for Workflow-Aware Program Scheduling](https://github.com/vllm-project/router/issues/602) _(rfc · open RFC/proposal)_ — **Status:** Draft  
**Scope:** Regular HTTP Program scheduling  
**Related work:** [Multi-tier KV cache placement index, router PR #326](https://github.com/vllm-project/router/pull/326)

## Summary...- [#412 [RFC]: Static Encode registry and independent policy (Phase 1)](https://github.com/vllm-project/router/issues/412) _(rfc · open RFC/proposal)_ — ### 🚀 Feature and motivation

Track the first delivery milestone under #296: integrate statically configured HTTP(S) Encode workers into the native Rust router and route media through an independen...- [#634 [RFC] Refactoring the Router Admission Module Architecture](https://github.com/vllm-project/router/issues/634) _(rfc · open RFC/proposal)_ — **Status** — Proposed for review, 2026-11-26. This RFC covers a single Router serving `POST /v1/chat/completions` through a regular HTTP model pool where prefill and decode run together. The contra...
