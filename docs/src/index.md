# Calculus of variations

## Mathematical formulation

Let consider $\mathscr{I}$ an open interval of $\mathbf{R}$, $\Omega$ an open set of $\mathbf{R}^n$ and 
a continuous application 

```math
    \begin{array}{rcll}
        L \colon & \mathscr{I} \times \Omega \times \mathbf{R}^n & \longrightarrow & \mathbf{R} \\
                  & (t, x, u) & \longmapsto     & L(t, x, u).
    \end{array}
```

We call such an application, a *Lagrangian*. Let $a$ and $b$ be two points of $\mathscr{I}$ such that
$a < b$. Let $x(\cdot) \in \mathscr{C}^1([a, b], \Omega)$, that is a continuous function on $[a, b]$,
valued in $\Omega$, differentiable on $(a, b)$, whom derivative $\dot{x}(\cdot)$ is continuous 
on $(a, b)$ and can be continuously extended to $[a, b]$. We define the *cost* associated to $x$ as
the functional

```math
J(x) \coloneqq \int_a^b L(t, x(t), \dot{x}(t))\, \mathrm{d}t.
```

Given two points $A$ and $B$ in $\Omega$, we are interested in the optimisation problem

```math
\mathrm{minimise}~  J(x) ~:~ x \in \mathscr{C}^1([a, b], \Omega),~ x(a) = A,~ x(b) = B,
```

that we can write also

```math
\mathrm{inf}_{x \in \mathscr{C}^1([a, b], \Omega)} \left\{ J(x) ~|~ x(a) = A,~ x(b) = B \right\}.
```

This *variational problem* is the most classical in *calculus of variations*. In this problem, the 
initial and final times are fixed, as well as the extremities.

From the optimal control point of view, the control dynamics is trivial: $\dot{x}(t) = u(t)$, 
with no constraints on the control, that is $u(t) \in \mathbf{R}^n$. This problem may be formulated
as

```math
\left\{ 
    \begin{array}{l}
        \displaystyle \min\, J(x, u) \coloneqq \displaystyle
        \int_a^b L(t, x(t), u(t)) \, \mathrm{d}t \\[1.0em]
        \dot{x}(t)  =  \displaystyle u(t), \quad  u(t) \in \mathbf{R}^n, 
        \quad t \in [a, b]
        \text{ a.e.}, \\[1.0em]
        x(a)=A, \quad x(b)=B,
    \end{array}
\right. 
```

with a slight abuse of notations since from the optimal control point of view, the cost depends
generally on the state $x$ and the control $u$.

You may find an example of such a problem [here](@ref catenoid).

## Reproducibility

```@setup main
using Pkg
using InteractiveUtils
```

```@example main
using Markdown # hide
Markdown.parse(join([ # hide
    "| Download | Contents |", # hide
    "| :--- | :--- |", # hide
    "| [`Project.toml`](assets/Project.toml) | the packages this documentation depends on directly |", # hide
    "| [`Manifest.toml`](assets/Manifest.toml) | the exact version of every package in the resolved dependency tree |", # hide
], "\n")) # hide
```

::: details Environment used to build this documentation

**Julia version and operating system**

```@example main
versioninfo() # hide
```

**Direct dependencies**

```@example main
Pkg.status() # hide
```

**Full dependency tree**

```@example main
Pkg.status(; mode = PKGMODE_MANIFEST) # hide
```

:::
