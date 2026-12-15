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
