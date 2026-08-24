# 方法聚焦模板

> 保留方法、训练信号和推理闭环。实验只写能够证明关键设计的结果。

# 论文题目

## 1. 任务接口

\[
\text{Input}\rightarrow f_\theta(\cdot)\rightarrow\text{Output}
\]

- 输入对象：
- 输出对象：
- 核心困难：

## 2. 必要符号

```text
symbol = meaning = role
```

## 3. 执行顺序

### Step 1

```text
Input → Operation → Output → Next
```

### Step 2

```text
Input → Operation → Output → Next
```

### Step 3

```text
Input → Operation → Output → Next
```

## 4. 训练信号

```text
source
→ filtering or transformation
→ target / reward
→ loss
→ trainable module
```

## 5. 核心公式链

```text
Eq. 1 defines ...
↓
Eq. 2 produces ...
↓
Eq. 3 updates ...
```

## 6. 训练与推理

```text
Training: data → forward → objective → update
Inference: new input → retained modules → output
```

## 7. 支撑证据

- full model：
- decisive ablation：
- cost or failure：

## 8. 方法边界

- 必需输入：
- 隐含假设：
- 失效条件：
