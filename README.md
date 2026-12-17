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

### 第二层：张量并行、多模态流式摄取、深层微分、有界胃部记忆、固化存盘与同预算基准（`lemmas/tensor`、`lemmas/stack`、`lemmas/digest`、`lemmas/stream`、`lemmas/archive`、`lemmas/device`、`lemmas/bench`）

第二层遵循“低精度连续主干 + 稀疏软双精度 EML 活跃口袋”与零第三方算子/媒体库约束（`tensor`、`stream`、`stack`、`digest`、`archive`、`bench` 均零权能声明；`device` 仅使用 Simplex 原生 `gpu` 与 `thread` 权能；外层文件读写 `fs` 仅位于 `apps/emlearn/file.sx`）：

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
simplex run emlearn patch full.emlc patched.emlc shift_train.wav shift_train.pgm shift_train.txt shift_test.wav shift_test.pgm shift_test.txt blind.wav blind.pgm blind.txt [shift|raw]
```

其中 `patch` 默认采用 `shift` 模式（对 `shift_train` 与 `shift_test` 施加固定确定性传感器漂移：列 `4..13` 零均值偏移与 `C18`/`C19` 轨压冲击），传入 `raw` 则直接按原始输入评测（用于已预畸变分卷）；两种模式均**不读取** `TEST` 或 `BLIND` 标签/成绩来控制训练输入。二次结晶严格限定在 `<= 5.00%` 掩码站点内，其余 `>= 95%` 口袋 `Entry` 与 `100%` 稠密主干保持逐比特 `0 ULP` 不变，回执同时报告总 `crystal` 与本次新增 `added`。
