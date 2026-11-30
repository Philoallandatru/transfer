# `llama.cpp` vs `Strata` × `KVMem` 手动复现操作手册

> **适用范围**：本手册针对 `C:\Users\Administrator\Documents\ChatGPT\transfer` 中的三份关联报告编写：
> 1. [llama-strata-kvmem-simple.html](file:///C:/Users/Administrator/Documents/ChatGPT/transfer/llama-strata-kvmem-simple.html)（极简速览版）
> 2. [llama-strata-kvmem-executive.html](file:///C:/Users/Administrator/Documents/ChatGPT/transfer/llama-strata-kvmem-executive.html)（高管/专项技术报告）
> 3. [llama-strata-kvmem-dashboard.html](file:///C:/Users/Administrator/Documents/ChatGPT/transfer/llama-strata-kvmem-dashboard.html)（5-Tab 全景 Profiling 仪表盘）
>
> *注：`transfer` 目录中的第 4 个文件 [openknowledge-llm-wiki-showcase.html](file:///C:/Users/Administrator/Documents/ChatGPT/transfer/openknowledge-llm-wiki-showcase.html) 为独立的 OpenKnowledge / LLM Wiki / OKF 架构展示演示稿，不属于本性能基准序列；如需其操作手册请单独说明。*

---

## 0. 报告清单、硬件基线与环境前置检查

### 0.1 本机实测硬件基线
* **OS**：Windows 11 (`10.0.26200`)
* **CPU / RAM**：Core Ultra 7 270K Plus (24C24T) / `87.35 GiB` DDR5
* **目标 GPU (`GPU 0`)**：NVIDIA GeForce RTX 5080（`16,303 MiB = 15.92 GiB`，标称 GDDR7 ~960 GB/s）
* **NVMe SSD**：`C:` (`ZHITAI Ti600 1TB`，存放 Q5 模型与系统)、`D:` (`Seagate ZP1000GV30012`，存放 `kvmem` / `q5` 实验产物)、`G:` (`BIWIN X570 1TB`)

### 0.2 已核验的本地可执行文件与模型资产路径

| 类型 | 名称 | 本机已验证绝对路径 |
|---|---|---|
| 推理引擎 | `llama-server.exe` (`b12211`) | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\llama-b12211-cuda135\llama-server.exe` |
| 推理引擎 | `strata.exe` (`0.1.58`) | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\Strata\engine\strata.exe` |
| Python 环境 | Strata 实验室 `.venv` | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\Strata\.venv\Scripts\python.exe` |
| 推理引擎 | `ninfer-kvmem-server.exe` (`v0.19.1`) | `D:\kvmem\runtime\kvmem-v0.19.1-windows-x64-nvidia-50-unified\workers\ninfer\ninfer-kvmem-server.exe` |
| CUDA 依赖目录 | `kvmem v0.19.1` CUDA Runtime | `D:\kvmem\runtime\kvmem-v0.19.1-windows-x64-nvidia-50-unified\runtime\cuda` |
| 推理引擎 | `strata-poly.exe` (`PolyStrata 0.1.45`) | `E:\kvmem-lab\kvmem-v0.19.1-windows-x64-nvidia-50-unified\workers\polystrata\strata-poly.exe` |
| OOC 探针 | `q5_probe.exe` (P6 / 原生对比) | `D:\q5-strata-compare-20261111\p6\q5_probe.exe` / `D:\q5-strata-compare-20261111\native_np\q5_probe.exe` |
| 前缀快照基准 | `prefix-state-bench.exe` | `C:\Users\Administrator\Documents\Code\my-code\lm-llama\research\prefix-state-bench\build\prefix-state-bench.exe` |
| 性能剖析工具 | `nsys.exe` (`2026.1.3`) | `C:\Program Files\NVIDIA Corporation\Nsight Systems 2026.1.3\target-windows-x64\nsys.exe` |
| NVTX 标记库 | `profile_nvtx.dll` | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\strata-profiling-20261109\build\profile_nvtx.dll` |
| 模型 (`IQ2_XS`) | `Qwen3.8-Flash-Next` (`63.354 GiB`) | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\data\models\IQ2_XS\Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-00001-of-00002.gguf` |
| 原生 MTP 草稿 | `mtp-Qwen3.8-Flash-Next-Q4_K_M` | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\data\native-mtp\mtp-Qwen3.8-Flash-Next-Q4_K_M.gguf` |
| Strata 资产 | `IQ2` pack & `MTP rt` | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\data\packs\iq2_xs` & `...\data\mtp\rt` |
| 模型 (`Q5 OOC`) | `Qwen3.8-Flash-Next UD-Q5_K_XL` (`147.4G`) | `C:\Users\Administrator\Documents\Code\tasks\strata-lab\data\models\unsloth-UD-Q5_K_XL\Qwen3.8-Flash-Next-UD-Q5_K_XL-00001-of-00006.gguf` |
| 模型 (`35B MoE`) | `Qwen3.6-35B-A3B-UD-IQ3_S.gguf` | `E:\kvmem-lab\models\Qwen3.6-35B-A3B-UD-IQ3_S.gguf` |
| 模型 (`NInfer 27B`) | `swift15_iq2xs_mtp.ninfer` (`8.77 GiB`) | `D:\kvmem\models\Swift-1.5-Qwen3.8-27B-GSQ-RCO-NInfer\swift15_iq2xs_mtp.ninfer` |
| 模型 (`27B GGUF`) | `Qwen3.8-27B-UD-IQ3_XXS.gguf` | `G:\models\Qwen3.8-27B-UD-IQ3_XXS.gguf` |

### 0.3 运行前通用检查（PowerShell）

每次切换实验或引擎前，先确认 GPU 0 空闲且无残留进程/端口占用：

```powershell
$env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
$env:CUDA_VISIBLE_DEVICES = "0"

# 1. 检查 RTX 5080 (GPU 0) 显存占用（建议 < 750 MiB）
nvidia-smi -i 0 --query-gpu=name,memory.used,memory.free,utilization.gpu,temperature.gpu --format=csv

# 2. 检查残留推理进程
Get-Process llama-server, strata, ninfer-kvmem-server, strata-poly -ErrorAction SilentlyContinue

# 3. 检查常用端口 (18080 / 18081 / 18200) 是否被占用
Get-NetTCPConnection -LocalPort 18080,18081,18200 -State Listen -ErrorAction SilentlyContinue
```

---

## 1. 模块一：原版 `llama.cpp` vs `Strata`（`IQ2_XS` 63.4G 全驻 RAM）

### 1.1 纯手动起服 + `curl.exe` 测速命令（PowerShell）

#### A. 原版 `llama.cpp`（`b12211`）三档手动启动

```powershell
$LAB = "C:\Users\Administrator\Documents\Code\tasks\strata-lab"
$LLAMA = "$LAB\llama-b12211-cuda135\llama-server.exe"
$MODEL_IQ2 = "$LAB\data\models\IQ2_XS\Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-00001-of-00002.gguf"
$DRAFT = "$LAB\data\native-mtp\mtp-Qwen3.8-Flash-Next-Q4_K_M.gguf"

# 1) 无显存缓存基线 (CPU39, 无 MTP)
& $LLAMA -m $MODEL_IQ2 --host 127.0.0.1 --port 18081 -c 32768 -np 1 -t 16 -tb 16 `
  --cpu-mask C03FFF --cpu-strict 1 --cpu-mask-batch C03FFF --cpu-strict-batch 1 `
  -ngl 999 --n-cpu-moe 39 --fit off --lazy-mode on --load-mode none `
  -fa on -ctk q8_0 -ctv q8_0 --cache-ram 0 --no-cache-prompt --reasoning off --jinja --offline --perf -lv 4 `
  --moe-cache-mib 0 --moe-cache-cpu-share 0 --spec-type none --metrics

# 2) 15G 同预算调优 (48 层在主存 + 9300 MiB GPU ClassLRU, 无 MTP)
& $LLAMA -m $MODEL_IQ2 --host 127.0.0.1 --port 18081 -c 32768 -np 1 -t 16 -tb 16 `
  --cpu-mask C03FFF --cpu-strict 1 --cpu-mask-batch C03FFF --cpu-strict-batch 1 `
  -ngl 999 --n-cpu-moe 48 --fit off --lazy-mode on --load-mode none `
  -fa on -ctk q8_0 -ctv q8_0 --cache-ram 0 --no-cache-prompt --reasoning off --jinja --offline --perf -lv 4 `
  --moe-cache-mib 9300 --moe-cache-cpu-share 0 --spec-type none --metrics

# 3) 15G 同预算调优 (6700 MiB GPU 缓存 + 原生 draft-mtp)
& $LLAMA -m $MODEL_IQ2 --host 127.0.0.1 --port 18081 -c 32768 -np 1 -t 16 -tb 16 `
  --cpu-mask C03FFF --cpu-strict 1 --cpu-mask-batch C03FFF --cpu-strict-batch 1 `
  -ngl 999 --n-cpu-moe 48 --fit off --lazy-mode on --load-mode none `
  -fa on -ctk q8_0 -ctv q8_0 --cache-ram 0 --no-cache-prompt --reasoning off --jinja --offline --perf -lv 4 `
  --moe-cache-mib 6700 --moe-cache-cpu-share 0 --metrics `
  --spec-type draft-mtp --spec-draft-model $DRAFT --spec-draft-ngl 999 `
  --spec-draft-n-max 3 --spec-draft-n-min 0 --spec-draft-p-min 0.5 `
  --spec-draft-type-k q8_0 --spec-draft-type-v q8_0 --spec-draft-n-cpu-moe 0 `
  --spec-draft-threads 16 --spec-draft-threads-batch 16 `
  --spec-draft-cpu-mask C03FFF --spec-draft-cpu-mask-batch C03FFF `
  --spec-draft-cpu-strict 1 --spec-draft-cpu-strict-batch 1
```

#### B. `Strata 0.1.58` 手动启动（无 MTP 与开 MTP）

```powershell
$LAB = "C:\Users\Administrator\Documents\Code\tasks\strata-lab"
$PY = "$LAB\Strata\.venv\Scripts\python.exe"
$env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
$env:CUDA_VISIBLE_DEVICES = "0"
$env:STRATA_ROUTE_TAIL_SKIP = "0"
$env:STRATA_DECODE_TIMING = "1"
$env:STRATA_PREFILL_CPU_SHARE = "0"

# 1) Strata 无 MTP (6,744 专家槽)
Push-Location "$LAB\Strata"
& $PY -u "$LAB\Strata\serve\server.py" --engine strata --config "$LAB\configs\fair-strata-nomtp.json" `
  --host 127.0.0.1 --port 18080 --gpu 0 --offline
Pop-Location

# 2) Strata 开 MTP (6,044 专家槽 + --spec 4)
Push-Location "$LAB\Strata"
& $PY -u "$LAB\Strata\serve\server.py" --engine strata --config "$LAB\configs\fair-strata-mtp.json" `
  --host 127.0.0.1 --port 18080 --gpu 0 --offline
Pop-Location
```

#### C. 通用 HTTP 测速请求（另开终端）

```powershell
# 查看 /health 就绪状态
curl.exe -s http://127.0.0.1:18081/health

# 发送标准流式请求（端口按需改为 18080 或 18081）
$body = @{
  model = "local"
  messages = @(@{ role = "user"; content = "Write a detailed practical explanation of sparse mixture-of-experts inference on a desktop computer." })
  max_tokens = 256
  temperature = 0
  stream = $true
  stream_options = @{ include_usage = $true }
} | ConvertTo-Json -Depth 4

curl.exe -N -s -X POST "http://127.0.0.1:18081/v1/chat/completions" `
  -H "Content-Type: application/json" -d $body
```

### 1.2 脚本化复现命令（使用全新 `--output` 目录，不覆写旧数据）

在 `C:\Users\Administrator\Documents\Code\tasks\strata-lab` 下执行：

```powershell
Set-Location "C:\Users\Administrator\Documents\Code\tasks\strata-lab"
$PY = ".\Strata\.venv\Scripts\python.exe"
$DRAFT = ".\data\native-mtp\mtp-Qwen3.8-Flash-Next-Q4_K_M.gguf"

# 1) 2G/3G/5G --moe-cache-mib 阶梯消融（含无缓存基线，注意原 run_fair_batch.ps1 会跳过已存在目录，这里用新目录名）
& $PY .\scripts\llama_experiment.py --output .\runs\repro-iq2-base --requests .\configs\llama-iq2-fair-requests.json --cpu-moe-layers 39 --moe-cache-mib 0 --port 18081
& $PY .\scripts\llama_experiment.py --output .\runs\repro-iq2-2g   --requests .\configs\llama-iq2-fair-requests.json --cpu-moe-layers 48 --moe-cache-mib 2000 --port 18081
& $PY .\scripts\llama_experiment.py --output .\runs\repro-iq2-3g   --requests .\configs\llama-iq2-fair-requests.json --cpu-moe-layers 48 --moe-cache-mib 3000 --port 18081
& $PY .\scripts\llama_experiment.py --output .\runs\repro-iq2-5g   --requests .\configs\llama-iq2-fair-requests.json --cpu-moe-layers 48 --moe-cache-mib 5000 --port 18081

# 2) 三项负优化开关证伪对照
& $PY .\scripts\llama_experiment.py --output .\runs\repro-iq2-offbatch1 --requests .\configs\llama-iq2-fair-requests.json --cpu-moe-layers 39 --env GGML_OP_OFFLOAD_MIN_BATCH=1 --port 18081
& $PY .\scripts\llama_experiment.py --output .\runs\repro-iq2-tiled     --requests .\configs\llama-iq2-fair-requests.json --cpu-moe-layers 39 --env GGML_CPU_TILED_MM_FORCE=1 --port 18081
& $PY .\scripts\llama_experiment.py --output .\runs\repro-iq2-3g-s05    --requests .\configs\llama-iq2-fair-requests.json --cpu-moe-layers 48 --moe-cache-mib 3000 --moe-cache-cpu-share 0.5 --port 18081

# 3) 15G 同预算对照（无 MTP / 开 MTP）
& $PY .\scripts\llama_experiment.py --output .\runs\repro-fair-llama-nomtp  --requests .\configs\fair-requests-r1.json --cpu-moe-layers 48 --moe-cache-mib 9300 --moe-cache-cpu-share 0 --port 18081
& $PY .\scripts\experiment.py       --output .\runs\repro-fair-strata-nomtp --requests .\configs\fair-requests-r1.json --config .\configs\fair-strata-nomtp.json --ram-experts --port 18080
& $PY .\scripts\llama_experiment.py --output .\runs\repro-fair-llama-mtp    --requests .\configs\fair-requests-r1.json --cpu-moe-layers 48 --moe-cache-mib 6700 --moe-cache-cpu-share 0 --draft $DRAFT --port 18081
& $PY .\scripts\experiment.py       --output .\runs\repro-fair-strata-mtp   --requests .\configs\fair-requests-r1.json --config .\configs\fair-strata-mtp.json --ram-experts --port 18080

# 4) long-28k 超长提示对照 (9,801 输入 -> 128 输出)
& $PY .\scripts\llama_experiment.py --output .\runs\repro-long28k-llama  --requests .\configs\iq2-long-requests.json --load-mode mmap --cpu-moe-layers 48 --moe-cache-mib 6700 --moe-cache-cpu-share 0 --draft $DRAFT --port 18081
& $PY .\scripts\experiment.py       --output .\runs\repro-long28k-strata --requests .\configs\iq2-long-requests.json --config .\configs\fair-strata-mtp.json --ram-experts --port 18080
```

### 1.3 预期验收指标
| 对照组 | `llama.cpp` 参考值 | `Strata 0.1.58` 参考值 | 核心观察点 |
|---|---|---|---|
| `CPU39` 开箱配对 (含 MTP) | `28.32 / 29.78 tok/s` | `119.2 / 122.6 tok/s` | `4.1–4.2×` 初始差距 |
| 256 输出无 MTP 阶梯 | `27.03 → 44.6 → 48.0 → 52.4` | — | 命中 `62.4% → 70.3% → 80.2%` |
| 负优化开关证伪 | `offbatch1=27.05`, `tiled=10.8`, `s0.5=31.7` | — | 证实均无效或负收益 |
| 15G 同预算 (无 MTP / 开 MTP) | `60.89 / 62.21 tok/s` | `94.70 / 119.25 tok/s` | `1.56×` / `1.92×` |
| `long-28k` (9,801 in → 128 out) | E2E `1.20 tok/s` (TTFT `100.74s`) | E2E `6.34 tok/s` (TTFT `17.10s`) | E2E `5.28×`，Prefill `97.3 vs 577.6` |

---

## 2. 模块二：Nsight Systems 硬件显微剖析（`llama.cpp` vs `Strata`）

### 2.1 脚本与手动命令

> [!IMPORTANT]
> 本机 Nsight GPU 指标编号与 `nvidia-smi` 不同：**`--gpu-metrics-devices=1`** 对应 RTX 5080（`GB203, PCI 02:00.0`）。同时，由于 `strata-profiling-20261109/traces/<tag>` 已存在历史归档，直接跑 `profile_inference.py --collect` 会触发防覆写报错；下面提供新建输出目录的手动 `nsys.exe` 命令。

#### Step 1：确认已生成 `profile_nvtx.dll` 与 `workloads.json`（仅缺失时运行）
```powershell
Set-Location "C:\Users\Administrator\Documents\Code\tasks\strata-lab"
# 若 build\profile_nvtx.dll 不存在时运行：
.\Strata\.venv\Scripts\python.exe .\scripts\profile_inference.py --build
```

#### Step 2：直接调用 `nsys.exe` 手动采集（输出到全新目录 `D:\repro-nsys-20261130`）
```powershell
$NSYS = "C:\Program Files\NVIDIA Corporation\Nsight Systems 2026.1.3\target-windows-x64\nsys.exe"
$PY   = "C:\Users\Administrator\Documents\Code\tasks\strata-lab\Strata\.venv\Scripts\python.exe"
$SCRIPT = "C:\Users\Administrator\Documents\Code\tasks\strata-lab\scripts\profile_inference.py"
$OUT = "D:\repro-nsys-20261130"
New-Item -ItemType Directory -Force -Path "$OUT\llama-nomtp", "$OUT\strata-nomtp", "$OUT\llama-mtp-graph", "$OUT\llama-gpusample" | Out-Null

$env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
$env:CUDA_VISIBLE_DEVICES = "0"

# 1) llama-nomtp (节点级 CUDA Graph 跟踪，先确保 runs\profile-llama-nomtp-01 未占用或修改脚本内输出路径)
& $NSYS profile `
  --trace=cuda,nvtx --cuda-trace-scope=process-tree `
  --cuda-graph-trace=node:host-only --sample=none --cpuctxsw=process-tree `
  --capture-range=nvtx --nvtx-capture=capture@StrataLab --capture-range-end=stop `
  --gpu-metrics-devices=1 --gpu-metrics-set=gb20x --gpu-metrics-frequency=1000 `
  --cuda-flush-interval=500 --kill=false --export=sqlite `
  --output="$OUT\llama-nomtp\capture" `
  $PY -u $SCRIPT --target llama-nomtp

# 2) strata-nomtp (节点级跟踪)
& $NSYS profile `
  --trace=cuda,nvtx --cuda-trace-scope=process-tree `
  --cuda-graph-trace=node:host-only --sample=none --cpuctxsw=process-tree `
  --capture-range=nvtx --nvtx-capture=capture@StrataLab --capture-range-end=stop `
  --gpu-metrics-devices=1 --gpu-metrics-set=gb20x --gpu-metrics-frequency=1000 `
  --cuda-flush-interval=500 --kill=false --export=sqlite `
  --output="$OUT\strata-nomtp\capture" `
  $PY -u $SCRIPT --target strata-nomtp

# 3) --backend-sampling 消融（证伪全词表回传为主因）
& $NSYS profile `
  --trace=cuda,nvtx --cuda-trace-scope=process-tree `
  --cuda-graph-trace=node:host-only --sample=none --cpuctxsw=process-tree `
  --gpu-metrics-devices=1 --gpu-metrics-set=gb20x --gpu-metrics-frequency=1000 `
  --capture-range=nvtx --nvtx-capture=capture@StrataLab --capture-range-end=stop `
  --kill=false --export=sqlite `
  --output="$OUT\llama-gpusample\capture" `
  $PY -u $SCRIPT --target llama-nomtp-gpusample

# 4) 开启 MTP 时须改用整图级跟踪 (--cuda-graph-trace=graph:host-only) 避免节点插桩扰动
& $NSYS profile `
  --trace=cuda,nvtx --cuda-trace-scope=process-tree `
  --cuda-graph-trace=graph:host-only --sample=none --cpuctxsw=process-tree `
  --capture-range=nvtx --nvtx-capture=capture@StrataLab --capture-range-end=stop `
  --gpu-metrics-devices=1 --gpu-metrics-set=gb20x --gpu-metrics-frequency=1000 `
  --kill=false --export=sqlite `
  --output="$OUT\llama-mtp-graph\capture" `
  $PY -u $SCRIPT --target llama-mtp-graph
```
> *提示*：`profile_inference.py --target <mode>` 内部固定写入 `runs/profile-<tag>-01`。若需重复运行同一 tag，请先重命名旧 `runs/profile-<tag>-01` 目录，或复制 `profile_inference.py` 到临时文件后修改 `profile-` 输出前缀。

### 2.2 预期验收指标（`256-tok` 无 MTP 解码）
* **NVTX Decode 墙钟**：`llama.cpp 4,955 ms` vs `Strata 2,961 ms` (`1.674×`)
* **CUDA Graph Launch / Stream 数**：`llama 12,351 次 / 63 流` vs `Strata 250 次 / 4 流`
* **Sync API 调用与并集**：`llama 36,377 次 / 2,745.35 ms`（纯未重叠 `311.61 ms`）vs `Strata 688 次 / 141.50 ms`（纯未重叠 `28 ms`）
* **GPU 空洞 (`>=50us`)**：`llama 2,047 ms` (`7,878` 个) vs `Strata 363 ms`（另含 `382.7 ms` 门铃轮询）
* **`--backend-sampling` 消融**：解码速率仅 `51.45 → 50.84 tok/s`，`40 B` 路由 D2H 仍为 `12,214 → 12,203` 次。

---

## 3. 模块三：147.4G 超内存 Out-of-Core（`UD-Q5_K_XL` 三方同约束 + I/O 深度筛选）

### 3.1 三方同约束一键复现（需管理员权限以采集 ETW）

使用全新运行名（如 `repro-native-1:native_np`、`repro-p6-1:p6`、`repro-strata-1:strata`），避免与 `D:\q5-strata-compare-20261111\runs` 已有记录冲突：

```powershell
# 请在“以管理员身份运行”的 PowerShell 中执行
Set-Location "C:\Users\Administrator\Documents\Code\my-code\lm-llama"
$env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
$env:CUDA_VISIBLE_DEVICES = "0"

python .\research\q5-strata-compare-20261111\run_compare.py `
  repro-native-1:native_np `
  repro-p6-1:p6 `
  repro-strata-1:strata
```

### 3.2 纯手动单跑命令（独立探针与 `strata.exe`）

#### A. 手动运行 `llama.cpp P6` 与 `native_np` 探针
```powershell
$MODEL_Q5 = "C:\Users\Administrator\Documents\Code\tasks\strata-lab\data\models\unsloth-UD-Q5_K_XL\Qwen3.8-Flash-Next-UD-Q5_K_XL-00001-of-00006.gguf"

# 1) P6 文件模式（24G 工作集边界 / 16G RAM 池 / 4G GPU 缓存 / IO Depth=2）
Push-Location "D:\q5-strata-compare-20261111\p6"
$env:CUDA_VISIBLE_DEVICES = "0"
$env:LLAMA_EXPERT_STORE = "file"
$env:LLAMA_EXPERT_RAM_MIB = "16384"
$env:LLAMA_EXPERT_STAGING_MIB = "32"
$env:LLAMA_EXPERT_IO_DEPTH = "2"
$env:LLAMA_PLE_RAM_MIB = "64"
$env:LLAMA_EXPERT_GRAPH_MIB = "4096"
$env:GGML_OP_OFFLOAD_MIN_BATCH = "1"
$env:LLAMA_MMAP_PREFETCH = "on"
.\q5_probe.exe $MODEL_Q5
Pop-Location

# 2) 原生 llama.cpp mmap (关闭预取对照)
Push-Location "D:\q5-strata-compare-20261111\native_np"
$env:LLAMA_EXPERT_STORE = "off"
$env:LLAMA_MMAP_PREFETCH = "off"
.\q5_probe.exe $MODEL_Q5
Pop-Location
```

#### B. 手动运行 `Strata 0.1.58`（同约束 `tail_skip=0` + 963 GPU 槽 + 16 GiB RAM）
```powershell
$LAB = "C:\Users\Administrator\Documents\Code\tasks\strata-lab"
$MODEL_Q5 = "$LAB\data\models\unsloth-UD-Q5_K_XL\Qwen3.8-Flash-Next-UD-Q5_K_XL-00001-of-00006.gguf"

Push-Location "$LAB\Strata"
$env:CUDA_VISIBLE_DEVICES = "0"
$env:STRATA_ROUTE_TAIL_SKIP = "0"
$env:STRATA_MMQ_KQ = "1"
$env:STRATA_HC_Q8 = "1"
$env:PATH = "$LAB\Strata\engine;$LAB\Strata\.venv\Lib\site-packages\nvidia\cu13\bin\x86_64;$env:PATH"

& "$LAB\Strata\engine\strata.exe" --serve `
  --pack "$LAB\data\packs\unsloth-ud-q5_k_xl" `
  --native $MODEL_Q5 `
  --expert-profile "$LAB\Strata\data\expert-profile.bin" `
  --expert-cache 963 --resident-budget-gib 16 --pool-workers 15 `
  --prefill 512 --spec 2 --suffix-draft 0 --lookup-max-t 0 --lookup-chain 0 `
  --eos-ids 0 --max-context 32768 --kv int8 --conversation-cache-mib 0 --prompt-cache 0
Pop-Location
```

### 3.3 I/O 深度筛选（`depth = 1 / 2 / 4 / 8`）与被动映射探针

```powershell
Set-Location "C:\Users\Administrator\Documents\Code\my-code\lm-llama"

# P6 I/O 深度消融（管理员 PowerShell）
python .\research\q5-io-depth-20261111\run_depth.py repro-d1:1 repro-d2:2 repro-d4:4 repro-d8:8

# 保留 vs 释放被动只读 mmap 对直读影响探针
python .\research\q5-io-depth-20261111\run_map_probe.py
```

### 3.4 预期验收指标
* **3 轮 Decode 中位数**：`llama.cpp P6 2.359 tok/s` (`+35.1%`) > `Strata 2.207 tok/s` > `原生 1.747 tok/s`
* **READY 后 TTFT**：`Strata 11.28 s` < `P6 28.97 s` < `原生 76.96 s`
* **ETW Q5 分片物理读**：`P6 461.2 MiB/tok` (`QD/I 0/0`) vs `Strata 574.4 MiB/tok` (`QD/I 5/18`)
* **I/O 深度 (`depth 1 → 2 → 4 → 8`)**：`1.34 → 2.29 → 2.48 → 2.60 tok/s` (`+13.5%` 对默认 2)

---

## 4. 模块四：`PolyStrata 0.1.45 + KVMem v0.19.1`（35B-A3B MoE 220K 反转与 59K 三针）

> [!WARNING]
> **模型兼容硬边界**：`PolyStrata 0.1.45` 拒载 `qwen4exp`（即 `IQ2_XS` / `UD-Q5_K_XL`），必须使用 `E:\kvmem-lab\models\Qwen3.6-35B-A3B-UD-IQ3_S.gguf`。

### 4.1 脚本化复现命令（`poly_experiment.py`）

```powershell
Set-Location "C:\Users\Administrator\Documents\Code\tasks\strata-lab"
$PY = "E:\kvmem-lab\kvmem-v0.19.1-windows-x64-nvidia-50-unified\runtime\python\python.exe"
$MODEL_35B = "E:\kvmem-lab\models\Qwen3.6-35B-A3B-UD-IQ3_S.gguf"

# 1) 220K 长上下文反转对比 (原生 plain vs KVMem B=8192)
& $PY .\scripts\poly_experiment.py --mode plain --model $MODEL_35B --context 262144 --kv-type q8_0 `
  --requests .\configs\kvmem-35b-long200k.json --output .\runs\repro-poly35-plain-220k --port 18200

& $PY .\scripts\poly_experiment.py --mode kvmem --model $MODEL_35B --context 262144 --kv-type q8_0 `
  --budget 8192 --reserve 512 --host-mib 12288 `
  --requests .\configs\kvmem-35b-long200k.json --output .\runs\repro-poly35-kvmem-220k --port 18200

# 2) 55 tokens & 58K 对照 (负税观测)
& $PY .\scripts\poly_experiment.py --mode plain --model $MODEL_35B --context 262144 --kv-type q8_0 `
  --requests .\configs\kvmem-35b-paired-requests.json --output .\runs\repro-poly35-plain-58k --port 18200

& $PY .\scripts\poly_experiment.py --mode kvmem --model $MODEL_35B --context 262144 --kv-type q8_0 `
  --budget 8192 --reserve 512 --host-mib 12288 `
  --requests .\configs\kvmem-35b-paired-requests.json --output .\runs\repro-poly35-kvmem-58k --port 18200

# 3) 59,656 tokens 三针 Recall (RAM 组 vs SSD 溢出组)
& $PY .\scripts\poly_experiment.py --mode kvmem --model $MODEL_35B --context 262144 --kv-type q8_0 `
  --budget 8192 --reserve 512 --host-mib 12288 `
  --recall .\configs\kvmem-35b-recall.json --output .\runs\repro-poly35-recall-ram --port 18200

& $PY .\scripts\poly_experiment.py --mode kvmem --model $MODEL_35B --context 262144 --kv-type q8_0 `
  --budget 8192 --reserve 512 --host-mib 128 --disk-path "E:\kvmem-lab\repro-poly-ssd" --disk-mib 2048 `
  --recall .\configs\kvmem-35b-recall.json --output .\runs\repro-poly35-recall-ssd --port 18200
```

### 4.2 纯手动启动 `strata-poly.exe`（不经封装脚本）

若要直接手动起底层 `strata-poly.exe` 进程，使用以下环境变量与参数（示例为 `KVMem B=8192, R=512, H=12288`）：

```powershell
$PKG = "E:\kvmem-lab\kvmem-v0.19.1-windows-x64-nvidia-50-unified"
$env:CUDA_VISIBLE_DEVICES = "0"
$env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
$env:STRATA_FATTN = "1"
$env:STRATA_FDEC = "1"
$env:KVMEM_POLY_STORAGE_METRICS = "1"
$env:KVMEM_POLY_SESSION_METRICS = "1"
$env:PATH = "$PKG\runtime\cuda;$env:PATH"

Push-Location "$PKG\backends\polystrata"
& "$PKG\runtime\python\python.exe" -u "$PKG\backends\polystrata\serve\server.py" `
  --engine strata --config "C:\Users\Administrator\Documents\Code\tasks\strata-lab\runs\poly35-kvmem-long200k-01\config.json" `
  --host 127.0.0.1 --port 18200 --gpu 0
Pop-Location
```

### 4.3 预期验收指标
* `55 tok`：`191.1 → 173.4 tok/s` (`-9%`)；`58,011 tok`：`173.6 → 161.2 tok/s` (`-7%`)，TTFT `13.924s → 16.329s`
* `220,529 tok`：原生 `58.7 tok/s` (专家命中 `89.8%`，TTFT `94.935s`) → KVMem **`165.9 tok/s` (`2.83×`)** (专家命中 **`100%`**，TTFT `61.740s`，E2E `4.94 → 7.90 tok/s`)
* `59,656 tok` 三针：RAM 与 SSD 均 `3/3` 全对，Q2/Q3 有界重放仅 `0.347–0.378 s`（对比原生 `2.077–2.084 s`）。

---

## 5. 模块五：`NInfer + KVMem v0.19.1`（Swift-1.5-27B Exp 1–7、Nsight 8K/22K 与 PI Agent）

> **通用环境准备**：执行所有 `ninfer-kvmem-server.exe` 命令前，先在当前 PowerShell 会话加载 CUDA 运行库目录与设备变量：
> ```powershell
> $KVMEM_ROOT = "D:\kvmem\runtime\kvmem-v0.19.1-windows-x64-nvidia-50-unified"
> $NINFER = "$KVMEM_ROOT\workers\ninfer\ninfer-kvmem-server.exe"
> $MODEL_N = "D:\kvmem\models\Swift-1.5-Qwen3.8-27B-GSQ-RCO-NInfer\swift15_iq2xs_mtp.ninfer"
> $env:PATH = "$KVMEM_ROOT\runtime\cuda;$env:PATH"
> $env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
> $env:CUDA_VISIBLE_DEVICES = "0"
> ```

### 5.1 Exp 1–6 手动起服命令矩阵

#### Exp 1：16GB 显存准入上限对照
```powershell
# 1) --no-kvmem 200K：复现启动准入失败 (FATAL: 需 ~8.70 GB > 权重后剩余 ~7.30 GB)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking --no-kvmem --max-context 204800

# 2) --no-kvmem 128K：勉强启动 (显存占用 ~14,147 MiB, free ~1.25 GiB)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking --no-kvmem --max-context 131072

# 3) --kvmem 200K：稳跑 (显存占用 ~10,745 MiB / 10.493 GiB, free ~4.57 GiB)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking `
  --kvmem --kvmem-budget 36864 --kvmem-gen-reserve 16384 --max-context 204800
```

#### Exp 2：104.5K 五针召回（32K 对照 vs KVMem 6,144 槽）
```powershell
# 对照组：32K 窗口 (--no-kvmem) -> 仅能命中近窗 2/5 (40%)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking --no-kvmem --max-context 32768

# 实验组：KVMem 6,144 物理槽 (B=4096, R=2048) + 128K 逻辑上下文 -> 5/5 (100%)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking `
  --kvmem --kvmem-budget 4096 --kvmem-gen-reserve 2048 --max-context 131072
```
> *关键提示*：多问之间若改写末问且共用单一 `prompt_cache_key`，未命中共享最长前缀的问句会退回冷重算（`62.35–62.99 s`）；实务中应固定前缀追加，或为分支赋予独立 `prompt_cache_key`。

#### Exp 3A & 3B：紧主机池 (`HostMiB=2560/1536`) + SSD 文件层溢出 (`SpillFile`)
```powershell
# Exp 3A · G1 (No SSD, HostMiB=2560) -> 3x66K 回访 TTFT ~38.71s
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking `
  --kvmem --kvmem-budget 36864 --kvmem-gen-reserve 16384 --kvmem-host-mib 2560 --kvmem-disk-mib 0 --max-context 131072

# Exp 3A · G2 (+SSD 16 GiB, HostMiB=2560) -> 3x66K 回访 TTFT ~1.90s (20.36×)
New-Item -ItemType Directory -Force -Path "D:\kvmem\repro-spill-3a" | Out-Null
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking `
  --kvmem --kvmem-budget 36864 --kvmem-gen-reserve 16384 --kvmem-host-mib 2560 `
  --kvmem-disk-path "D:\kvmem\repro-spill-3a" --kvmem-disk-mib 16384 --max-context 131072

# Exp 3A · G3 (16 GiB Ample RAM, No SSD) -> TTFT ~0.57s
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking `
  --kvmem --kvmem-budget 36864 --kvmem-gen-reserve 16384 --kvmem-host-mib 16384 --kvmem-disk-mib 0 --max-context 131072

# Exp 3B · 99K 单会话冷针回访 (HostMiB=1536 + SSD 16 GiB) -> 入库 65.13s, 回访 TTFT 1.49s
New-Item -ItemType Directory -Force -Path "D:\kvmem\repro-spill-3b" | Out-Null
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking `
  --kvmem --kvmem-budget 36864 --kvmem-gen-reserve 16384 --kvmem-host-mib 1536 `
  --kvmem-disk-path "D:\kvmem\repro-spill-3b" --kvmem-disk-mib 16384 --max-context 131072
```

#### Exp 4：`gen_reserve` 6,144 物理槽防截断
```powershell
# 对照组：6,144 物理槽上限 -> 硬截断于 6,088 输出 tokens
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking --no-kvmem --max-context 6144

# 实验组：KVMem B=4096, R=2048 -> 连续生成 8,137 tokens 自然收尾
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel `
  --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking `
  --kvmem --kvmem-budget 4096 --kvmem-gen-reserve 2048 --max-context 32768
```

#### Exp 5：Speculative Decoding 对比
```powershell
# 1) SD Off (75.75 / 75.25 tok/s)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel --spec none --no-thinking --no-kvmem --max-context 16384

# 2) MTP4 Adaptive (散文 123.65 / 代码 204.53 tok/s)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking --no-kvmem --max-context 16384

# 3) MTP4 + Ngram31 (123.19 / 198.13 tok/s)
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel --spec mtp --draft-tokens 4 --adaptive-mtp --ngram-draft-tokens 31 --no-thinking --no-kvmem --max-context 16384
```

#### Exp 6：8K 无复用固定负税验证
```powershell
# 关闭 vs 开启 KVMem（向两者分别发送一次 ~8.2K tokens、不复用 prompt_cache_key 的单轮请求）
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking --no-kvmem --max-context 16384
& $NINFER $MODEL_N --model-id swift15 --port 18200 --device 0 --kv-dtype int8 --fast-prefill-kernel --spec mtp --draft-tokens 4 --adaptive-mtp --no-thinking --kvmem --kvmem-budget 36864 --kvmem-gen-reserve 16384 --max-context 204800
```

### 5.2 Exp 7：PI Agent (`pi`) 3D Pelican 编码真实闭环

`C:\Users\Administrator\.pi\agent\models.json` 已预配置 `ninfer` provider（`http://127.0.0.1:18200/v1`，模型 ID `swift-1.5-qwen3.8-27b-gsq-rco-iq2xs`）。

```powershell
# 终端 1：启动 NInfer + KVMem 服务端（推荐叠加已验证的 --gdn-state-fp16 降 31% D2H）
$KVMEM_ROOT = "D:\kvmem\runtime\kvmem-v0.19.1-windows-x64-nvidia-50-unified"
$env:PATH = "$KVMEM_ROOT\runtime\cuda;$env:PATH"
$env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
$env:CUDA_VISIBLE_DEVICES = "0"

& "$KVMEM_ROOT\workers\ninfer\ninfer-kvmem-server.exe" `
  "D:\kvmem\models\Swift-1.5-Qwen3.8-27B-GSQ-RCO-NInfer\swift15_iq2xs_mtp.ninfer" `
  --model-id swift-1.5-qwen3.8-27b-gsq-rco-iq2xs --port 18200 --device 0 `
  --kv-dtype int8 --fast-prefill-kernel --spec mtp --draft-tokens 4 --adaptive-mtp `
  --kvmem --kvmem-budget 36864 --kvmem-gen-reserve 4096 --max-context 204800 --gdn-state-fp16
```

```powershell
# 终端 2：使用 pi 运行 3D Pelican 编码闭环
mkdir D:\kvmem\repro-pi-low -Force | Out-Null
Set-Location D:\kvmem\repro-pi-low

# 1) :low 闭环 (预期 4 请求 / 3 工具调用, 命中 0%/99.7%/57.9%/99.9%, TTFT ~203-222ms)
pi --provider ninfer --model swift-1.5-qwen3.8-27b-gsq-rco-iq2xs --thinking low `
  -p "Create a standalone single-file HTML Three.js 3D pelican riding a bicycle scene named pelican-3d.html, then inspect and verify it."

# 2) :xhigh 对照 (低比特反思易打满 32,768 tokens 上限截断；生产建议对服务端加 --default-thinking-budget 4096)
pi --provider ninfer --model swift-1.5-qwen3.8-27b-gsq-rco-iq2xs --thinking xhigh `
  -p "Create a standalone single-file HTML Three.js 3D pelican riding a bicycle scene named pelican-3d-xhigh.html."
```

### 5.3 实机 Nsight Systems 7 组显微剖面 & `--gdn-state-fp16` / `gen_reserve` 消融

```powershell
# 1) 完整复现 3 组基础剖面 (no-kvmem-8k, kvmem-8k, kvmem-24k-evict)
#    注意：运行前建议先复制脚本修改 OUT_JSON，避免覆盖原 ninfer_nsys_results.json
python "C:\Users\Administrator\.gemini\antigravity\brain\16c89a36-2c02-45d8-8680-042a5c9c4044\scratch\run_ninfer_nsys.py" --collect-all

# 2) 完整复现 4 组消融 (kvmem-8k-fp16, kvmem-24k-fp16, gen-nowrap-base, gen-wrap-kvmem)
python "C:\Users\Administrator\.gemini\antigravity\brain\16c89a36-2c02-45d8-8680-042a5c9c4044\scratch\run_ninfer_ablations.py" --collect-all

# 3) 若只需手动单抓某一种模式（例如 kvmem-24k-fp16）并保留 .nsys-rep / .sqlite：
$NSYS = "C:\Program Files\NVIDIA Corporation\Nsight Systems 2026.1.3\target-windows-x64\nsys.exe"
$env:CUDA_DEVICE_ORDER = "PCI_BUS_ID"
$env:CUDA_VISIBLE_DEVICES = "0"
New-Item -ItemType Directory -Force -Path "D:\kvmem\repro-nsys-single" | Out-Null

& $NSYS profile `
  --trace=cuda,nvtx --cuda-trace-scope=process-tree --cuda-graph-trace=node:host-only `
  --sample=none --cpuctxsw=process-tree `
  --capture-range=nvtx --nvtx-capture=capture@StrataLab --capture-range-end=stop `
  --gpu-metrics-devices=1 --gpu-metrics-set=gb20x --gpu-metrics-frequency=1000 `
  --cuda-flush-interval=500 --kill=false --export=sqlite `
  --output="D:\kvmem\repro-nsys-single\kvmem-24k-fp16" `
  python -u "C:\Users\Administrator\.gemini\antigravity\brain\16c89a36-2c02-45d8-8680-042a5c9c4044\scratch\run_ninfer_ablations.py" --target kvmem-24k-fp16 --port 18105
```

**预期验收指标**：
* **8K Prefill (`6,860 tok`)**：`no-kvmem` (`3,574.28 ms` / `10` Sync / `146.82 MiB` D2H) → `kvmem FP32` (`3,848.96 ms` / `50` Sync / `693.47 MiB` D2H) → `kvmem + --gdn-state-fp16` (`3,799.87 ms` / **`477.47 MiB` D2H, `-31.1%`**)
* **22K 召回**：T1 驱逐 `10,827.47 ms` (`mul_mat_q 7,713.50 ms`) → T2 FP32 **`369.77 ms` (`29.28×`, `mul_mat_q 55.70 ms`)** → T2 FP16 **`335.77 ms` (`-9.2%`)**，且精确答出 `ALPHA-7742-ZETA`
* **`gen_reserve` 环绕**：SSE 非空片段间隔 `max` 从 `32.25 ms` 升至 `58.01 ms`，Decode 同步从 `450` 次升至 `1,616` 次 (`3.59×`)。

---

## 6. 模块六：原生 `L0/L1/L2` 前缀缓存（`prefix-state-bench` & `pi-cache-bench`）

在工作区根目录 `C:\Users\Administrator\Documents\Code\my-code\lm-llama` 执行：

### 6.1 `prefix-state-bench`（固定边界 `4K/8K/16K` 360 次测量，Logits 零误差）

```powershell
Set-Location "C:\Users\Administrator\Documents\Code\my-code\lm-llama"

# 1) 编译二进制（build\prefix-state-bench.exe 已存在，可跳过）
# & .\research\prefix-state-bench\build.ps1

# 2) Smoke 冒烟验证
python .\research\prefix-state-bench\run.py --gpu 0 --prefixes 2048 --rounds 2 --correctness-tokens 8 --label repro-smoke

# 3) 正式 360 次测量 (4K / 8K / 16K × 30 轮 × 4 路径)
python .\research\prefix-state-bench\run.py --gpu 0 --prefixes 4096 8192 16384 --rounds 30 --correctness-tokens 128 --label repro-full

# 4) 生成统计报告（将 <RUN_DIR> 替换为实际生成目录）
python .\research\prefix-state-bench\summarize.py .\research\prefix-state-bench\runs\<RUN_DIR>
```
**预期验收**：无缓冲 SSD 恢复到首 token 中位数 `187.6 / 219.2 / 295.6 ms`（对比冷重算 `2,200.1 / 4,296.2 / 8,718.1 ms`），15 探针全词表 logits 误差 `0.0`。

### 6.2 `pi-cache-bench`（21 请求 SWE-bench 轨迹 & 双槽位校准）

```powershell
Set-Location "C:\Users\Administrator\Documents\Code\my-code\lm-llama"

# 若需全新准备 Python 3.9 环境与数据集（当前 .venv39 已存在可跳过前 4 行）：
# uv venv --python 3.9.25 research/pi-cache-bench/.venv39
# uv pip install --python research/pi-cache-bench/.venv39/Scripts/python.exe -r research/pi-cache-bench/requirements-agent.txt
# python .\research\pi-cache-bench\prepare.py
# python .\research\pi-cache-bench\evaluate.py

# 1) 真实采集一轮 Pi 任务（记下打印出的目录路径作为 $SOURCE）
python .\research\pi-cache-bench\bench.py live --variant ram --label repro-pilot

# 2) 运行 9 组固定轨迹矩阵（或单独复现双槽位校准）
$SOURCE = "<填上一步打印的 runs\... 目录>"
python .\research\pi-cache-bench\matrix.py $SOURCE
python .\research\pi-cache-bench\analyze.py $SOURCE

# 3) 单独复现“原生双槽位 (-np 2) 58.45s 反杀单槽 4G RAM (80.84s)”校准：
python .\research\pi-cache-bench\bench.py replay --source $SOURCE --variant slot --clients 2 --repeat 1 --server-slots 2
```

---

## 7. 排障与避坑速查表

| 常见问题 | 原因 | 正确处理方式 |
|---|---|---|
| `PolyStrata` / `NInfer` 加载 `IQ2_XS` 或 `Q5` 报错 | `v0.19.1` 暂不支持 `qwen4exp` 架构 | `PolyStrata` 用 `Qwen3.6-35B-A3B-UD-IQ3_S.gguf`；`NInfer` 用 `swift15_iq2xs_mtp.ninfer`；`qwen4exp` 用 `llama-server.exe` 或 `strata.exe` |
| 脚本直接退出报错 `output already exists` | 所有实验脚本均强制禁止覆盖历史结果 | 始终指定新的 `--output` 或 `repro-*` 运行 ID |
| Nsight 采集不到硬件指标或报错 GPU 不匹配 | Nsight 设备索引与 `nvidia-smi` 相反 | 保持 `CUDA_VISIBLE_DEVICES=0`，`nsys` 传 `--gpu-metrics-devices=1`（对应 PCI `02:00.0` RTX 5080） |
| `run_compare.py` / `run_depth.py` 报错 ETW 权限不足 | `wpr.exe` / ETW 内核磁盘事件需要管理员权限 | 使用“以管理员身份运行”的 PowerShell 启动 |
| 开 KVMem 后 22K/104K 突然掉回 `62s` 冷重算 | 共用单一 `prompt_cache_key` 且修改了末问文本 | 多轮分支提问使用不同 `prompt_cache_key`，或严格在原历史末尾追加 |
| PI `:xhigh` 输出半路截断 | 低比特模型长推理耗尽 `32,768` token 限额 | Agent 侧用 `--thinking low`，或在服务端加 `--default-thinking-budget 4096` |
| Exp 3A 与 `prefix-state-bench` 磁盘读速差很多 | `SpillFile` 允许 Windows 页缓存，后者用 `FILE_FLAG_NO_BUFFERING` | 严禁跨口径直比绝对盘速；两者分别验证“避重算收益”与“纯设备直读下界” |
