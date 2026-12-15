# Emlearn

遵循 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md) 和 [封域契约](https://github.com/PerishLab/.github/blob/main/governance/bailiwick.md)。

## Question

只给常量 1、实变量和二元算子 E(a,b) = exp(a) − ln(b)，怎样在求值前识别等价结构，既消去中间运算，又不丢失原式的定义条件；在此严格正性与线性预算边界内，异步多模态观测又如何跨变步长与静默区间收缩传输、经有界子空间耦合逆伴随投影，并单调演化出稀疏正锥与迟滞冻结的受保护 EML 表示，同时对纯符号核心保持零浮点污染？

## Responsibility

Emlearn 拥有分层隔离的双层纯 Simplex 工作区：

- 第零层（`lemmas/emlearn/`）拥有实数 EML 原式、符号消解及定义条件的零浮点代数表示。核心对象是有序节点、原式根、结果根和正性要求，单次解析使用调用者提供的节点空间。
- 第一层（`lemmas/kernel/`、`lemmas/evolve/`）拥有确定性线性预算（`Budget`）、位精确有界标量与三角核、4×4 分块线性与 Cholesky 代数（`kernel`），以及三通道 2×2 阻尼谐振异步状态汇流、4×4 耦合变量投影逆伴随、双命中影子晋升护盾与正锥迟滞冻结演化（`evolve`）。
- 展示端（`apps/emlearn/`）从第零层结果读取原式与条件，保持全部数学 Lemma 与宿主交互彻底分离。

## Invariants

- 第零层零浮点与符号隔离：`lemmas/emlearn/` 零外部依赖、零 `f64` 记号。维持实数语义，每个 E 的右操作数必须严格为正；仅已知为正的 1 或指数免记自身正性条件；内层要求不得因外层化简而删除，发现严格正性与零或负值冲突时显式标记空域。结构键包含种类与有序操作数，相同子项共享编号且正性要求按并集合并；解析失败返回 `Option.none`；不得用采样相等或浮点容差替代等价证明。
- 正交有向无环依赖拓扑：`emlearn` 独立无依赖，`kernel` 独立无依赖，`evolve` 仅单向依赖 `kernel`，禁止反向或环状耦合，保持跨席位耦合熵为零，确保第一层演进对 `lemmas/emlearn/` 产生零浮点与零封印污染。
- 第一层预算、正性管与收缩律：数值与演化例程显式扣减 `&var Budget`，预算耗尽或输入非有限值时立即拒绝。受保护数值 EML 基元的右操作数始终维持严格正性裕度（`>= tube > 0`）。2×2 阻尼谐振传输在正步长与正阻尼下严格范数收缩，未观测通道保持零跨通道写漂移，静默区间维持零新息漂移。4×4 耦合变量投影逆伴随与中心有限差分保持高精度一致（误差 `< 1e-8`）。影子基元须连续两次超越分支税（`18 * active + 12`）方可晋升，迟滞演化步保持能量单调不增（`after <= before`），冻结期内在唤醒阈值下保持零改写开销。
- 纯 Simplex 与单字命名：工作区只使用 Simplex，`lemmas/` 下零 `Host` 调用。遵循 No Magic、原子单字命名与结构配额，禁用浮点复合赋值与未经证明的快捷核。

## Non-goals

第零层不执行数值求值、复分支选择、定义域延拓或一般不等式定理判定。第一层不做无约束黑盒结构搜索、无界动态图自动微分、硬件或外部 FFI 加速核、依赖隐藏步号的调度、跨通道观测混写或旧工程复原。

## Authorities

- 第零层符号契约由 `lemmas/emlearn/form.sx` 定义，命令行由 `apps/emlearn/main.sx` 消费。
- 第一层数值基础契约由 `lemmas/kernel/{budget,scalar,wave,tile}.sx` 定义，多模态汇流与正锥演化契约由 `lemmas/evolve/{flow,frame,pool,evolve}.sx` 定义。
- 工作区与 Lemma 身份及无环依赖由两级 `simplex.toml` 声明；仓库布局、身份与发布 Lemma 清单（`["emlearn", "kernel", "evolve"]`）见 `plumb.toml`。
- 组织登记归 PerishLab/.github。产品决策、章程演进、进度和验收归 PerishLab/emlearn 原生 Issue。

## Verification

执行 `simplex format --check`、`simplex build --verify`、`simplex specs <目录>` 与 `simplex entropy --json`。规格同时覆盖第零层原式重建、交换律规范化、受保护抵消、正性保留、空域冲突与零浮点链接，以及第一层线性预算记账、4×4 分块对偶与耦合逆伴随有限差分校验（`< 1e-8`）、变步长静默区间谐振收缩与零漂移隔离、双命中诱饵拒绝和正锥迟滞单调冻结。交付前执行 `ectropy`、`plumb doctor` 与受管 Guard，只将实测范围写入验收。

## Exit

若其他封域以唯一公开接口完整承接实数 EML 符号代数与有界多模态演化契约，且全部消费者迁移并回验，合并或退役。若未来扩展需要突破零宿主纯 Simplex 边界或触及第零层零浮点隔离承诺，须在实现前先单独审议章程边界。
