# **Stochastic Calculus**

We have previously established under the B/S model that asset prices are a **stochastic process** dependent on **Brownian Motion**. It is critical to understand more to be able to price more advanced derivatives.

They are random variables used to describe how something uncertain **evolves over time** due to a component of randomness. There is an important change in notation:

* $Z_{t}$ refers to the value of the process at a **specific time**
* ${Z_{t}}_{t \gt 0}$ refers to the **entire stochastic process**

## **Brownian Motion**

Brownian Motion is denoted by ${W_{t}}_{t \gt 0}$ is a **specific type** of stochastic process with the following properties:

1. The process **starts at 0**
2. The process is **continuous** in time
3. Increments in the process are **stationary**
4. **Non-overlapping** increments are **independent of one another**

!!! Tip

    It is necessary to show ALL the above are true to conclude that a process follow BM.

Stationary increments means that the increments of the **same length follow the same distribution**, regardless of the starting time:

$$
\begin{aligned}
    W_{s+t} - W_{s} &\sim N(0,t) \sim N(0, (\sqrt{t})^{2}) \\
    W_{6} - W_{2} &= W_{6} - W_{2} &\sim N(0,4)
\end{aligned}
$$

The process at any specific time can also be **viewed as an increment from the starting value**, thus we can obtain the distribution of the variable at a specific time:

$$
    Z_{t} = Z_{t} - Z_{0} \sim N(0, t)
$$

Independence of non-overlapping increments means that increments are **independent of their starting value**. Even though the variable at any specific time is an increment by itself, they are **all overlapping** and hence are NOT independent of each other.

$$
    W_{s+t} - W_{s} \perp W_{s} - W_{0}
$$

Instead, the covariance between two brownian variables can be shown to be the **smaller of the time periods**:

$$
\begin{aligned}
    \text{Cov}(W_{s}, W_{t})
    &= \text{Cov}(W_{s}, W_{t} - W_{s} + W_{s}) \\
    &= \text{Cov}(W_{s}, W_{s} + (W_{t} - W_{s})) \\
    &= \text{Cov}(W_{s}, W_{s}) + \text{Cov}(W_{s}, W_{t} - W_{s}) \\
    &= \text{Var}(W_{s}) + \underbrace{\text{Cov}(W_{s} - W_{0}, W_{t} - W_{s})}_{t \gt s, \text{Non-Overlapping}} \\
    &= s + 0 \\
    &= s \\
    &= \min(s,t)
\end{aligned}
$$

!!! Tip

    If $s \lt t$ instead, the proof can be easily changed to show that the covariance is $t$ (smaller of the two).

!!! Note

    The correlation has an interesting result:

    $$
    \begin{aligned}
        \rho
        &= \frac{Cov(W_{t}, W_{s})}{\sqrt{\text{Var}(W_{t}), \text{Var}(W_{s})}} \\
        &= \frac{\min (s,t)}{\sqrt{st}} \\
        \\
        t \gt s &\implies \frac{s}{\sqrt{st}} \sqrt{\frac{s}{t}} \\
        s \gt t &\implies \frac{t}{\sqrt{st}} \sqrt{\frac{t}{s}} \\
        \\
        \therefore \rho &= \sqrt{\frac{min(W_{s}, W_{t})}{max(W_{s}, W_{t})}}
    \end{aligned}
    $$

## **BM Variations**

### **Arithmetic Brownian Motion**

### **Geometric Brownian Motion**





