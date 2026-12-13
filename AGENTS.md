# Emlearn

遵循 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md) 和 [封域契约](https://github.com/PerishLab/.github/blob/main/governance/bailiwick.md)。

## Question

只给常量 1、实变量和二元算子 E(a,b) = exp(a) − ln(b)，怎样在求值前识别等价结构，既消去中间运算，又不丢失原式的定义条件？此前每个实验都要独立展开表达式、识别相同子项并追查失效点。

## Responsibility

Emlearn 拥有 EML 原式、符号消解及定义条件的代数表示。核心对象是有序节点、原式根、结果根和正性要求。单次解析使用调用者提供的节点空间。展示端从同一结果读取原式与条件，保持纯代数核心与宿主交互分离。

## Invariants

- 实数语义。每个 E 的右操作数必须严格为正。只有已知为正的 1 或指数可免记其自身的正性条件。内层要求不得因外层化简而删除。发现严格正性与零冲突时显式标记空域。
- 每个结构键包含种类和有序操作数。相同子项共享编号，正性要求按并集合并。只有同一构造内的完整结构相等才能用于抵消。不同编号不证明不等价。
- 原式与结果均可沿子节点重建。分支只指向更早的节点。符号中的编码是载荷。解析失败时工作区不能当作结果。不得用采样相等、浮点容差或原树连续左边数替代等价证明。
- 只使用 Simplex。核心无宿主调用。遵循 No Magic 和单字命名，不引入未经证明的快捷核。

## Non-goals

不执行数值求值、复分支选择、定义域延拓或一般不等式判定。不做表达式搜索、自动微分、训练、通道建模、设备加速或旧工程复原。

## Authorities

- 产品契约由 `lemmas/emlearn/form.sx` 定义。命令行由 `apps/emlearn/main.sx` 消费。
- 工作区和 Lemma 身份由两级 `simplex.toml` 声明。仓库身份见 `plumb.toml`。
- 组织登记归 PerishLab/.github。产品决策、进度和验收归 PerishLab/emlearn 原生 Issue。域登记、仓库与分发状态按各自权威记录核实。

## Verification

执行 `simplex format --check`、`simplex build` 与 `simplex specs <目录>`。规格覆盖原式重建、抵消、异项拒绝、正性保留、空域和容量边界。交付前执行 `plumb doctor` 与受管 Guard。只将实测范围写入验收。

## Exit

若其他封域以唯一公开接口完整承接原式、条件和消解，且全部消费者迁移并回验，合并或退役。若一种扩展需要独立章程和使用承诺，先单独审议其边界。
