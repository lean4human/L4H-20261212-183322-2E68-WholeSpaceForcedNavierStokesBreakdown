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
