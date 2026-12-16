# Emlearn

遵循 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md) 和 [封域契约](https://github.com/PerishLab/.github/blob/main/governance/bailiwick.md)。

## Question

只给常量 1、实变量和二元算子 E(a,b) = exp(a) − ln(b)，怎样在求值前识别等价结构，既消去中间运算，又不丢失原式的定义条件；在此严格正性与线性预算边界内，异步多模态观测又如何跨变步长与静默区间收缩传输、经有界子空间耦合逆伴随投影、单调演化出稀疏正锥与迟滞冻结的受保护 EML 表示，并以“低精度连续主干 + 稀疏软双精度 EML 活跃口袋”与有界磁带反向自动微分、第零层代数重整化锤及双尺度优化器，在不逆向、零第三方算子库前提下完成跨三端同语义深层堆叠训练与并行加速，同时对纯符号核心保持零浮点污染？

## Responsibility

Emlearn 拥有分层隔离的三层纯 Simplex 工作区：

- 第零层（`lemmas/emlearn/`）拥有实数 EML 原式、符号消解及定义条件的零浮点代数表示。核心对象是有序节点、原式根、结果根和正性要求，单次解析使用调用者提供的节点空间。
- 第一层（`lemmas/kernel/`、`lemmas/evolve/`）拥有确定性线性预算（`Budget`）、位精确有界标量与三角核、4×4 分块线性与 Cholesky 代数（`kernel`），以及三通道 2×2 阻尼谐振异步状态汇流、4×4 耦合变量投影逆伴随、双命中影子晋升护盾与正锥迟滞冻结演化（`evolve`）。
- 第二层孵化张量并行与深层微分底座（`lemmas/tensor/`、`lemmas/stack/`、`lemmas/device/`）拥有零权能软双精度误差补偿对（`Carry` `f32x2` TwoSum/TwoProd 与对数尺度分离）、正锥光滑拼接稀疏 EML 口袋树及异常值摘要、四大融合算子与纯 `.sx` PTX / Metal MSL 内核生成器（`tensor`），基于 `Pool<T>` 容量硬顶的有界反向自动微分磁带、多层（8–16+ 层）深度缩放残差伴随、桥接第零层符号消解的数学锤重整化与迟滞降档毕业、双尺度 `Carry` 优化器（`stack`），并由设备层（`device`）仅经原生 `gpu` 与 `thread` 权能承接 Windows PTX、macOS Metal 与 Linux 多线程 SIMD 同语义前向、伴随与训练执行。
- 展示端（`apps/emlearn/`）从第零层结果读取原式与条件，保持全部数学与张量 Lemma 与宿主交互彻底分离。

## Invariants

- 第零层零浮点与符号隔离：`lemmas/emlearn/` 零外部依赖、零 `f32`/`f64` 记号。维持实数语义，每个 E 的右操作数必须严格为正；仅已知为正的 1 或指数免记自身正性条件；内层要求不得因外层化简而删除，发现严格正性与零或负值冲突时显式标记空域。结构键包含种类与有序操作数，相同子项共享编号且正性要求按并集合并；解析失败返回 `Option.none`；不得用采样相等或浮点容差替代等价证明。
- 正交有向无环依赖拓扑：`emlearn` 独立无依赖，`kernel` 独立无依赖，`evolve` 仅单向依赖 `kernel`，`tensor` 仅单向依赖 `kernel`（零权能），`stack` 仅单向依赖 `emlearn`、`kernel`、`tensor`（零权能），`device` 仅单向依赖 `kernel`、`tensor`、`stack` 并最小化声明 `gpu`、`thread` 原生权能；禁止反向或环状耦合，确保上层演进对 `lemmas/emlearn/` 产生零浮点与零封印污染。
- 预算、正性管、软双精度、有界磁带与三端同语义律：数值、演化、深层微分与张量调度例程显式扣减 `&var Budget`，预算耗尽或输入非有限值时立即拒绝；反向传播磁带基于 Simplex `Pool<T>` 强制容量硬顶与游标复用，步间零堆泄漏。受保护数值 EML 基元的右操作数始终维持严格正性裕度（`>= tube > 0`），并在正锥尺度阈值处一阶光滑转入对数主导渐近律，杜绝极值指数上溢为 `Inf`/`NaN`；软双精度累加器（`Carry`）显式捕获微小残差与亚 ULP 参数更新尾量。罕见极值经双命中护盾升维捕获、第零层零浮点符号消解重整化放缩与李雅普诺夫单调能量守卫后迟滞降档毕业（冻结后零相位抖动、零正锥越界）。稀疏口袋按拓扑深度齐次编码以消除 Warp 分支发散；纯 `.sx` 生成的 PTX、MSL 与多线程 SIMD CPU 路径在同一输入及极值注入下前向与伴随输出误差严格受理论界约束。2×2 阻尼谐振传输严格范数收缩。
- 纯 Simplex、零逆向与单字命名：工作区只使用 Simplex，`lemmas/` 下零 `Host` 调用、零 C/C++/Rust FFI、零第三方算子库（零 `cublas`、`cudnn`、`MPSGraph`）且严禁任何二进制逆向。遵循 No Magic、原子单字命名与结构配额，禁用浮点复合赋值与未经证明的快捷核。

## Non-goals

第零层不执行数值求值、复分支选择、定义域延拓或一般不等式定理判定。第一层与第二层不做无约束黑盒结构搜索、无界动态图自动微分、第三方闭源或外部 FFI 算子库绑定、二进制逆向兼容、依赖隐藏步号的调度、跨通道观测混写或旧工程复原。

## Authorities

- 第零层符号契约由 `lemmas/emlearn/form.sx` 定义，命令行由 `apps/emlearn/main.sx` 消费。
- 第一层数值基础契约由 `lemmas/kernel/{budget,scalar,wave,tile}.sx` 定义，多模态汇流与正锥演化契约由 `lemmas/evolve/{flow,frame,pool,evolve}.sx` 定义。
- 第二层孵化张量代数与 PTX / MSL 生成器契约由 `lemmas/tensor/{pair,pocket,matrix,driver,metal}.sx` 定义，有界反向磁带、深层堆叠伴随、第零层符号重整化锤与双尺度训练契约由 `lemmas/stack/{tape,layer,hammer,train}.sx` 定义，三端统一 GPU / 多线程 SIMD 调度与深层运行器契约由 `lemmas/device/{worker,engine,runner}.sx` 定义。
- 工作区与 Lemma 身份、最小权能及无环依赖由两级 `simplex.toml` 声明；仓库布局、身份与发布 Lemma 清单（`["emlearn", "kernel", "evolve", "tensor", "stack", "device"]`）见 `plumb.toml`。
- 组织登记归 PerishLab/.github。产品决策、章程演进、进度和验收归 PerishLab/emlearn 原生 Issue。

## Verification

执行 `simplex format --check`、`simplex build --verify`、`simplex specs <目录>` 与 `simplex entropy --json`。规格覆盖第零层原式重建、交换律规范化、受保护抵消、正性保留、空域冲突与零浮点链接，第一层线性预算记账、4×4 分块对偶与耦合逆伴随有限差分校验（`< 1e-8`）、变步长静默区间谐振收缩与零漂移隔离、双命中诱饵拒绝和正锥迟滞单调冻结，以及第二层 `Carry` 防吞没、正锥极值光滑拼接与口袋伴随有限差分、四大融合算子对齐、8–16 层堆叠自动微分与有界 `Pool<T>` 磁带零泄漏、极值升维捕获—第零层符号重整化放缩—迟滞降档毕业与极值脉冲对照基准、纯 `.sx` PTX/MSL 内核完备性及三端（Windows PTX、macOS Metal、Linux 多线程 SIMD）真机对齐。交付前执行 `ectropy`、`plumb doctor` 与受管 Guard，只将实测范围写入验收。

## Exit

- 孵化张量引理拆分（Split）判据：`lemmas/tensor`、`lemmas/stack` 与 `lemmas/device` 当前作为 Emlearn 内部引理孵化；当出现不少于两个独立于 Emlearn 的外部封域消费方，且软双精度 `Carry` 协议、有界磁带伴随、四大融合算子缓冲 ABI 与纯 `.sx` PTX/MSL 代码生成契约跨连续稳定版本收敛且无 Emlearn 专属符号耦合时，按封域拆分流程独立为专用张量并行封域，由 Emlearn 改为经 Wharf 版本依赖消费并移除本地孵化目录。
- 合并或退役判据：若其他封域以唯一公开接口完整承接实数 EML 符号代数与有界多模态演化契约，且全部消费者迁移并回验，合并或退役。若未来扩展需要突破零宿主纯 Simplex 边界、引入第三方算子库或触及第零层零浮点隔离承诺，须在实现前先单独审议章程边界。
