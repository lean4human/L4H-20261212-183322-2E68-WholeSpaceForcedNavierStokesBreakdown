# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Breakdown of forced three-dimensional Navier–Stokes solutions on the whole space

## Original statement

    For every viscosity $\nu>0$, exhibit an admissible initial velocity $u_0$ and external force $f$ for which there is no global smooth whole-space solution with uniformly bounded kinetic energy.
    
    Write $u_0(x)$ for the initial velocity, $f(x,t)$ for the external force, $u(x,t)\in\mathbb{R}^3$ for the velocity and $p(x,t)\in\mathbb{R}$ for the pressure. For $x\in\mathbb{R}^3$ and $t\ge 0$, the equations and initial condition are
    
    $$
    \partial_t u+(u\cdot\nabla_x)u=\nu\Delta_x u-\nabla_x p+f,\qquad
    \nabla_x\cdot u=0,\qquad u(x,0)=u_0(x).
    $$
    
    Here $\Delta_x$ is the spatial Laplacian applied to each velocity component. A global smooth solution has $u,p\in C^\infty(\mathbb{R}^3\times[0,\infty))$, with smoothness up to $t=0$.
    
    The whole-space solution must also have uniformly bounded kinetic energy. There must be a finite constant $E$ with
    $$
    \int_{\mathbb{R}^3}\lvert u(x,t)\rvert^2\,dx<E \quad\text{for all }t\ge 0.
    $$
    
    This statement is alternative C of the four alternatives in the Clay problem.

## Source or original work

    Charles L. Fefferman, Existence and Smoothness of the Navier–Stokes Equation, Clay Mathematics Institute, official problem description, alternative C, page 2.

## Definitions and assumptions

    The viscosity $\nu$ is a positive real number.
    
    The initial velocity $u_0:\mathbb{R}^3\to\mathbb{R}^3$ is smooth and divergence-free. For every multi-index $\alpha$ and every nonnegative integer $K$, a constant $C_{\alpha,K}$ satisfies
    $$
    \lvert\partial_x^\alpha u_0(x)\rvert\le C_{\alpha,K}(1+\lvert x\rvert)^{-K}
    \quad\text{for all }x\in\mathbb{R}^3.
    $$
    
    The force $f:\mathbb{R}^3\times[0,\infty)\to\mathbb{R}^3$ is smooth. For every spatial multi-index $\alpha$ and nonnegative integers $m,K$, a constant $C_{\alpha,m,K}$ satisfies
    $$
    \lvert\partial_x^\alpha\partial_t^m f(x,t)\rvert\le C_{\alpha,m,K}(1+\lvert x\rvert+t)^{-K}
    \quad\text{for all }x\in\mathbb{R}^3,\ t\ge 0.
    $$

## Source attribution

Authors: Charles L. Fefferman

Location: Page 2, alternative C, equations 1–7.

OpenAI, Finite Time Blowup for Navier–Stokes, Theorem 1.1, proves this whole-space alternative with zero initial velocity and a smooth force of compact space-time support.

Previous manuscript commit: `37edafc3bf359e47a87930fba89c4313338e28b8`

## 中文题名

带外力的三维 Navier–Stokes 全空间解失效

## 中文题面

对每个黏性系数 $\nu>0$，构造满足下述条件的初始速度 $u_0$ 和外力 $f$，使得全空间上不存在动能一致有界的全局光滑解。

记 $u_0(x)$ 为初始速度，$f(x,t)$ 为外力，$u(x,t)\in\mathbb{R}^3$ 为速度，$p(x,t)\in\mathbb{R}$ 为压力。对 $x\in\mathbb{R}^3$ 和 $t\ge 0$，方程与初始条件为

$$
\partial_t u+(u\cdot\nabla_x)u=\nu\Delta_x u-\nabla_x p+f,\qquad
\nabla_x\cdot u=0,\qquad u(x,0)=u_0(x).
$$

其中 $\Delta_x$ 对速度的各分量施加空间拉普拉斯算子。全局光滑解满足 $u,p\in C^\infty(\mathbb{R}^3\times[0,\infty))$，光滑性包括 $t=0$。

全空间解还须满足动能一致有界。存在有限常数 $E$，使得
$$
\int_{\mathbb{R}^3}\lvert u(x,t)\rvert^2\,dx<E \quad(t\ge 0)
$$

这是克雷原题四个选项中的分支 C。

## 中文假设

黏性系数 $\nu$ 为正实数。

初始速度 $u_0:\mathbb{R}^3\to\mathbb{R}^3$ 光滑且无散。对每个多重指标 $\alpha$ 和每个非负整数 $K$，存在常数 $C_{\alpha,K}$，使得
$$
\lvert\partial_x^\alpha u_0(x)\rvert\le C_{\alpha,K}(1+\lvert x\rvert)^{-K}
\quad(x\in\mathbb{R}^3)
$$

外力 $f:\mathbb{R}^3\times[0,\infty)\to\mathbb{R}^3$ 光滑。对每个空间多重指标 $\alpha$ 及非负整数 $m,K$，存在常数 $C_{\alpha,m,K}$，使得
$$
\lvert\partial_x^\alpha\partial_t^m f(x,t)\rvert\le C_{\alpha,m,K}(1+\lvert x\rvert+t)^{-K}
\quad(x\in\mathbb{R}^3,\ t\ge 0)
$$

## 中文来源说明

Charles L. Fefferman，《Navier–Stokes 方程的存在性与光滑性》，克雷数学研究所正式题目说明，第 2 页分支 C。
