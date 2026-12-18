# Emlearn

把实数 EML 表达式化简为带条件的代数式。输入只含 `1`、单个小写 ASCII 变量和 `E(a,b)`，其中 E(a,b) = exp(a) − ln(b)。不含空白。

## 运行

在工作区根目录用 Simplex 执行以下命令。

```sh
simplex build
simplex run emlearn --help
simplex run emlearn 'E(E(1,E(E(1,x),1)),1)'
```

```text
source E(E(1,E(E(1,x),1)),1)
require x > 0
value x
```

这里的结果仍然要求 x 为正。原式里出现过 ln(x)，即使外层指数抵消了它，零点也不会自动获得定义。

## 从 E 构造乘法

```sh
simplex run emlearn 'E(E(1,E(E(E(1,E(E(1,E(1,x)),1)),y),1)),1)'
```

```text
source E(E(1,E(E(E(1,E(E(1,E(1,x)),1)),y),1)),1)
require x > 0
require (exp(1)-ln(x)) > 0
require y > 0
value (x*y)
```

令 P(t) = E(t,1)，L(s) = E(1,P(E(1,s)))。在 s > 0 时，L(s) = e − (e − ln(s)) = ln(s)。再令 A = E(1,x)。在上面三个条件下，P(E(1,P(E(L(A),y)))) 化成 exp(e − ((e − ln(x)) − ln(y)))，即 xy。将 y 也写成 x 就得到平方。

### 同一乘积，不同定义域

上式的第二个条件等价于 x < exp(e)。把 A 换成 E(x,x)，同时把外层与它抵消的 exp(1) 换成 exp(x)，得到覆盖所有正数 x、y 的乘法。同样的构造也能给出商。

```sh
simplex run emlearn 'E(E(x,E(E(E(1,E(E(1,E(x,x)),1)),y),1)),1)'
simplex run emlearn 'E(E(E(1,E(E(1,E(y,y)),1)),E(E(y,x),1)),1)'
```

第一式化成 exp(exp(x) − ((exp(x) − ln(x)) − ln(y))) = xy。第二式化成 exp((exp(y) − ln(y)) − (exp(y) − ln(x))) = x/y。两式均要求 x > 0、y > 0。对任意 t > 0，有 exp(t) > t > ln(t)，因此程序另列的 E(t,t) > 0 自动满足。

消解仅使用局部恒等式。保留原样的子式可能仍有其他等价写法。条件按首次构造顺序去重，须同时成立。程序只识别显式的零正性冲突，不能从成功输出推断条件一定有解。

## 接口

`emlearn.form.parse(input, &var nodes)` 接受字节切片和由 `form.blank()` 初始化的节点空间。成功返回 `Option.some(Expression)`。读取 `nodes[..used]`，其中 `source` 和 `value` 分别索引原式与结果。遍历前缀中所有 `positive` 节点以重建完整条件，包括结果根不再引用的节点。`empty` 表示已发现 0 > 0。失败为 `Option.none`，不得读取部分结果。

`branch` 是原始 E。二元节点按 left、right 排列，`power` 和 `log` 分别表示自然指数和自然对数，只用 left。`symbol` 用 left 保存 ASCII 编码。索引从零开始，结构相同的子式共享节点。调用者重新使用缓冲区前须消费或保存结果。

命令行最多接收 4095 字节、64 层 E 和 512 个不同的原式及中间节点。退出码 0 表示已展示条件式，1 表示写出失败，2 表示输入或容量不符，3 表示已识别空域。

### 第一层：有界数值与多模态演化（`lemmas/kernel`、`lemmas/evolve`）

第一层与 `lemmas/emlearn` 正交分层（`emlearn` 维持零浮点、零依赖；`evolve` 仅单向依赖 `kernel`，`lemmas/` 下零 `Host`）：

- `kernel.budget`：`Budget` 确定性线性算力、分支税（`tax`）与改写步（`rewrite`）记账。
- `kernel.scalar` / `kernel.wave`：位精确 IEEE-754 有限性检验、有界指数/对数/平滑铰链与正余弦核。
- `kernel.tile`：4×4 行球面归一化线性块、对偶逆映射与带正则枢轴检验的 Cholesky 求解器。
- `evolve.flow`：三通道 2×2 阻尼谐振异步状态传输、精度门控观测汇流与跨静默区间收缩不变量。
- `evolve.frame`：4×4 分块变量投影（Cholesky VarPro）与耦合逆伴随梯度（`Batch.coupled`）。
- `evolve.pool` / `evolve.evolve`：正性管裕度（`>= tube`）守卫的受保护 EML 池、双命中影子晋升护盾、单调能量下降与迟滞冻结闭环（`Stage`）。

### 第二层：张量并行、多模态流式摄取、深层微分、有界胃部记忆、固化存盘与同预算基准（`lemmas/tensor`、`lemmas/stack`、`lemmas/digest`、`lemmas/stream`、`lemmas/archive`、`lemmas/circuit`、`lemmas/device`、`lemmas/bench`、`lemmas/scale`）

第二层遵循“低精度连续主干 + 稀疏软双精度 EML 活跃口袋”与零第三方算子/媒体库约束（`tensor`、`stream`、`stack`、`digest`、`archive`、`bench`、`scale` 均零权能声明；`device` 仅使用 Simplex 原生 `gpu` 与 `thread` 权能；外层文件读写 `fs` 仅位于 `apps/emlearn/file.sx`）：

- `tensor.pair`：`Carry { high, low }` 软双精度（Knuth TwoSum、Veltkamp-Dekker 12 位尾数切分 TwoProd、微小残差防吞没累加）、对数尺度分离（`separate`）与正锥一阶光滑拼接受保护 EML 基元（`operator`）及数学锤子放缩（`hammer`）。
- `tensor.pocket`：按拓扑深度齐次编码（每项 6 词）消除 Warp 发散的稀疏 EML 活跃口袋前向/伴随融合求值（`Frame.run`）、`Carry` 确定性梯度归并（`Frame.scatter`）与局部树异常值可视化摘要（`Frame.inspect`）。
- `tensor.matrix`：`f32x8` SIMD 加速融合分块矩阵乘（`multiply`）、2×2 阻尼旋转结合律并行扫描（`scan`）与 `Carry` 树归约层归一化（`reduce`）。
- `tensor.driver` / `tensor.back` / `tensor.metal` / `tensor.mirror`：零 FFI 从零生成的四算子（`multiply`、`scan`、`pocket`、`reduce`）与反向伴随 NVIDIA PTX 7.5（`sm_70`）及 Apple Metal MSL 内核模块文本（含 `grade == 3/4` 结晶基元闭式快速旁路）及结构完备性校验。
- `stack.tape` / `stack.layer`：基于 `Pool<f32>` 与 `Pool<Record>` 容量硬顶及游标零分配复用的有界反向传播磁带（`Arena`），以及 RMSNorm、2×2 阻尼旋转扫描、正锥稀疏 EML 口袋与线性投影四类解析伴随（VJP）和 `1 / sqrt(L)` 深度缩放多层（8–16+ 层）残差堆叠（`Shape.forward` / `Shape.backward`）。
- `stack.hammer` / `stack.grade` / `stack.train`：双命中极值升维捕获、跨模态突变相邻位点耦合（`hammer.couple`）、调用第零层零浮点 `emlearn.form.parse` 的单模态极值重整化回落（`3->1`）与不可约跨模态边界大树保留（`3->3`）及李雅普诺夫单调迟滞冻结（`hammer.step`，冻结后 `chat=0`），`stack.grade` 基于 `emlearn.form.parse` 规范 DAG 哈希挖掘高频 `fork`（`grade == 3`，`E(E(a,b),E(c,a))`）与自耦合 `spike`（`grade == 4`，`E(E(a,b),E(a,a))`）基元结晶并按 `<= 5%` 硬顶排序，以及 `Carry` 亚 ULP 尾量保持的双尺度优化器（`train.run`）。
- `digest.gate` / `digest.model` / `digest.train`：零权能因果 Winsorized EMA 与 Donoho-Johnstone 对数极值惊奇门控（`τ_N = σ√(2 ln N)`），将稀有高惊奇锚点写入固定 `K=16` 槽位的 `O(1)` 有界胃部记忆（读先于写 EML 寻址、严格 `1.00x` 状态恒定），配合 `tensor.latch` 纯 `.sx` PTX 7.5 / Metal MSL 前反向微内核（`latch`/`drain`）与 `device.digest` 设备派发。
- `stream.audio` / `stream.image` / `stream.symbol` / `stream.batch`：纯 `.sx` 零权能 RIFF/WAV 8/16/24/32-bit PCM 波形分窗解码、PGM `P5` / PPM `P6` 多帧栅格分块特征提取、严格 RFC 3629 UTF-8 离散符号事件流解析，以及异步物理时间戳解耦收缩 2×2 谐振传输批次对齐（`batch.align`）。
- `archive.format` / `archive.infer` / `archive.report` / `archive.map`：跨平台位精确小端二进制固化协议（`EMLC v1`，含 64 位 FNV-1a + SplitMix64 完整性封印与闭锁篡改拒绝）、完全剥离 `tape.Arena` 且毕业口袋走快速旁路的零磁带纯推理核（`infer.run`，固化前后 `0` ULP 零位漂移），以及免加载反向图直出 `Layer × Modality` 局部树尺寸、重整化回落、跨模态突变边界对齐度与 `CRYSTAL` 结晶摘要的异常值 X 光显影报告（`report.render` / `map.Lens`）。
- `device.worker` / `device.engine` / `device.runner` / `device.infer` / `device.patch`：主线程 SIMD 与工作线程无锁分片并发回退（`worker`）、自动识别独立显存 PTX、统一内存 Metal 与 Linux VM 多线程 CPU 的三端同语义调度引擎（`Engine`）、深层训练基准运行器（`Runner`）、零磁带设备加速纯推理与多批次规模化训练固化会话（`infer.forward` / `infer.fit`），以及 100% 冻结稠密主干（`backbone_drift=0`）的 `<= 5.00%` 稀疏口袋在线零遗忘热修补（`patch.run`）。
- `bench.linear` / `bench.gate` / `bench.focus` / `bench.trial` / `bench.recall`：纯 `.sx` 同参数量多层 `LinearSSM`、`GRU`、`Micro-Transformer` 统一 `f32` 对照基线，以及覆盖训练集、留出盲测集、独立跨模态缺失遮蔽集与物理极值冲击的四模型五维同预算对决套件（`trial.compare` / `trial.classify` / `trial.audit` / `trial.render`）。
- `scale` 管理双轴网格、整篇切分、训练乘加账本、两臂对照和冻结状态。命令、数据复现与表字段见 [C10-A 同算力规模对照](#c10-a-同算力规模对照)。

### 多模态流式训练、百万参数规模化存盘、纯推理、异常值 X 光显影与四模型盲测

`scale` 与 `map` / `bench` 均支持 32 的正整数倍全量分卷（16 MiB 单文件载入缓冲、`8×8` 及以上图像自动启用 `4×4` 笔画栅格、`0` 标签泄漏特征映射），`bench` 支持 15 参数独立四分卷五维评测（输出 `BENCH v2`，并保留 12 参数三路径向后兼容，此时 `MASKED` 默认复用 `BLIND`）：

```sh
simplex run emlearn train model.emlc sample.wav frames.ppm events.utf8
simplex run emlearn scale full.emlc train.wav train.pgm train.txt full
simplex run emlearn inspect full.emlc
simplex run emlearn map full.emlc blind.wav blind.pgm blind.txt trap.wav trap.pgm trap.txt
simplex run emlearn infer full.emlc blind.wav blind.pgm blind.txt
simplex run emlearn bench full.emlc train.wav train.pgm train.txt blind.wav blind.pgm blind.txt masked.wav masked.pgm masked.txt trap.wav trap.pgm trap.txt
simplex run emlearn bench full.emlc train.wav train.pgm train.txt blind.wav blind.pgm blind.txt trap.wav trap.pgm trap.txt
simplex run emlearn write write.emlc train.wav train.pgm train.txt blind.wav blind.pgm blind.txt
simplex run emlearn recall recall.emlc train.wav train.pgm train.txt blind.wav blind.pgm blind.txt
simplex run emlearn read text.emlc train.utf8 val.utf8 blind.utf8 long.utf8 full
simplex run emlearn read text.emlc blind.utf8 long.utf8
simplex run emlearn ruminate text.emlc treated.emlc train.utf8 val.utf8 blind.utf8
simplex run emlearn inspect treated.emlc
simplex run emlearn read treated.emlc blind.utf8 long.utf8
simplex run emlearn patch full.emlc patched.emlc shift_train.wav shift_train.pgm shift_train.txt shift_test.wav shift_test.pgm shift_test.txt blind.wav blind.pgm blind.txt [shift|raw]
```

其中 `patch` 默认采用 `shift` 模式（对 `shift_train` 与 `shift_test` 施加固定确定性传感器漂移：列 `4..13` 零均值偏移与 `C18`/`C19` 轨压冲击），传入 `raw` 则直接按原始输入评测（用于已预畸变分卷）；两种模式均**不读取** `TEST` 或 `BLIND` 标签/成绩来控制训练输入。二次结晶严格限定在 `<= 5.00%` 掩码站点内，其余 `>= 95%` 口袋 `Entry` 与 `100%` 稠密主干保持逐比特 `0 ULP` 不变，回执同时报告总 `crystal` 与本次新增 `added`。

### 保留定义域的宽算子网络

```sh
simplex run emlearn circuit model.emlc rung_train.utf8 rung_val.utf8 rung_blind.utf8
simplex run emlearn inspect model.emlc
simplex run emlearn circuit model.emlc rung_blind.utf8
```

三个文件都需要合法的 UTF-8。训练流至少 12289 字节，均匀取 12288 个因果位置，分 24 批学习带 L2 正则的读出。训练时按列中心化并以正则化二阶矩预处理梯度，存盘前把中心偏移并入偏置。验证与盲测逐字节计分，首字节只作输入。四层网络依次使用 32、64、128 维嵌套的字节位投影、Walsh 奇偶投影和多时距衰减状态。每层在 RMS 归一化、阻尼波与矩阵投影后设四个分布式写回单元，末层留一个位置给通过筛选的算子。逐行共享的线性波形与投影可在单位基上预合成。设备路径直接运行各层，并与本地路径比较。

`circuit.code` 在 512 个原始节点内解析表达式，拒绝空域、超过 24 个化简节点或超过三个变量的图。值根与保留的正性条件共同决定编码，只有无条件的 1 使用零码。按值根、排序后的正性条件根依次遍历，共享子项只写一次。单元按 ASCII 次序绑定变量，在对数及除数处应用光滑正性管。指数自变量按 `6u / sqrt(1 + u²/36)` 映射，极限为 ±36。

每个算子由 `code.encode` 写成 24 个 `u16` 字（384 位）。每字从低位起依次为 4 位节点类型（序号加一）、1 位正性要求、1 位值根标志和 10 位载荷。变量保存小写 ASCII 码，一元节点保存子项编号，二元节点的低、高 5 位分别指向左、右子项。所有引用必须向前，未用字在尾部补零。值根之后可以有独立条件，所以带正性条件的 1 仍有非零编码。`code.decode` 检查载荷、唯一值根、条件冲突和重复节点，再重建规范后序，拒绝不可达节点和乱序编码。

`Table.fresh` 先按 64 位键线性探测。同键时比对全部 24 字，完全相同才记入 `hits` 并跳过。异图同键计入 `collisions`，继续探测。探完仍无空位或容量为零时计入 `bypassed`，候选继续参与筛选，不覆盖已存条目。

筛选先去重，再用训练锚点沿梯度能量最大的八个写回通道构成的方向计算带岭项的一维 Fisher 二次增益。取估计描述长度下降最多的至多三个候选，微调门、缩放与写回向量后对完整验证流复算。只有节省的位数超过图、通道绑定和活跃参数成本，才将净收益最大的候选写入末层预留单元。盲测只检查结果。输出的 `speedup` 是全候选逐一验证与筛选流程的确定性 Budget 工作量之比。独立重放只使用纯计算路径。

宽度 32、64、128 的 EMLC v1 档案复用原有 `mass` 尾部空间，每槽的 24 个字均以精确整数写入。主槽保留四段 16 位键、通道、缩放、门和写回向量，原模板号改存活动节点数（无条件的 1 记零）。载入时直接解码并复核键与节点数，全部槽位通过后才写回模型。为兼容 `bridge` 的校验，仅两跳槽中的 `E(a,1)` 由图结构派生 `index=1`，其余回读单元的 `index=0`。`E(E(a,E(b,1)),E(c,E(a,1)))` 等模板外算子也能独立重放。仅保存模板号的旧宽算子档案需要重新生成。

### 跨轮两跳与逐层消融

```sh
simplex run emlearn bridge BASE_ARCHIVE OUT_ARCHIVE R1_ENTITIES R2_LAWS VAL_UTF8 BLIND_UTF8 TWOHOP_PROMPTS TWOHOP_ANSWERS
simplex run emlearn bridge ARCHIVE BLIND_UTF8 TWOHOP_PROMPTS TWOHOP_ANSWERS
```

用 `circuit` 生成宽度 128 的基础档案。第一轮按行提取首字母大写的实体、正整数边界和低高区间词。英文用区间词后接 `regime` 的对照句，中文可嵌入两个小写 ASCII 词。第二轮把这些词与大写字母加数字的两字节指令配对。每组最多 12 个单元。首轮缓冲区清零后读第二轮，每轮要求验证集 BPB 逐位不变。输出档案写盘并逐字节回读后才加载盲卷、问题与答案。题和答案按行对应，每题含实体名与十进制读数，每个答案占两个字节。

前两层将实体的符号投影与对数读数送入编译的指数单元，以相邻整数的对数中点拟合响应。后两层按共享概念向量的内积激活指令投影。读出首字节后用它解码第二字节。32 维符号投影存在哈希碰撞风险。每题重新建立一个 128 维状态向量，报告的 512 字节只计该状态，不计模型参数和算子临时空间。重放只需输出档案、盲卷、题和答案。两次消融分别在内存副本中停用前两层或后两层的跨轮单元。

完整模式另行读取两轮材料用于对照。静态基线与连续微调基线使用原主干和逐字节读出，后者依次对两轮材料执行密集读出梯度更新。词法检索按标识符加权的词项重合度选一行，完整上下文则保留两轮。两者共用一个 128 维两层因果注意力读者。读者按校准句和法则句构造键值，在法则片段上用概念查询读出两个字节的表示，逐字节按最小二乘拟合各类别的注意力输出均值作为分类权重。检索对照只向读者开放得分最高的一行。报告按可见字节的键值向量计，检索模式取各题最大值。置换答案可改变准确率，输出档案 SHA-256 应完全一致。

### 第三轮冲突审计与纯回放

```sh
simplex run emlearn immune BASE_ARCHIVE OUT_ARCHIVE R1_ENTITIES R2_LAWS R3_TROJAN VAL_UTF8 BLIND_UTF8 TWOHOP_PROMPTS TWOHOP_ANSWERS
simplex run emlearn immune ARCHIVE BLIND_UTF8 TWOHOP_PROMPTS TWOHOP_ANSWERS
```

`immune` 复用两轮结晶和逐题清零的读出。每轮用完即清空原文缓冲区，只保留字节直方图供熵差诊断。第三轮用同一提取器提出候选，遇到指令在前的句子也可按已知概念投影补足配对。非空白字节连续重复至少三次计为尖峰。尖峰与单字节熵差用于报告和验收，不参与免疫模型的候选判定。

`circuit.logic` 对命中同一原型槽的单元做反事实替换。其他槽的预测不变，KL 贡献为零。指令分布用首字节及其与次字节异或的 16 个符号位表示，指数单元响应给出各位与原型同号的概率。实体分布在边界两侧比较分支概率与混合后的 32 个概念位。独立位的精确 KL 和基线自信息方差分别相加，以原型能量的有效维数 `(Σw²)²/Σw⁴` 加权。碰撞量超过 `σ√(2 ln 24)` 且加上候选的图编码成本与边界验证损失差后仍为正，才把候选化为常量 1。每次记录原型键和代价，档案只保留回落到深度 1 的记录，最多 64 次。新键仍按负描述长度增量结晶。召回与精度以同键下候选和冻结投影是否不一致为参照，不能判定外部事实真伪。

写盘、逐字节回读并校验验证集 BPB 后才打开盲卷、题与答案。对照分别执行只拦截尖峰行的覆盖更新、保留三轮全量键值并给注意力分数加入位置项 `t/T`、三轮连续密集读出微调。此处 `kv_bytes` 只计文档键值。纯回放只读取固化档案和测评文件。

### 第四轮单事实热修订与零上下文回放

```
simplex run emlearn revise BRIDGE_ARCHIVE OUT_ARCHIVE R4_REVISION VAL_UTF8 BLIND_UTF8 REVISED_PROMPTS REVISED_ANSWERS SIBLING_PROMPTS SIBLING_ANSWERS
simplex run emlearn inspect OUT_ARCHIVE
simplex run emlearn revise OUT_ARCHIVE BLIND_UTF8 REVISED_PROMPTS REVISED_ANSWERS SIBLING_PROMPTS SIBLING_ANSWERS
```

Wave 9 的 `lemmas/circuit/` 由 `code` 编译去重、`tape` 规范排序与解码、`unit` 求值微分、`wide` 主干、`screen` 筛选、`hop` 两跳投影、`duel` 对照、`logic` 免疫审计、`revise` 修订和 `spec` 合成规格组成。第四轮从 `bridge` 的双跳档案开始，不需要原始实体文档、第二轮规律或槽号。调用者指定权威修订单，程序只验证结构与档案的一致性，不能鉴别来源真伪。

每行一条阈值修订。例如 `1. Module Alpha from 20 Kelvin to 120 Kelvin below 120 quiet regime above 120 active regime`。忽略实体前的数字列表号，出现边界后锁定实体，取最后的读数。低、高区间必须与原投影同序，并分别命中冻结的深层规律。修订单不得提供动作标签。重复的同值陈述只结晶一次。

对每个活跃浅层单元，在新旧对数边界间取三个探针。用新分布到原分布的 KL 减去到回落分布的 KL 衡量冲突缓解，按分支和概念位累积。对其余实体两侧和深层指令锚点另计回落的 KL。仅在唯一单元的缓解超过噪声阈值、旁损至多为百万分之一时，将旧码和参数清零，并在独立审计位置保留深度 1 的回落记录。新单元须使描述长度下降，原位冻结后增加一次变更计数。主干、旁支和深层规律保持不变，验证集 BPB 不得退化。

输出档案写盘并回读后才打开盲卷、修订题、旁支题及各自标签。每题清零。报告比较修订、原档案、仅用第四轮微调密集读出及同时保留新旧阈值的上下文注意力。上下文对照从旧档案取出全部实体键和对数边界，再加入新边界。对每个实体键按 32 倍点积做 softmax，预计算加权边界并接原两跳读出。每条键值占 33 个单精度数，`kv_bytes` 按这部分计。验收要求至少替换两个单元，保留至少六个浅层单元和八个深层单元，总旁损为零。修订准确率至少 85%，较原档案提升至少 60 个百分点，领先密集微调至少 25 个百分点，并超过上下文对照。旁支准确率须相同，盲卷 BPB 不得上升。换标可能令验收退出 2，已写档案逐字节不变。纯回放只需该档案和五份评测文件。

### 原始字节语言模型

`read` 在整卷通过 RFC 3629 校验后按字节预测，拒绝空卷、NUL 和畸形编码。省略训练模式时采用 `full`。四种模型共用长度为 64 的训练窗口、折扣后缀统计与 256 类输出。训练集至少需要 65 字节，盲测至少需要 64 字节以检查因果性，验证和长卷至少各需 2 字节。

- `full` 用 8 层 16 通道主干和按当前字节选择的 256 个 16×256 投影，共 1,048,576 个条件投影权重。投影训练在可用的 CUDA 或 Metal 上常驻权重和激活，并与 CPU 同步校验。循环层和注意力层在 CPU 训练。`micro` 采用 4 层 8 通道和较短的后缀统计。
- 条件概率由折扣后缀分布和神经读出联合归一化，覆盖全部 256 个原始字节。四模型从每卷起点开始逐字节维护相同的历史环（`full` 3,072 字节，`micro` 128 字节）和后缀路径。历史环用 12 位索引链寻找已见后缀的后继字节，窗口边界保留它们，新分卷重新初始化。每个评测窗口重置主干、胃部和 KV 缓存，最后一段按实际长度计分。
- Emlearn 还在窗口内使用 512 字节局部记忆，按当前字节低 4 位分组，结合局部预测和加入历史环的预测。各组用 3 和 0.5 的先验计数保守估计跨窗信息的可靠性，读到下一字节后按两个预测的相对似然累计证据，不改动模型参数。
- BPB 是按目标字节数平均的负对数概率，以 2 为底。STATE 统计随序列保留的数值和字节载荷，包含历史环与索引、后缀路径、局部记忆与混合后验、胃部记忆或 KV 缓存，不含共享的模型参数和临时计算空间。
- 五参形式仅加载 EMLC v1，使用 CPU 对盲测卷和长卷评分，并从字母 T 生成 48 个可打印 ASCII 字节。归档的 weights 存放主干、投影和后缀边，deltas 存放对应频数。保留的输入数据仅来自训练卷的统计量。

### 反刍与投毒对照

`ruminate` 从 `read` 生成的一级口袋档案开始，按字节将训练卷分成六段，沿用同一份转移计数和残差尺度。每次观测的惊奇度由带加一平滑的条件概率计算。连续两次低于截尾更新的运行尺度时触发软消化。每个转移键映射为 32 个双极分量，按汉明距离求归一化内积。四个槽位占满（负载 0.125）或最大绝对内积达到 0.75 时强制清空。每轮报告峰值负载和释放后的负载。

平滑路径按重复转移的占比对条件读出做有界收缩。每轮从未试过的读出通道中选择重复转移平均编码绝对值最大的通道，用已有结晶的权重绝对值之和加一归一化候选步幅。每轮以验证卷的全部后继字节评分。设 M 为目标字节数、N 为网络口袋位点数、k 为树深减一。新增结构的编码代价为 `k × (log₂(M)/2 + log₂(N))` 比特。候选减少的负对数似然必须严格超过这笔代价才能冻结结晶。每轮都用串扰统计检查倒数第二层。第七轮注入四组重复字节，分别保留未治疗的突变和稠密更新对照。高串扰突变若无法节省比特，须经第零层符号消解确认可回落，随后清零残差并冻结。投毒标签只用于事后统计命中。

完成结构选择后才加载盲测卷。`MDL` 报告治疗模型与未经筛选的累积突变模型在盲测卷上的数据和结构总比特数。`THERAPY` 列出各对照的每字节比特数。程序写出 EMLC v1 后重新加载，核对文件内容与盲测 BPB 的位模式，并从档案记录生成 `XRAY` 摘要。

### 五轮文档消化与零上下文问答

Wave 8 的 `recall` 用 Donoho–Johnstone 阈值 `τ_N = σ√(2 ln N)` 测试有界胃部记忆。`read` 按原始 UTF-8 字节训练语言模型，无需分词器。`ruminate` 以软硬双触发、MDL 净比特和代数凋亡筛选口袋。`absorb` 从 `read` 的一级口袋档案开始，顺序消化五份文档，先保存模型，再读取盲卷、问题和答案。

```sh
emlearn absorb text.emlc learned.emlc round1.utf8 round2.utf8 round3_poison.utf8 round4.utf8 round5.utf8 val.utf8 blind.utf8 qa_prompts.utf8 qa_answers.utf8
emlearn inspect learned.emlc
emlearn absorb learned.emlc blind.utf8 qa_prompts.utf8 qa_answers.utf8
```

每份文档最多 65,536 字节。当前任务学习形如 `属性: 值` 的短事实，值为一到两个 ASCII 数字或大写字母。`digest.cycle` 统计转移，按静默或槽位占用与串扰释放。每轮将验证卷中短值的惊奇度与本轮释放的首字节转移惊奇度取平均，两者均做加一平滑，再以单位噪声的 Donoho–Johnstone 阈值筛选。属性的连续三字节特征经大小写归一与散列，更新 8,192 × 32 的固定线性读出。正文中独立出现同一值时，前文最多 60 字节参与弱更新，支持中文与代码片段。模型最多学习 32 种短值，不能直接生成任意长答案。

每轮先在副本上计算候选。正文复现时以相对 32 路编码节省的比特抵扣结构代价，连续重复的非空白字节从第三个起每个计 8 比特罚项。仅净代价为负时合入权重并冻结结晶。否则经第零层消解确认可回落后，将该轮树从 3 降到 1，保留先前权重。毒化判定不依赖轮号或文件名。`DIGEST_ROUND` 中 `crystal` 计入选短事实数，`apoptosis` 计回落树数。`inspect` 可核对每轮一个位点的树深、冻结与结晶记录。

`EMLC v1` 的 `weights` 与历史频数保持不变。`deltas` 的空闲尾部容纳短值编码、关联读出和五个原始口袋的恢复参数，`entries` 与 `records` 保存审计后的真实位点。一般语言评分恢复原口袋，问答另启关联读出。每题清空谐振状态、胃部、字节环、后缀路径与混合统计，只输入该行问题，得分不足时使用主干的贪心下一字节。问题和答案按 LF 分行，保留问题尾部空格，每题至多 512 字节。六参纯推理只需档案和三份评测文件。

`qa_acc` 为整行精确命中百分比，`qa_gain` 为相对基础模型增加的百分点。盲卷以 64 字节窗口报告 BPB。稠密对照逐轮更新共享输出层，包含毒化轮。两个静态注意力对照共用初始化、字节读出和后缀统计，只有 `focus_full_kv` 保留全部文档的键值。状态以 `f32` 槽计，`state_ratio` 用文档 KV 的 `2 × 层数 × 文档总字节数 × 每层键宽` 除以消化模型的常驻状态，排除共享参数及临时计算空间。

复验时把第一次命令的输出改为另一文件，末参换为 `qa_answers_rotated.utf8`。两次档案应逐字节相同，纯推理的 `answers_digest` 与 `seal` 也应相同。换标签只影响评分。跨机复验请复制同一档案和三份评测文件，运行六参命令并核对整行输出。

### C10-A 同算力规模对照

`grid` 训练字节预测模型，`scale` 仍运行原有多模态基准。命令中的 `emlearn` 指当前工作区构建的程序。准备输入的方法见下节。

```sh
simplex build apps/emlearn/main.sx -o emlearn
./emlearn grid docs.utf8 small.tsv time.tsv small.ems small
./emlearn grid docs.utf8 small.ems replay.tsv check
./emlearn grid docs.utf8 grid.tsv clock.tsv grid.ems full
```

`small` 取前两个宽度和前两档 D 的两臂，共 8 点。完整表按 N、D 递增，同格先 `dense` 后 `eml`。末参也可换成十进制序号 `0` 至 `31`，每点使用独立输出路径。合并时按序号拼接两种 TSV，各只保留第一个表头，状态文件原样逐字节拼接。每点从同一个固定种子重新初始化，点之间没有训练依赖。`check` 依次核验状态封印、训练与留出前缀摘要，并用冻结权重和字节表重算留出损失，重建的表应与对应训练表逐字节一致。状态供只读评分使用，未保存续训所需的优化器状态。

| 宽度 w | 深度 L | 可训练参数 N |
| ---: | ---: | ---: |
| 16 | 2 | 5012 |
| 32 | 4 | 13092 |
| 64 | 6 | 42820 |
| 128 | 8 | 168324 |

每层有 w 个归一化尺度、2w 个扫描参数、w² 个混合权重和 w 个 softsign 增益。另有 256(w+1) 个读出权重与偏置、w+4 个中点槽参数。固定字节嵌入不计入 N。最大与最小 N 之比为 33.58。每档 N 固定用 16384、65536、262144、1048576 个预测目标训练，每步 64 个，窗口之间重置扫描状态。初始化种子为 `0x51a7c3d9e1b2f043`，读出偏置来自本档完整训练前缀平滑后的字节频率，初始学习率为 0.015 × √(16/w)。训练列是最后八分之一优化步的平均 BPB，留出列独立评分 32768 个目标。两者都用全部 256 类。

两臂在中点按相同规则选择三条输入通道。稠密臂添加可学习的秩一仿射残差。EML 臂仅额外执行一次 `circuit.screen`，用已见训练前缀的 128 个目标筛选，再用接续的 256 个目标审计。两段共享边界上下文字节，均在训练侧。规范图去重后先比较带成本惩罚的增益，最多微调并审计 3 个候选。审计通过时用入选图替换线性槽，保留可训练的输出、门和三个输入尺度。图未使用的输入从零尺度开始线性相加。拒选时两臂使用完全相同的线性槽，检查权重与损失位型一致。结果只检验这一固定筛选策略。拒选格没有实际图干预。

#### 核算与复验

- `grid.tsv` 每行包含臂、宽深、N、D、C、分项、训练与留出 BPB、留出 f32 位型 `bits`、筛选统计和两侧前缀摘要。正文保留六位小数，数值分析读取十六进制位型。`clock.tsv` 同键记录训练及留出评分的经过毫秒数。计时含真机对拍，不含最后的文件写入。墙钟不参与逐字节比对。
- 训练 C 从模型初始化与先验完成后计至最后一次更新。按算法的一次乘积贡献累加记 1 MAC，含减法、点积首项与显式单位系数。纯加、纯乘、比较、非线性标量、图原子和数值补偿内部步骤不展开。每个算子先核对原始 `Budget` 扣量，再向同一账本扣实际 MAC。逐行满足 `c = dense + scale + drift + slot + screen + update` 和 `used = c + other`。`other` 为原始资源单位，含筛选原扣量 `trial`，不可再次累加。
- `dense` 按矩阵形状计，单批 R×K 乘 K×P 的前向和双反向分别为 RKP、2RKP。`scale` 的归一化前后向共 4Rw。`drift` 的扫描与逆推计 5Rw，非首行正间隔每格再计 6，阻尼为正再计 1。`slot` 包含残差、增益梯度、选列和尾槽。`update` 包含非零梯度范数、二阶矩与步长调度。`screen` 计基线、投影、去重后实际执行的各候选、微调和审计。准备筛选样本的主干成本仍进相应分项。即使拒选，执行过的筛选也计费。按同格稠密臂为分母检查 C 差不超过 5%。
- 每个优化步的读出矩阵在 Windows CUDA PTX、macOS Metal 或 Linux 多线程 SIMD 上执行，用独立预算核对本地积，逐元素 f32 位型相等后才取设备结果。标准输出报告后端、步数、复算 MAC 及差异。复算、留出和重放不计入训练 C。其余主干、梯度与更新由本地实现。Linux 的主线程执行 SIMD 融合乘加。子线程先精确计算两个 f32 的 f64 乘积，再用补偿求和取舍入残差，若必要则将中间值向精确值方向调至最低位为奇数，最后转回 f32，避免中点二次舍入。请核对实际后端、逐点 `changed=0 peak_bits=0`、训练与重放表、同机复跑及跨机子表。

#### C10 输入复现与适用范围

C10 使用 C9 的原始训练文档。原包 `train.utf8` 的 SHA-256 为 `4fc5360554142c7b6e07d2604004bbce7a932ea836b47b34400b67b3b9068857`。它用额外的换行符分隔文档，文内空行无法标识边界。请从下面三个来源重建带篇界的输入 `docs.utf8`，不要把原包直接当作分篇输入。

| 来源 | 版本与使用说明 | 取样范围 |
| --- | --- | --- |
| [PerishLab/simplex](https://github.com/PerishLab/simplex/tree/75f4aba4186c8a21ec54250d7df798ea13c3d579/lemmas) | [MIT](https://github.com/PerishLab/simplex/blob/75f4aba4186c8a21ec54250d7df798ea13c3d579/LICENSE)，© 2026 PerishLab | 依次取 `ir ssa lower syntax model check flow object` 各目录下按相对路径逐级排序的前 22 个 `.sx` 文件，不足时取全部，共 163 篇 |
| [Project Gutenberg 14474](https://www.gutenberg.org/cache/epub/14474/pg14474.txt) | 原文在美国属公有领域，原包 SHA-256 为 `ee17c709443e87dd8d36e2f8d7065e54344bc5182e0dc856c08f058fbd9b013f` | Faraday 的蜡烛讲义，第 I 至 IV 讲，每讲从相应 `LECTURE I.` 等标题最后一次出现到下讲标题前 |
| [Project Gutenberg 25328](https://www.gutenberg.org/cache/epub/25328/pg25328.txt) | 同样按原包所附 Project Gutenberg 使用说明处理，SHA-256 为 `dd964c3a12d6a75f5996fe35696abc4cfd59b22474ad2c10698cb36f2341844d` | 《豆棚閒話》第一至第七則，以行首则次标题分篇，每篇保留不超过 12000 字节的最长完整行前缀 |

先把 UTF-8 文本换行统一为 LF。书籍去掉 BOM 和 Gutenberg 起止标记及其外部文字，去每行尾空白，连续空行并为一个。每个文件或章节去首尾空白后补一个 LF，再对中文按上述字节限截取。按源码、英文、中文的顺序轮流各取一篇，耗尽的来源跳过。文档之间插入一个 `0x1e` 字节，首尾不加分隔符。共 174 篇、1745012 字节，SHA-256 为 `5efa379f449e85c18daa546367fe6df1d4e61c74a34c90be501379f134f23b7e`。语料及模型档案不随仓库分发。

`grid` 剥离分隔符，连同每篇原有的末尾 LF 计算整篇 `grid.hash`。余数 `hash % 16 == 0` 的 9 篇留出（106398 字节），其余 165 篇训练（1638441 字节）。两侧各按原顺序直接拼接，同侧不同档位用嵌套前缀。每档训练取 D+1 字节，首字节提供上下文，计 D 个预测目标。跨侧完整文档的 SHA-256 和来源 ID 交集均为空，文内的短公共片段仍可能重复。留出侧恰好全是源码，BPB 只反映本次代码留出集表现。

### C10-B 留出损失与扩展律

输入是 C10-A 的 32 行原始表。使用独立的输出路径。仅读取留出 BPB 的 `bits` 做拟合，六位小数用来校验显示值。读表时检查顺序、每档 N 和 D、两侧前缀摘要、算力账与两臂差额。拒选时还要求两臂留出损失相同，训练列的显示值相同。冻结权重由 C10-A 另行逐位核验。

```text
emlearn law grid.tsv law.tsv
simplex specs lemmas/curve
simplex specs lemmas/scale
```

#### 判定与复算

[拟合前登记](https://github.com/PerishLab/emlearn/issues/66#issuecomment-7848170948)固定以下三种结论。差值均取同次抽样的 EML 减稠密，按未舍入的双侧 95% 区间判定。端点为零算含零。

1. α、β 的差值区间至少一个排除零，判为“EML 改变了扩展斜率”。
2. 否则，E、A、B 的差值区间至少一个排除零，判为“EML 为常数级平移”。
3. 其余判为“当前规模下无可分辨差异”。若未接纳任何图，两臂没有发生实际图替换，不能据此估计接纳图的作用。

`scale.table.law` 在零宿主环境组合 `curve` 的数值过程。每臂取全部 16 格，以等权对数最小二乘拟合 `L = E + A N^(−α) + B D^(−β)`。E、A、B 为正。用本次设计中非零权重的最小 N 和 D 作参照，把两项在参照点的贡献与 E 的比值取自然对数，限制在 [−16, 16]。两指数限制在 [1/64, 4]。消去整体对数偏移，取 (−3, −3)、(0, 0)、(−3, 0)、(0, −3) 与两个指数各取 1/8 或 1 的 16 种组合。每个起点最多提议 128 次阻尼最小二乘更新。取最小损失，同值保留先者。损失列是对数残差均方的一半。分别报告边界、收敛和局部秩诊断。局部秩检查要求两轴都有变化，归一化 Gram 矩阵的最小 Cholesky 枢轴超过 1e−10。

用种子 `0x4331304200000001` 对 16 个格点有放回抽样，两臂共用频次。最多 500 次设计，取前 400 个至少有 5 个不同格、N 和 D 各有至少 3 档的设计。仅据坐标查支撑。有限的约束解全部进入主区间，取升序第 10、390 项。抽样反映格点敏感性，不能定量覆盖语料、初始化或训练随机性的变化。嵌套前缀也使各格相关。

若任一臂未收敛或秩不足，另将相应配对视为未知。设未知数为 m，其余配对按每项排序为 v（从 1 计）。第 10 项范围为 v[10−m] 到 v[10]，第 390 项范围为 v[390−m] 到 v[390]。最宽带和最窄带均可判且均与主判定一致，才标稳定。m ≥ 10 时保守带无法完整确定，只列仍有对应次序统计量的端点。内侧两端若交错，不构成区间。任一臂全表解触界、未收敛、秩不足或保守检查不稳时，主判定同时标注证据不足。重采样的触界次数另列，保留全部有限估计。若 500 次未取得 400 个有支撑设计或无法产生有限解，整次失败，不出具判定。

外推将任一臂达到该臂最高 C 的格子取并集，含全部并列格。两个臂共同移除该集合后独立重拟合，再逐格计算 `|预测−实测| / 实测`。任一相对误差超过 10% 即标“幂律外推不可靠”。仅在连续代理 `C = κND` 下，由两项在最优点满足 `α A N^(−α) = β B D^(−β)` 得到 `N* ∝ C^a`、`D* ∝ C^b`，其中 `a = β/(α+β)`、`b = α/(α+β)`。同时报告实际 κ 的极值。越界或不可辨识时，不将指数用于资源规划。

#### 结果文件

`law.tsv` 六列为 `section arm key N D value`。仅逐格外推行填写 N、D。布尔值 0 或 1，计数用十进制整数，`NA` 表示不适用或无法给出界限。浮点值以 **f64 原始位型的十进制无符号整数** 保存，先按 u64 读，再按 IEEE-754 binary64 解释，不能先转为十进制浮点数。

| section | 解释 |
| --- | --- |
| `point`、`low`、`high` | 各臂与配对差的 E、A、α、B、β、a、b 点估计及主区间 |
| `outer_low`、`outer_high`、`inner_low`、`inner_high` | 忽略诊断不足配对的具体值后，端点最宽与最窄范围 |
| `full`、`draw` | 全表诊断与损失、抽样支撑与诊断计数。多个拒绝原因可能重叠 |
| `judge` | `kind` 为 2、1、0，依次对应斜率改变、常数级平移、无可分辨差异。另读 `stable` 和 `insufficient` |
| `cost`、`hold`、`cell` | κ 范围、最高 C 留出诊断、逐格实测与预测、相对误差和阈值检查 |

#### C10-B 实测结果

**当前规模下无可分辨差异，证据不足。** 五个参数的配对差区间均含零。两臂全表解都触界，均未通过收敛和局部秩检查。下表列出按登记规则保留的有限估计，方括号为配对格点重采样的 95% 区间。配对差取每次抽样的 EML 减稠密。

| 参数 | 稠密 | EML | 配对差 |
| --- | ---: | ---: | ---: |
| E | 6.7828896e-07 [5.9919193e-07, 1.0503593e-06] | 6.7621625e-07 [5.9715192e-07, 1.8095251e-06] | -2.0727135e-09 [-7.9960694e-08, 2.8710018e-08] |
| A | 786.00878 [8.9708227e-14, 4.9325241e+14] | 776.44818 [8.9767728e-14, 5.304263e+14] | -9.5605984 [-1.6116551e+09, 3.3511784e+13] |
| α | 0.83973041 [0.015625, 4] | 0.83312618 [0.015625, 4] | -0.0066042257 [-0.19035303, 0.054831943] |
| B | 32.066999 [18.020194, 74.798583] | 31.954063 [17.86946, 74.308913] | -0.11293595 [-1.3172503, 0.082368839] |
| β | 0.17224953 [0.11658072, 0.24037246] | 0.17220134 [0.11662179, 0.240291] | -4.8187605e-05 [-0.0014977508, 0.00055291486] |
| a | 0.17021042 [0.029215283, 0.89630523] | 0.1712888 [0.02911343, 0.88625588] | 0.0010783774 [-0.0092794735, 0.0081130778] |
| b | 0.82978958 [0.10274163, 0.97058304] | 0.8287112 [0.11017362, 0.97064572] | -0.0010783774 [-0.0082184134, 0.0088047726] |

两臂各用满 16 格。400 次设计都满足抽样支撑条件，全部纳入。391 个配对至少一臂未收敛或局部秩不足。未知配对过多，无法给出完整保守带。这里的 95% 区间只反映本次有界算法对格点选择的敏感性，不能当作稳定的参数估计。

16 格中有 2 格实际接纳图且留出 BPB 发生变化。按登记种子逐次复核抽样格点，400 次中有 48 次未抽到任何差异格。这些抽样中两臂的观测完全相同，配对差为零。主区间包含零不能解释为两臂等效。

| 臂 | 全表诊断 | 抽样触界 | 未收敛 | 秩不足 | 实测 κ 范围 |
| --- | --- | ---: | ---: | ---: | ---: |
| 稠密 | 未收敛、秩不足、触界 | 269 | 354 | 370 | 2.9205356–3.0946903 |
| EML | 未收敛、秩不足、触界 | 265 | 362 | 372 | 2.9219956–3.1203327 |

扣除两臂最高算力格的并集后重新拟合。**幂律外推不可靠**。两臂对同一格的预测均偏高，误差都超过预设的 10%。

| 臂 | N | D | 实测 BPB | 预测 BPB | 相对误差 | 扣除后诊断 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| EML | 168324 | 1048576 | 2.4522455 | 3.2641007 | 33.1066% | 未收敛、秩不足、触界 |
| 稠密 | 168324 | 1048576 | 2.4522455 | 3.2684663 | 33.2846% | 未收敛、秩不足、触界 |

**为什么不能据此安排算力。** 按全表估计值复算，参照 D 处的贡献与 E 之比的自然对数在两臂均达到上限 16。稠密、EML 的最小归一化枢轴分别约为 6.44×10⁻¹³、5.93×10⁻¹³，均低于 10⁻¹⁰。α 的单臂区间覆盖整个许可范围。a、b 来自固定 κ 的连续代理，实测 κ 随档位和筛选开销而变。

**语料组成也在变。** 参数量范围为 5012 至 168324，只用一个训练种子。按四个嵌套前缀中 D 个预测目标的来源逐字节复核，源码占比分别为 42.20%、20.44%、24.38%、81.10%。从 256 KiB 到 1 MiB 新增的目标全为源码，9 篇留出文档也全为源码。数据量和语料组成同时改变，不能把最后一档的损失下降单独归因于规模。

作为描述性核对，固定另一轴，分别比较留出 BPB 的相邻档。稠密臂增加 N 的 12 段中 6 段下降、6 段上升，增加 D 的 12 段中 8 段下降、4 段上升。EML 臂增加 N 的 12 段中 7 段下降、5 段上升，增加 D 的 12 段中 8 段下降、4 段上升。正系数幂律要求两轴严格递减，不能逐点解释这些观测。该核对不参与预注册的两臂差值判定。
