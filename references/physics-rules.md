# Physics Rules

物理题在理科综合卷中的排版规范。

## 物理题类型

| 类型 | 识别方式 | 排版要求 |
|------|---------|---------|
| 选择题 | 公式/物理量符号 | 同标准选择题环境 |
| 填空题 | 物理量符号 + 计算 | 同标准填空题环境 |
| 计算题 | 公式推导/数值计算 | `physicsquestions` 环境 |
| 作图题 | 题干有"如图"且图中有力/光/电路 | `physicsfigure{}{}{}` 或 `circuitdiagram{}{}` |

## 物理作图题

### 核心原则

- **图文不分离**：题干在上半部分，图在下半部分，同一半页内完成
- 图宽度不超过半页宽度
- 图题（"图X"）在图下方，字号不小于 9pt

### 力学分析图

```latex
\begin{physicsfigure}{6cm}{
  \tikz\draw[thick,->] (0,0) -- (3,0) node[below] {$F_1$};
  \draw[thick,->] (0,0) -- (0,2) node[left] {$F_2$};
}{
  力示意图
}
\end{physicsfigure}
```

### 电路图

```latex
\begin{circuitdiagram}{
  (0,0) to[battery1] (0,2) to[R] (3,2) to (3,0) to (0,0);
}{
  电路图
}
\end{circuitdiagram}
```

### 光路图

```latex
\begin{physicsfigure}{5cm}{
  \tikz\draw[thick] (0,0) -- (4,0);
  \draw[thick] (0,0) -- +(30:2) node[above] {$入射光$};
  \draw[thick,->] (2,0) -- +(330:1.5) node[right] {$折射光$};
}{
  光路图
}
\end{physicsfigure}
```

## 物理公式排版

物理计算题使用 `physics` 宏包提供的命令：

```latex
% 导数
\dv{x}{t}
\pdv{V}{T}

% 向量
\vec{F}
\vdot{E}
\cross{B}

% 算子
\hamiltonian
\lagrangian
```

## 常见错误

1. **不要** 把作图题的图放到另一半页（图文分离）
2. **不要** 用纯文本模拟物理量符号（下标丢失）
3. **不要** 把电路图画得过小（看不清节点关系）
4. **不要** 把计算题和作图题混在一个半页导致拥挤，优先保证作图题图文完整
