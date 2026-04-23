# Biology Rules

生物题在理科综合卷中的排版规范。

## 生物题类型

| 类型 | 识别方式 | 排版要求 |
|------|---------|---------|
| 选择题 | 生物术语/DNA/细胞等 | 同标准选择题环境 |
| 填空题 | 生物术语 | 同标准填空题环境 |
| 读图题 | 题干有"如图"且图为生物图 | `biofigure{}{}{}` |
| 遗传系谱题 | "遗传"/"基因型"/"表现型"且有系谱图 | `pedigree{}{}{}` |
| 流程/曲线题 | 实验步骤或坐标曲线 | `bioflow{}{}{}` 或 `bioaxis{}{}` |

## 生物读图题

### 核心原则：图文不分离

- 题干在上一部分，图在下一部分，**不可分离**
- 图宽度不超过半页宽度
- 图题在图下方，字号不小于 9pt

### 细胞结构图

```latex
\begin{biofigure}{7cm}{
  \tikz\draw[thick] (0,0) circle [radius=1.5cm];
  \draw[thick] (0,0) circle [radius=0.4cm];
  \node at (0,0) {核};
  \draw[thick] (1,0.5) -- +(0.5,0.5) node[above] {线粒体};
}{
  动物细胞模式图
}
\end{biofigure}
```

### 器官/组织结构图

```latex
\begin{biofigure}{6cm}{
  \tikz\draw[thick,fill=gray!20]
    (0,0) .. controls (1,1) and (2,0) .. (3,0) .. controls (2,-1) and (1,-1) .. (0,0);
}{
  叶片横切结构图
}
\end{biofigure}
```

## 遗传系谱图

### 规范

- 男性：方形；女性：圆形
- 患者：阴影填充；携带者：虚线边框
- 用罗马数字 I/II/III 标注世代
- 用阿拉伯数字标注个体序号

```latex
\begin{pedigree}{
  \node[male] (1a) at (0,0) {I1};
  \node[female] (1b) at (2,0) {I2};
  \node[male,affected] (2a) at (0,2) {II1};
  \node[female] (2b) at (2,2) {II2};
  \draw[thick] (1a) -- (1b);
  \draw[thick] (1a) -- (2a);
  \draw[thick] (1b) -- (2a);
}{
  遗传系谱图
}{方形为男性，圆形为女性，阴影为患者}
\end{pedigree}
```

## 流程图

```latex
\bioflow{取材}{切片}{染色}

% 或更多步骤
\begin{tikzpicture}[node distance=1.5cm,
  every node/.style={draw,rectangle,minimum height=1cm,text width=2.8cm,align=center}]
  \node (n1) {实验材料};
  \node (n2)[right=of n1] {处理};
  \node (n3)[right=of n2] {培养};
  \node (n4)[right=of n3] {观察记录};
  \draw[->] (n1)--(n2)--(n3)--(n4);
\end{tikzpicture}
```

## 坐标曲线图（pgfplots）

```latex
\begin{bioaxis}{时间 (h)}{细胞数量}{0}{24}{0}{6000}{
  \addplot[smooth,thick,mark=*] coordinates {
    (0,100) (4,200) (8,450) (12,900) (16,1800) (20,3500) (24,6000)
  };
}
\end{bioaxis}
```

## 常见错误

1. **不要** 把图切成两半（一半在左半页一半在右半页）
2. **不要** 把图放在半页底部但题干在另一半页顶部
3. **不要** 用位图（PNG/JPG）直接插入生物模式图（应用 TiKZ 矢量绘制）
4. **不要** 把系谱图缩得太小导致看不清世代关系
5. **不要** 把流程图横向拉得太长超出半页宽度
