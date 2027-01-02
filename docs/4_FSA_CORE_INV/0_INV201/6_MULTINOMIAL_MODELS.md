# **Multinomial Models**

Multinomial models are a **generalization** of the binomial model that aims to better replicate reality by **accomodating multiple possible price movements**, rather than just two. Using this more robust framework, the option pricing theory covered previously will be more formally stated.

## **Introduction**

Under the Binomial model, there are only two possible asset price movements in each period. Under the Multinomial model, this will be **expanded to $M$ possible asset price movements**, hence multi rather than bi. For simplicity, we will ONLY consider a **one-period** multinomial model.

Given the **increased number of paths** that an asset can take, we need to have a **proper definition** for them to easily reference them. They will be known as **states** ($\omega$). Given that there are $m$ possible movements, there are hence **$M$ possible states**:

$$
    \Omega = \set{\omega^{1}, \omega^{2}, \dots, \omega^{M}}
$$

!!! Warning

    The superscripts refer to the state and NOT the power!

!!! Note

    For the binomial model, there are are only two possible states; $\set{\omega^{u}, \omega^{d}}$.

Let the function $S$ map $\omega$ to the **corresponding price** of the asset. The multinomial model also allows for **multiple assets** ($N$ possible assets), resulting in the following $N \times M$ price matrix:

* $N$ possible assets - N rows
* $M$ possible states - M columns

$$
    \vec{S}_{T}(\Omega)
    =
    \begin{bmatrix}
        S^{1}_{T}(\omega^{1}) & S^{1}_{T}(\omega^{2}) & \dots & S^{1}_{T}(\omega^{M}) \\
        S^{2}_{T}(\omega^{1}) & S^{2}_{T}(\omega^{2}) & \dots & S^{2}_{T}(\omega^{M}) \\
        \vdots & \vdots & \ddots & \vdots \\
        S^{2}_{T}(\omega^{1}) & S^{2}_{T}(\omega^{2}) & \dots & S^{2}_{T}(\omega^{M}) \\
    \end{bmatrix}
$$

!!! Note

    In reality, a full multinomial will require a "3D matrix" to include the time dimension.

However, at time 0, since there is only ONE starting state ("state 0"), the above collapses into an $N \times 1$ matrix:


$$
    \vec{S}_{0}(\Omega)
    =
    \begin{bmatrix}
        S^{1}_{0}(\omega^{0}) \\
        S^{2}_{0}(\omega^{0}) \\
        \vdots \\
        S^{2}_{0}(\omega^{0})
    \end{bmatrix}
$$

<!-- AI Generated -->

!!! Warning

    Strictly speaking, the starting state is not defined; there is NO $\omega_{0}$. Thus, the above should be represented as:

    $$
        \vec{S}_{0}
        =
        \begin{bmatrix}
            S^{1}_{0} \\
            S^{2}_{0} \\
            \vdots \\
            S^{2}_{0} \\
        \end{bmatrix}
    $$

!!! Warning

    Unfortunately, the above it is commonly referred to as the **Dividend Matrix**, thus it is commonly denoted as $\vec{D}$, which is rather unintuitive.

For each asset, we define the **number of units** of that asset we hold and the **corresponding position** using $\psi$ - positive for long, negative for short:

$$
    \vec{\psi} = [\psi_{1} & ]
$$


## **Arrow Debreu Securities**