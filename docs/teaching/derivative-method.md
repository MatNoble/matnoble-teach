---
title: 微分万能公式：复合函数求导与一阶微分形式不变性
breadcrumb: 微分万能公式
description: 如何对多层复合函数求导？从链式法则与一阶微分形式不变性出发，掌握由外向内逐层微分的方法，并结合隐函数、参数方程、对数求导和变上限积分例题理解其应用与边界。
tags: ["微积分", "复合函数求导", "链式法则", "一阶微分形式不变性", "微分万能公式"]
head:
  - - script
    - type: application/ld+json
    - |
      {
        "@context": "https://schema.org",
        "@type": "TechArticle",
        "headline": "微分万能公式：复合函数求导与一阶微分形式不变性",
        "description": "利用链式法则的微分形式识别复合函数结构，由外向内逐层微分，并讨论隐函数、参数方程、对数求导与变上限积分的应用。",
        "keywords": "微积分, 复合函数求导, 链式法则, 一阶微分形式不变性, 微分万能公式",
        "url": "https://teach.matnoble.top/teaching/derivative-method",
        "mainEntityOfPage": "https://teach.matnoble.top/teaching/derivative-method",
        "inLanguage": "zh-CN",
        "author": {"@type": "Person", "name": "MatNoble", "url": "https://matnoble.top/about"}
      }
  - - script
    - type: application/ld+json
    - |
      {
        "@context": "https://schema.org",
        "@type": "FAQPage",
        "mainEntity": [
          {
            "@type": "Question",
            "name": "微分万能公式与链式法则有什么区别？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "数学内容相同。微分万能公式是对链式法则一阶微分形式 d[f(□)] = f'(□) d(□) 的教学命名，重点是用方框保留内层表达式，显式展示由外向内逐层展开的过程。"
            }
          },
          {
            "@type": "Question",
            "name": "复合函数求导是由内向外还是由外向内？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "计算复合函数的值通常由内向外；按一阶微分形式不变性展开微分则由外向内。两种顺序对应不同任务，并不矛盾。"
            }
          },
          {
            "@type": "Question",
            "name": "微分万能公式能替代乘积法则和商法则吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "不能。求导前需要先识别函数的运算结构：复合结构使用链式法则，乘积与商分别使用乘积法则与商法则，必要时结合代数变形。"
            }
          },
          {
            "@type": "Question",
            "name": "为什么参数方程的二阶导数不能直接将两个二阶参数导数相除？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "因为二阶导数是将一阶导数再对自变量 x 求导。当 x'(t) ≠ 0 时，每一次对 x 求导都应使用求导算子 (1/x'(t)) d/dt。"
            }
          },
          {
            "@type": "Question",
            "name": "一阶微分形式不变性与换元积分有什么关系？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "二者都建立在链式法则之上。求导时展开 d(g(x))，第一类换元积分（凑微分法）则识别 g'(x) dx 并将其合并为 d(g(x))。"
            }
          }
        ]
      }
---

<ArticleHero
  tag="导数计算"
  title="微分万能公式：复合函数求导与一阶微分形式不变性"
  description="先看清函数的结构，再由外向内逐层微分。"
/>

面对一个复杂的函数，应该从哪里开始求导？许多求导错误并不是因为忘记了公式，而是因为没有分清外层函数与内层函数。

本文将链式法则的一阶微分形式称为**微分万能公式**（Universal Differential Formula）。这不是一个新的数学定理，而是一种组织求导过程的教学方法：识别外层函数，把内层函数视为整体，先处理外层，再逐层处理内层。

$$\boxed{\mathrm d[f(\square)]=f'(\square)\,\mathrm d(\square)}$$

方框不是新的变量或运算符，而是内层表达式的占位符。它提醒我们：对外层求导时，内层保持原样；随后再对内层求微分。

本文属于[微积分专题](/teaching/calculus)。你将看到，同一个思想如何贯穿复合函数、隐函数、参数方程、对数求导和变上限积分，并与换元积分发生联系。

## 1. 从一个简单的复合函数开始

求 $y=\sin(x^2)$ 的导数。

先不计算，观察函数是怎样构成的：

$$x\xrightarrow{\text{平方}}x^2\xrightarrow{\text{正弦}}\sin(x^2).$$

平方是内层，正弦是外层。计算函数值时，由内向外；按链式法则展开求导时，可以由外向内。

令 $u=x^2$，根据链式法则，

$$\frac{\mathrm dy}{\mathrm dx}=\frac{\mathrm dy}{\mathrm du}\frac{\mathrm du}{\mathrm dx}=\cos(x^2)\cdot 2x.$$

微分写法则将中间变量直接保留在原表达式中：

$$\begin{aligned}
\mathrm dy&=\mathrm d[\sin(x^2)]\\
&=\cos(x^2)\,\mathrm d(x^2)\\
&=2x\cos(x^2)\,\mathrm dx.
\end{aligned}$$

由 $\mathrm dy=y'\mathrm dx$ 读出 $y'=2x\cos(x^2)$。

两种方法的数学依据完全相同。微分写法的优势在于，不必为每一层都额外命名一个变量，同时可以清楚地看到尚未处理的微分。

## 2. 为什么这个公式成立？

设 $u=g(x)$，$y=f(u)$，且相关函数在所讨论的点可导。根据链式法则，

$$y'=f'(g(x))g'(x).$$

因此

$$\mathrm dy=f'(g(x))g'(x)\,\mathrm dx=f'(u)\,\mathrm du.$$

若 $u$ 本身就是自变量，仍有 $\mathrm dy=f'(u)\,\mathrm du$。这就是**一阶微分形式不变性**：无论 $u$ 是自变量还是中间变量，$\mathrm dy=f'(u)\mathrm du$ 的形式保持不变。

用方框表示 $u$，便得到本文的统一写法：

$$\mathrm d[f(\square)]=f'(\square)\,\mathrm d(\square).$$

这里不能把微分符号理解为无条件可约分的实数；当 $x$ 是自变量时，导数是 $\mathrm dy$ 相对于 $\mathrm dx$ 的系数。参数求导中的微分商也需要相应的非零条件。

## 3. 怎样由外向内逐层微分？

每一步只做一件事：找出当前微分表达式的最外层函数，对它求导，保持内层不变，并将内层写入新的微分符号中。

### 例 1：三层复合函数求导

求 $y=\ln(\sin(1+x^2))$ 的导数，讨论范围为 $\sin(1+x^2)>0$ 的区间。

$$\underbrace{\ln\bigl(\underbrace{\sin(\underbrace{1+x^2}_{\text{内层}})}_{\text{中层}}\bigr)}_{\text{外层}}$$

| 当前处理的函数 | 保持不变的内层 | 得到的外层导数因子 |
| --- | --- | --- |
| $\ln(\square)$ | $\sin(1+x^2)$ | $1/\sin(1+x^2)$ |
| $\sin(\square)$ | $1+x^2$ | $\cos(1+x^2)$ |
| $1+x^2$ | $x$ | $2x$ |

$$\begin{aligned}
\mathrm dy&=\frac{1}{\sin(1+x^2)}\mathrm d[\sin(1+x^2)]\\
&=\frac{\cos(1+x^2)}{\sin(1+x^2)}\mathrm d(1+x^2)\\
&=2x\cot(1+x^2)\,\mathrm dx.
\end{aligned}$$

所以 $\boxed{y'=2x\cot(1+x^2)}$。

注意，逐层展开的对象是尚未处理的 $\mathrm d(\square)$，而不是前面已经得到的导数因子。

### 不只有复合结构：和、积与商

若当前表达式的最外层是加法、乘法或除法，就应选择相应的微分规则：

$$\begin{aligned}
\mathrm d(u\pm v)&=\mathrm du\pm\mathrm dv,\\
\mathrm d(uv)&=u\,\mathrm dv+v\,\mathrm du,\\
\mathrm d\left(\frac uv\right)&=\frac{v\,\mathrm du-u\,\mathrm dv}{v^2}\quad(v\ne0).
\end{aligned}$$

例如 $y=e^{x^2}\sin x$ 的最外层是乘法，而不是指数或正弦函数：

$$\begin{aligned}
\mathrm dy&=\sin x\,\mathrm d(e^{x^2})+e^{x^2}\mathrm d(\sin x)\\
&=e^{x^2}(2x\sin x+\cos x)\,\mathrm dx.
\end{aligned}$$

因此，所谓统一方法并不是用一个公式替代所有求导规则，而是先识别结构，再选择对应的规则，直到所有微分都展开为自变量的微分。

## 4. 五类常见求导问题

多层复合函数已在上一节说明。下面再看四类典型应用。

### 4.1 隐函数求导：保留变量之间的依赖关系

求由 $x^2+y^2=1+\sin(xy)$ 确定的局部隐函数 $y=y(x)$ 的导数。

假设所讨论的点满足原方程且 $2y-x\cos(xy)\ne0$，隐函数定理保证该点附近可以把 $y$ 表示为 $x$ 的可导函数。例如 $(0,1)$ 满足这些条件。

对等式两边取微分：

$$\begin{aligned}
2x\,\mathrm dx+2y\,\mathrm dy
&=\cos(xy)\,\mathrm d(xy)\\
&=\cos(xy)(y\,\mathrm dx+x\,\mathrm dy).
\end{aligned}$$

整理得到

$$(2y-x\cos(xy))\,\mathrm dy=(y\cos(xy)-2x)\,\mathrm dx,$$

故

$$\boxed{y'=\frac{y\cos(xy)-2x}{2y-x\cos(xy)}}.$$

微分写法保留了 $\mathrm dy$，也保留了 $y$ 对 $x$ 的依赖关系，并没有假定二者相互独立。

**定点切线：**若只求 $xy-e^x+e^y=0$ 在 $(0,0)$ 处的切线，可先取微分，再代入该点：

$$x\,\mathrm dy+y\,\mathrm dx-e^x\mathrm dx+e^y\mathrm dy=0\quad\Longrightarrow\quad -\mathrm dx+\mathrm dy=0.$$

该点对 $y$ 的偏导数为 $1$，因此切线斜率为 $1$，切线方程为 $y=x$，不必先求一般导数。

### 4.2 参数方程求导：始终分清对哪个变量求导

设 $x=t^2$、$y=t^3$，求一阶和二阶导数。对 $t\ne0$，有 $x'(t)=2t\ne0$，故

$$\frac{\mathrm dy}{\mathrm dx}=\frac{y'(t)}{x'(t)}=\frac{3t^2}{2t}=\frac32t.$$

二阶导数仍然是对 $x$ 求导，而非对 $t$ 求导：

$$\boxed{\frac{\mathrm d^2y}{\mathrm dx^2}=\frac{1}{x'(t)}\frac{\mathrm d}{\mathrm dt}\left(\frac{\mathrm dy}{\mathrm dx}\right)=\frac{3}{4t}}.$$

这里用到的正是链式法则给出的求导算子 $\frac{\mathrm d}{\mathrm dx}=\frac{1}{x'(t)}\frac{\mathrm d}{\mathrm dt}$。原点处不能直接使用这一公式。

### 4.3 对数求导：先变换结构，再求微分

设 $y=x^{\sin x}$，其中 $x>0$。底数和指数都依赖 $x$，可先取自然对数：

$$\ln y=\sin x\ln x.$$

取微分并运用乘积法则：

$$\frac{\mathrm dy}{y}=\left(\cos x\ln x+\frac{\sin x}{x}\right)\mathrm dx.$$

从而

$$\boxed{y'=x^{\sin x}\left(\cos x\ln x+\frac{\sin x}{x}\right)}.$$

对数求导的关键是先将幂指结构转化为更易处理的乘积结构。

### 4.4 变上限积分求导：先识别积分函数，再处理上限

设

$$y=\int_0^{x^2}e^{-t^2}\,\mathrm dt.$$

令 $F(u)=\int_0^u e^{-t^2}\,\mathrm dt$，则 $y=F(x^2)$。由微积分基本定理，$F'(u)=e^{-u^2}$，于是

$$\mathrm dy=e^{-x^4}\mathrm d(x^2)=2xe^{-x^4}\,\mathrm dx.$$

因此 $\boxed{y'=2xe^{-x^4}}$。

即使被积函数没有初等函数形式的原函数，也不妨碍我们使用微积分基本定理与链式法则求导。

## 5. 理论边界：为什么二阶微分一般不具有形式不变性？

设 $u=g(x)$、$y=f(u)$，两函数二阶可导。以 $x$ 为自变量，固定 $\mathrm dx$，则

$$\begin{aligned}
\mathrm dy&=f'(u)\mathrm du,\\
\mathrm d^2y&=f''(u)(\mathrm du)^2+f'(u)\mathrm d^2u.
\end{aligned}$$

当 $u$ 是独立变量并固定 $\mathrm du$ 时，$\mathrm d^2u=0$。当 $u=g(x)$ 是中间变量时，$\mathrm d^2u=g''(x)(\mathrm dx)^2$，一般不能忽略。因此

$$\boxed{y''=f''(g(x))[g'(x)]^2+f'(g(x))g''(x)}.$$

例如，取 $f(u)=u^2$、$u=x^2$，则 $y=x^4$。上式两项分别为 $8x^2$ 和 $4x^2$，相加得到 $12x^2$。漏掉第二项就会得到错误结果。

若 $g$ 为仿射函数，则 $g''=0$，附加项消失。因此应说二阶微分**一般不具有**形式不变性，而不是在所有情况下都失效。

## 6. 从逐层微分到换元积分

若 $F'=f$，链式法则告诉我们：

$$\mathrm d[F(g(x))]=f(g(x))g'(x)\,\mathrm dx.$$

反过来，在适当的区间内，第一类换元积分法（凑微分法）可以写成

$$\begin{aligned}
\int f(g(x))g'(x)\,\mathrm dx
&=\int f(g(x))\,\mathrm d(g(x))\\
&=F(g(x))+C.
\end{aligned}$$

例如

$$\int 2x\cos(x^2)\,\mathrm dx=\int\cos(x^2)\,\mathrm d(x^2)=\sin(x^2)+C.$$

求导时，我们展开内层微分；积分时，我们识别能够合并成内层微分的因子。这两个方向由同一条链式法则联系起来。

## 7. 专题训练与进阶挑战

建议先判断函数结构，再动笔求微分。以下习题的提示与结果可以展开查看。

::: details 基础 1：多层复合函数
求 $y=\arctan(e^{3x})$ 的微分和导数。

$$\mathrm dy=\frac{1}{1+e^{6x}}\mathrm d(e^{3x})=\frac{3e^{3x}}{1+e^{6x}}\mathrm dx.$$

所以 $y'=3e^{3x}/(1+e^{6x})$。
:::

::: details 基础 2：幂指函数与对数微分
求 $y=x^{\sin x}$（$x>0$）的导数。

先取对数 $\ln y=\sin x\ln x$，再求微分，得到

$$y'=x^{\sin x}\left(\cos x\ln x+\frac{\sin x}{x}\right).$$

完整过程见第 4.3 节。
:::

::: details 挑战 1：根式与反三角函数
求 $y=\arctan\left(\frac{\sqrt{1+x^2}-1}{x}\right)$（$x\ne0$）的导数。

令 $u=\frac{x}{\sqrt{1+x^2}+1}$。有 $|u|<1$，故 $y\in(-\pi/4,\pi/4)$。由正切倍角公式，$\tan(2y)=x$，从而 $2y=\arctan x$。

$$\boxed{y'=\frac{1}{2(1+x^2)}}.$$

原函数在 $x=0$ 未定义，但可以连续延拓为 $y(0)=0$。直接逐层微分亦可得到相同结果，但先化简函数结构能显著减少代数运算。
:::

::: details 挑战 2：笛卡尔叶形线的二阶导数
设 $x^3+y^3-3axy=0$，$a>0$，且 $y^2-ax\ne0$。求局部隐函数的二阶导数。

第一次取微分并比较 $\mathrm dx$ 的系数，得到

$$(x^2-ay)+(y^2-ax)y'=0.$$

再对 $x$ 求导：

$$2x-2ay'+2y(y')^2+(y^2-ax)y''=0.$$

代入 $y'=(ay-x^2)/(y^2-ax)$，利用原方程化简，得到

$$\boxed{y''=-\frac{2a^3xy}{(y^2-ax)^3}}.$$
:::

::: details 挑战 3：星形线的导数、法线与曲率
设 $x=a\cos^3t$，$y=a\sin^3t$（$a>0$），在 $\sin t\cos t\ne0$ 时，求一阶、二阶导数，并求 $t=\pi/4$ 处的法线和曲率。

$$\frac{\mathrm dy}{\mathrm dx}=-\tan t,\qquad \frac{\mathrm d^2y}{\mathrm dx^2}=\frac{1}{3a\cos^4t\sin t}.$$

在 $t=\pi/4$ 处，坐标为 $(a\sqrt2/4,a\sqrt2/4)$，切线斜率为 $-1$，法线斜率为 $1$，故法线方程为 $y=x$。

根据平面曲线的曲率公式 $K=|y''|/(1+(y')^2)^{3/2}$，得 $K=2/(3a)$。
:::

::: details 挑战 4：反函数的高阶导数
设 $y=f(x)$ 在区间内严格单调且三阶连续可导，并在所讨论的点满足 $f'(x)\ne0$。反函数记为 $x=g(y)$。

利用 $g'(y)=1/f'(x)$ 和求导算子 $\frac{\mathrm d}{\mathrm dy}=\frac{1}{f'(x)}\frac{\mathrm d}{\mathrm dx}$，逐次计算得到

$$g''(y)=-\frac{f''(x)}{[f'(x)]^3},\qquad g'''(y)=\frac{3[f''(x)]^2-f'''(x)f'(x)}{[f'(x)]^5}.$$
:::

::: details 挑战 5：复杂多因子根式的对数微分
求 $y=\sqrt[3]{\frac{(x-1)^2\sqrt{x+2}}{(x+3)^4e^{\sin x}}}$ 的微分及导数。

原函数定义域为 $[-2,+\infty)$。在 $x>-2$ 且 $x\ne1$ 时，$y>0$，可以取对数：

$$\ln y=\frac13\left(2\ln|x-1|+\frac12\ln(x+2)-4\ln(x+3)-\sin x\right).$$

因此

$$y'=\frac y3\left(\frac{2}{x-1}+\frac{1}{2(x+2)}-\frac4{x+3}-\cos x\right),\qquad \mathrm dy=y'\mathrm dx.$$

$x=1$ 处的局部行为与 $|x-1|^{2/3}$ 相同，不存在有限导数；$x=-2$ 为定义域端点，也不存在有限右导数。
:::

## 8. 完整讲义与 PDF 下载

网页正文已经覆盖主要计算方法及适用条件。配套 PDF 提供更多推导与训练材料。若讲义中存在与本文不同的例题或条件，请以本文经修订的数学表述为准。

<DownloadCard
  code="0365"
  fileUrl="/downloads/universal_differential_formula_notes.pdf"
>
  <template #default>微积分三大计算之导数篇：微分万能公式讲义 PDF</template>
  <template #description>
    关注微信公众号「数学思维探究社」，回复“微分万能公式”获取四位数字下载码。
  </template>
</DownloadCard>

## 9. 常见问题

### 微分万能公式与链式法则有什么区别？

数学内容相同。微分万能公式是本文对链式法则一阶微分写法的教学命名，重点是用方框保留内层表达式，显式展示逐层展开的过程。

### 复合函数求导是由内向外还是由外向内？

计算复合函数的值通常由内向外；按本文的方法展开微分则由外向内。两种顺序对应不同任务，不矛盾。

### 微分万能公式能替代乘积法则和商法则吗？

不能。需要先识别函数的运算结构：复合结构使用链式法则，乘积与商分别使用相应规则，必要时结合代数变形。

### 为什么参数方程的二阶导数不能直接将两个二阶参数导数相除？

因为二阶导数是将一阶导数再对 $x$ 求导。当 $x'(t)\ne0$ 时，每一次对 $x$ 求导都应使用算子 $\frac{1}{x'(t)}\frac{\mathrm d}{\mathrm dt}$。

### 一阶微分形式不变性与换元积分有什么关系？

二者都建立在链式法则上。求导展开 $\mathrm d(g(x))$，换元积分则识别 $g'(x)\mathrm dx$ 并将其合并为 $\mathrm d(g(x))$。

## 总结

求导首先是一个识别函数结构的问题。面对复杂函数，先问它是由哪些基本函数、哪些运算构成的，再决定当前应该使用哪一条求导规则。

对于复合结构，用方框暂时保留内层，反复应用

$$\mathrm d[f(\square)]=f'(\square)\,\mathrm d(\square).$$

最终将微分写成 $\mathrm dy=A(x)\mathrm dx$，便可读出 $y'=A(x)$。

这种方法的价值不在于增加一条需要记忆的公式，而在于让函数结构与求导过程保持清晰的对应关系。

继续学习：[微积分专题](/teaching/calculus) · [教学讲义目录](/teaching/)
