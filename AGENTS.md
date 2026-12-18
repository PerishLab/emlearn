# Emlearn

遵循 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md) 和 [封域契约](https://github.com/PerishLab/.github/blob/main/governance/bailiwick.md)。

## Question

只给常量 1、实变量和二元算子 E(a,b) = exp(a) − ln(b)，怎样在求值前识别等价结构，既消去中间运算，又不丢失原式的定义条件；在此严格正性与线性预算边界内，真实音频（RIFF/WAV PCM）、栅格图像序列（PGM/PPM）与离散符号（RFC 3629 UTF-8）字节流又如何零外部库摄取、跨变步长与静默区间收缩对齐，经有界耦合逆伴随投影、软双精度（`Carry`）主干加活跃 EML 口袋、有界反向磁带、第零层代数重整化锤、位兼容固化存盘（`EMLC v1`）与零磁带纯推理分离，在不逆向、零第三方算子库前提下完成跨三端同语义深层训练、并行推理加速与异常值 X 光检视，同时对纯符号核心保持零浮点污染？

## Responsibility

Emlearn 采用三层纯 Simplex 工作区：

- 第零层（`lemmas/emlearn/`）拥有实数 EML 原式、符号消解及定义条件的零浮点表示，包含有序节点、原式根、结果根和正性要求。
- 第一层（`lemmas/kernel/`、`lemmas/evolve/`）拥有确定性线性预算（`Budget`）、有界标量与 4×4 分块 Cholesky 代数（`kernel`），以及三通道 2×2 阻尼谐振异步汇流、4×4 耦合变量投影逆伴随、双命中护盾与正锥迟滞冻结演化（`evolve`）。
- 第二层在 `lemmas/` 内分工。`tensor` 提供 `Carry` 软双精度、正锥光滑稀疏口袋、融合算子与 PTX/MSL 生成。`stack` 提供 `Pool<T>` 有界磁带、残差伴随、极值耦合、重整化与结晶。`digest` 负责 Donoho-Johnstone 门控（`τ_N=σ√(2lnN)`）、有界胃部记忆、字节语言模型、双触发反刍、MDL 审计、代数凋亡与文档结晶。`stream` 解码并对齐媒体与 UTF-8。`archive` 负责 `EMLC v1` 固化、纯推理与 X 光。`circuit` 编译保留定义域的算子，负责宽主干与 Fisher 筛选。`device` 承接三端训练、加速推理、胃部核派发与稀疏热修补。`bench` 负责同参数量基线、四模型盲测、长程召回与零上下文问答。
- 边缘应用端（`apps/emlearn/`）唯一持有宿主 CLI 与 `fs`，驱动符号消解及 `train`、`scale`、`infer`、`inspect`、`map`、`bench`、`write`、`patch`、`recall`、`read`、`ruminate`、`absorb`、`circuit`、`bridge`、`immune`。

## Invariants

- 第零层零浮点与符号隔离：`lemmas/emlearn/` 零外部依赖、零 `f32`/`f64` 记号。每个 E 的右操作数严格为正；仅已知为正的 1 或指数免记自身正性条件；内层要求不得因外层化简而删除，正性冲突显式标记空域；相同子项共享编号且条件按并集合并；解析失败返回 `Option.none`；禁用浮点采样替代等价证明。
- 依赖无环。`emlearn` 与 `kernel` 独立无依赖，`evolve` 依赖 `kernel`，`tensor` 依赖 `kernel`（零权能），`stream` 依赖 `kernel`、`tensor`（零权能），`stack` 依赖 `emlearn`、`kernel`、`tensor`（零权能），`digest` 依赖 `kernel`、`tensor`、`stack`（零权能），`archive` 依赖 `emlearn`、`kernel`、`tensor`、`stack`（零权能），`circuit` 依赖 `emlearn`、`kernel`、`tensor`、`stack`、`digest`、`archive`（零权能），`device` 依赖 `kernel`、`tensor`、`stack`、`digest`、`circuit` 并最小化声明 `gpu`、`thread`，`bench` 依赖 `kernel`、`tensor`、`stack`、`digest`、`archive`、`device`（自身零权能）；`fs` 仅驻留于 `apps/emlearn/`；禁止反向或环状耦合。
- 数值、流式摄取、微分、固化编解码与设备调度显式扣减 `&var Budget`，预算耗尽、越界、畸形媒体/UTF-8 字节或非有限值立即闭锁拒绝（`Option.none`）；`EMLC v1` 携带 64 位校验封印，任意单比特篡改、截断或冗余尾字节立即拒绝且零部分写回。训练态磁带基于 `Pool<T>` 容量硬顶游标复用；纯推理态（`archive.infer`、`device.infer.forward`）与检视态（`archive.report`）完全剥离 `tape.Arena` 分配，毕业口袋与结晶基元（`grade` 3/4）走低精度快速旁路，固化前后同后端纯推零位漂移（`0` ULP）且跨三端 `.emlc` 档案双向直读兼容。受保护 EML 基元维持 `>= tube > 0` 与光滑对数拼接；罕见极值经双命中升维、第零层符号消解重整化放缩与单调迟滞降档毕业；2×2 阻尼谐振传输严格范数收缩。
- 工作区只使用 Simplex，`lemmas/` 下零 `Host`、零 `fs`、零 FFI、零第三方算子或媒体库且严禁二进制逆向；遵循 No Magic、原子单字命名与结构配额，禁用浮点复合赋值。

## Non-goals

第零层不做数值求值、复分支选择、定义域延拓或一般不等式定理判定。第一层与第二层不做黑盒结构搜索、无界动态图自动微分、第三方 FFI 算子/编解码库绑定、有损专利容器解码、二进制逆向兼容、依赖隐藏步号的调度、跨通道混写或旧工程复原。

## Authorities

- 第零层符号契约由 `lemmas/emlearn/form.sx` 定义，CLI 与 `fs` 由 `apps/emlearn/{main,mode,file,pure,corpus,bench,write,patch,recall,read}.sx` 消费。
- 第一层契约由 `lemmas/kernel/{budget,scalar,wave,tile}.sx` 与 `lemmas/evolve/{flow,frame,pool,evolve}.sx` 定义。
- 第二层契约由 `lemmas/tensor/{pair,pocket,matrix,driver,back,metal,mirror,latch}.sx`、`lemmas/stack/{tape,layer,hammer,grade,train}.sx`、`lemmas/digest/{gate,model,train,history,echo,score,cycle,audit,latch}.sx`、`lemmas/stream/{audio,image,symbol,batch,prose}.sx`、`lemmas/archive/{format,infer,report,map}.sx`、`lemmas/circuit/{code,unit,wide,screen,hop,duel,logic}.sx`、`lemmas/device/wide.sx`、`lemmas/device/{worker,engine,runner,infer,patch,digest,letter}.sx` 与 `lemmas/bench/{linear,gate,focus,trial,recall,cache,book,page,study}.sx` 定义。
- 工作区与最小权能由两级 `simplex.toml` 声明；布局与发布 Lemma 清单见 `plumb.toml`。
- 组织登记归 PerishLab/.github。产品决策、章程演进、进度和验收归 PerishLab/emlearn 原生 Issue。

## Verification

执行 `simplex format --check`、`simplex build --verify`、`simplex specs <目录>` 与 `simplex entropy --json`。规格覆盖第零层原式重建、受保护抵消、正性保留、空域冲突与零浮点链接，第一层预算记账、耦合逆伴随有限差分（`< 1e-8`）、谐振收缩与迟滞冻结，以及第二层 `Carry` 防吞没、正锥光滑拼接、四算子对齐、多层有界磁带零泄漏、单模态极值符号重整化回落（`3->1`）与跨模态突变残留大树（`3->3`）迟滞冻结（`chat=0`）、WAV PCM / PGM·PPM / 严格 UTF-8 摄取与畸形闭锁拒绝、`EMLC v1` 百万参数往返 `0` ULP 纯推一致性与单比特篡改拒绝、X 光对齐度（`archive.map`）、同预算四模型盲测对照（`bench.trial`）、基元结晶（`CRYSTAL`）与 `<=5%` 稀疏口袋零遗忘热修补（`patch`）及三端（Windows PTX、macOS Metal、Linux 多线程 SIMD）真机对齐与 `.emlc` 互读。`absorb`、`bridge` 固化后读盲卷、题和标签，逐题清零，无 RAG 和文档 KV，换标档案不变。`bridge` 双轮固化、纯回放和分层消融。`circuit` 验证三宽 BPB 递减、梯度误差 < 1e-5、筛选加速 ≥ 5 倍和重载零漂移。交付前执行 `ectropy`、`plumb doctor` 与受管 Guard。

## Exit

- 当 `lemmas/{tensor,stack,digest,stream,archive,circuit,device,bench}` 有至少两个外部封域消费者，且 `Carry`、有界磁带、胃部记忆、四算子 ABI、PTX/MSL 代码生成及通用流式/存盘/评测契约跨连续稳定版本收敛且无专属符号耦合时，拆分为独立封域并经 Wharf 依赖消费。
- 合并或退役判据：若其他封域以唯一公开接口完整承接实数 EML 符号代数与有界多模态演化契约且消费者完成回验，合并或退役；若未来需突破零宿主纯 Simplex 边界、引入第三方库或触及第零层零浮点隔离，须先单独审议章程。
