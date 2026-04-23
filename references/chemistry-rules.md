# Chemistry Rules

化学题在理科综合卷中的排版规范。

## 化学题类型

| 类型 | 识别方式 | 排版要求 |
|------|---------|---------|
| 选择题 | 化学式/A B C D 选项 | 同标准选择题环境 |
| 填空题 | 化学式/反应关键词 | 同标准填空题环境 |
| 方程式题 | 箭头符号→/⇌/化学式 | `\cequation{}{}` 或 `\crequilibrium{}{}` |
| 结构式题 | "结构式"/"键线式"/有机物名 | `chemstructure{}{}` |
| 装置图题 | 题干有"实验"且图中有化学仪器 | `chemequipment{}{}` |

## 化学方程式

### 不可逆反应

```latex
\cequation{2 H2 + O2}{2 H2O}
```

### 可逆反应

```latex
\crequilibrium{N2 + 3 H2}{2 NH3}
```

### 带反应条件

```latex
% 条件写在箭头上方/下方
\ch{2 KClO3 ->[MnO2][加热] 2 KCl + 3 O2}
```

### 多行方程式

每行居中，不跨半页切断：

```latex
\begin{center}
  \ch{2 KClO3 -> 2 KCl + 3 O2} \\[0.5em]
  \ch{CH4 -> C + 2 H2}
\end{center}
```

## 有机结构式（chemfig）

```latex
% 乙醇
\begin{chemstructure}{CH3-CH2-OH}{乙醇结构式}\end{chemstructure}

% 苯
\begin{chemstructure}{*6(-=-=-=-=)}{苯}\end{chemstructure}

% 乙酸
\begin{chemstructure}{CH3-COOH}{乙酸}\end{chemstructure}
```

### chemfig 关键语法

- 单键：`C-C`
- 双键：`C=C`
- 三键：`C≡C`
- 分支：`C(-[::90]H)(-[:270]OH)`
- 环：`*6(...)` 六元环

## 实验装置图

```latex
\begin{chemequipment}{
  (0,0) -- (0,3) -- (3,3) -- (3,0) -- cycle
  (1.5,0) -- (1.5,-1)
  (0.5,2) circle [radius=0.3];
}{
  制氢装置
}
\end{chemequipment}
```

## 常见错误

1. **不要** 把一个反应方程式切断到两个半页
2. **不要** 用纯文本模仿化学式（上标下标丢失）
3. **不要** 把结构式画得过密导致看不清
4. **不要** 把装置图放到另一半页（图文必须同半页）
5. **不要** 在同一半页内混排多个多行方程式（导致拥挤）
