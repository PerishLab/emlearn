# Emlearn

遵循 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md) 和 [封域契约](https://github.com/PerishLab/.github/blob/main/governance/bailiwick.md)。

## Question

仅用 1、实变量和 E(a,b)=exp(a)−ln(b)，如何在求值前消解等价结构并保留定义条件？如何在严格正性、线性预算和纯符号零浮点约束下实现多模态训练、推理、结晶与单事实修订？

## Responsibility

Emlearn 采用三层纯 Simplex 工作区：

- 第零层（`lemmas/emlearn/`）拥有实数 EML 原式、符号消解及定义条件的零浮点表示，包含有序节点、原式根、结果根和正性要求。
- 第一层（`lemmas/kernel/`、`lemmas/evolve/`）拥有确定性线性预算（`Budget`）、有界标量与 4×4 分块 Cholesky 代数（`kernel`），以及三通道 2×2 阻尼谐振异步汇流、4×4 耦合变量投影逆伴随、双命中护盾与正锥迟滞冻结演化（`evolve`）。
- 第二层中，`tensor` 提供 Carry 软双精度、稀疏口袋、融合算子与 PTX/MSL。`stack` 提供有界磁带、残差伴随、耦合、重整化与结晶。`digest` 负责门控、胃部记忆、字节模型、反刍、MDL 审计、凋亡与文档结晶。`stream` 解码和异步对齐音频、图像与 UTF-8。`archive` 负责 EMLC v1 存盘、纯推与 X 光。`circuit` 负责保域算子、宽主干与 Fisher 筛选。384 位规范字节码无模板回读，64 位同键逐字复核，表满旁路。`device` 负责三端训练、推理、胃部核与稀疏热修补。`bench` 负责同参基线、四模型盲测、召回与问答。`scale` 负责文档切分、规模对照、乘加与冻结状态。
- `apps/emlearn/` 独占宿主 CLI 与 `fs`，驱动符号消解、训练、固化、推理、评测与修订。规模网格用 `grid`，保留多模态 `scale`。

## Invariants

- 第零层零浮点与符号隔离：`lemmas/emlearn/` 零外部依赖、零 `f32`/`f64` 记号。每个 E 的右操作数严格为正；仅已知为正的 1 或指数免记自身正性条件；内层要求不得因外层化简而删除，正性冲突显式标记空域；相同子项共享编号且条件按并集合并；解析失败返回 `Option.none`；禁用浮点采样替代等价证明。
- 依赖无环。`emlearn` 与 `kernel` 独立无依赖，`evolve` 依赖 `kernel`，`tensor` 依赖 `kernel`（零权能），`stream` 依赖 `kernel`、`tensor`（零权能），`stack` 依赖 `emlearn`、`kernel`、`tensor`（零权能），`digest` 依赖 `kernel`、`tensor`、`stack`（零权能），`archive` 依赖 `emlearn`、`kernel`、`tensor`、`stack`（零权能），`circuit` 依赖 `emlearn`、`kernel`、`tensor`、`stack`、`digest`、`archive`（零权能），`device` 依赖 `kernel`、`tensor`、`stack`、`digest`、`circuit` 并最小化声明 `gpu`、`thread`，`bench` 依赖 `kernel`、`tensor`、`stack`、`digest`、`archive`、`device`（自身零权能），`scale` 依赖 `kernel`、`tensor`、`stack`、`archive`、`circuit`（零权能）；`fs` 仅驻留于 `apps/emlearn/`；禁止反向或环状耦合。
- 数值、流式摄取、微分、固化编解码与设备调度显式扣减 `&var Budget`，预算耗尽、越界、畸形媒体/UTF-8 字节或非有限值立即闭锁拒绝（`Option.none`）；`EMLC v1` 携带 64 位校验封印，任意单比特篡改、截断或冗余尾字节立即拒绝且零部分写回。训练态磁带基于 `Pool<T>` 容量硬顶游标复用；纯推理态（`archive.infer`、`device.infer.forward`）与检视态（`archive.report`）完全剥离 `tape.Arena` 分配，毕业口袋与结晶基元（`grade` 3/4）走低精度快速旁路，固化前后同后端纯推零位漂移（`0` ULP）且跨三端 `.emlc` 档案双向直读兼容。受保护 EML 基元维持 `>= tube > 0` 与光滑对数拼接；罕见极值经双命中升维、第零层符号消解重整化放缩与单调迟滞降档毕业；2×2 阻尼谐振传输严格范数收缩。
- 工作区只使用 Simplex，`lemmas/` 下零 `Host`、零 `fs`、零 FFI、零第三方算子或媒体库且严禁二进制逆向；遵循 No Magic、原子单字命名与结构配额，禁用浮点复合赋值。

## Non-goals

第零层不做数值求值、复分支选择、定义域延拓或一般不等式定理判定。第一层与第二层不做黑盒结构搜索、无界动态图自动微分、第三方 FFI 算子/编解码库绑定、有损专利容器解码、二进制逆向兼容、依赖隐藏步号的调度、跨通道混写或旧工程复原。

## Authorities

- 第零层符号契约由 `lemmas/emlearn/form.sx` 定义，CLI 与 `fs` 由 `apps/emlearn/{main,mode,file,pure,corpus,bench,write,patch,recall,read}.sx` 消费。
- 第一层契约由 `lemmas/kernel/{budget,scalar,wave,tile}.sx` 与 `lemmas/evolve/{flow,frame,pool,evolve}.sx` 定义。
- 第二层契约由 `lemmas/tensor/{pair,pocket,matrix,driver,back,metal,mirror,latch}.sx`、`lemmas/stack/{tape,layer,hammer,grade,train}.sx`、`lemmas/digest/{gate,model,train,history,echo,score,cycle,audit,latch}.sx`、`lemmas/stream/{audio,image,symbol,batch,prose}.sx`、`lemmas/archive/{format,infer,report,map}.sx`、`lemmas/circuit/{code,tape,unit,wide,screen,hop,duel,logic,revise,spec}.sx`、`lemmas/device/{wide,worker,engine,runner,infer,patch,digest,letter}.sx`、`lemmas/scale/{grid,meter,model,trunk,head,fit,table,state,proof,spec}.sx` 与 `lemmas/bench/{linear,gate,focus,trial,recall,cache,book,page,study}.sx` 定义。
- 工作区与最小权能由两级 `simplex.toml` 声明；布局与发布 Lemma 清单见 `plumb.toml`。
- 组织登记归 PerishLab/.github。产品决策、章程演进、进度和验收归 PerishLab/emlearn 原生 Issue。

## Verification

执行 `simplex format --check`、`simplex build --verify`、`simplex specs <目录>` 和 `simplex entropy --json`。验证原式重建、受保护抵消、正性与空域、零浮点链接、预算、耦合逆伴随差分（`< 1e-8`）、谐振收缩、迟滞冻结、 `Carry` 防吞没、正锥光滑拼接、四算子对齐、多层有界磁带零泄漏、单模态极值符号重整化回落（`3->1`）与跨模态突变残留大树（`3->3`）迟滞冻结（`chat=0`）、WAV PCM / PGM·PPM / 严格 UTF-8 摄取与畸形拒绝、`EMLC v1` 百万参数往返 `0` ULP 纯推一致性与单比特篡改拒绝、X 光对齐度、同预算四模型盲测对照、基元结晶（`CRYSTAL`）与 `<=5%` 稀疏口袋零遗忘热修补（`patch`）及三端（Windows PTX、macOS Metal、Linux 多线程 SIMD）真机对齐与 `.emlc` 互读。`absorb`、`bridge`、`immune`、`revise` 固化后读盲卷、题和标签，逐题清零，无 RAG 和文档 KV，换标档案不变。`bridge` 双轮结晶与分层消融，`immune` 第三轮冲突凋亡，`revise` 从双跳档案仅用第四轮和验证集，按反事实收益和零旁损再结晶，不动主干和深层律。均支持纯回放。`revise` 双题组同评，修订 ≥85%，比原档案高 ≥60 个百分点，旁支不变且盲卷 BPB 不升。`circuit` 验证三宽 BPB 递减、梯度误差 < 1e-5、筛选加速 ≥ 5 倍和重载零漂移。`grid` 验整篇隔离、同参同步、MAC 差 ≤5%、拒选同权、档案重放和三端子表逐位一致。交付前执行 `ectropy .`、`plumb doctor --locked .` 和受管 Guard。

## Exit

- 当 `lemmas/{tensor,stack,digest,stream,archive,circuit,device,bench,scale}` 有至少两个外部封域消费者，且 `Carry`、有界磁带、胃部记忆、四算子 ABI、PTX/MSL 代码生成及通用流式/存盘/评测契约跨连续稳定版本收敛且无专属符号耦合时，拆分为独立封域并经 Wharf 依赖消费。
- 合并或退役判据：若其他封域以唯一公开接口完整承接实数 EML 符号代数与有界多模态演化契约且消费者完成回验，合并或退役；若未来需突破零宿主纯 Simplex 边界、引入第三方库或触及第零层零浮点隔离，须先单独审议章程。
