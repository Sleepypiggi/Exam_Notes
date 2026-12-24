# **Stochastic Calculus**

We have previously established under the B/S model that asset prices are a **stochastic process** dependent on **Brownian Motion**. It is critical to understand more to be able to price more advanced derivatives.

They are random variables used to describe how something uncertain **evolves over time** due to a component of randomness. There is an important change in notation:

* $Z_{t}$ refers to the value of the process at a **specific time**
* ${Z_{t}}_{t \gt 0}$ refers to the **entire stochastic process**

## **Brownian Motion**

Brownian Motion is denoted by ${W_{t}}_{t \gt 0}$ is a **specific type** of stochastic process with the following definition:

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

### **Markov Property**

The first key property of BMs is known as the **Markov Property**. The key idea is that ONLY **current value** of the stochastic process is useful in predicting future values of the BM process; the **path to the current time is irrelevant**.

!!! Note

    This is similar to the memoryless property of the exponential distribution.

Mathematically speaking, there are two levels to the markov property

* Normal - $W_{t} | \mathcal{f}_{s} = W_{t} | W_{s}$
* Strong - $W_{t} - W_{s} \perp \mathcal{f}_{s}$

$\mathcal{f}$ is known the **Filtration**, which is a *set* that contains **all observable information up till and including** the specified time. The filtration grows over time; the filtration at one time is a subset of the filtration at a future time.

$$
\begin{aligned}
    \mathcal{f} &= \text{{All observable information up}} \\
    \mathcal{f}_{s} \subsetqeq \mathcal{f}_{t}
\end{aligned}
$$

The normal variant states the distribution conditional knowing everything up to this point and the distribution knowing *only* the most recent outcome is the same; in other words, **everything else that happened before the current outcome is not useful** in predicting the future price as it did not change the distribution.

The strong variant makes a similar claim. To better understand it, consider the following:

$$
     W_{t} = W_{s} + (W_{t} - W_{s})
$$

Since the increment is independent of $\mathcal{f}_{s}$, $W_{t}$ is only dependent on the filtration through the current asset price (most recent outcome). All other information included in the filtration is not relevant.

### **Martingale Property**

The other key property of BMs is the **Martingale Property**. The key idea is that **best guess for the future value is simply the current value** of the process.

Formally, there are three conditions required for a process to be a Martingale:

1. **Martingale Equality** - $E[W_{t} | \mathcal{F}_{t}] = W_{s}$
2. **Finite Mean** - $E(\abs(X)) < \infty$
3. **Adapted Process** - Current value of the process can be determined by available information at the time $\mathcal{F}_{t}$

In order to prove the martingale equality, it is important to understand the implications of being an adapted process. If $\mathcal{F}_{t}$ already has information about the process at the current time, then the current value has already been realized and hence the **expected value is simply the realized value**; there is no more prediction:

$$
    \text{Adapted Process} \implies E(W_{t} | \mathcal{F}_{t}) = W_{t}
$$

!!! Note

    Naturally, this means that if the time of the process is less than or equal to the time of the filtration, the expectation will result in the realized value:

    $$
        s \lt t \implies E(W_{s} | \mathcal{F}_{t}) = W_{s}
    $$

Using this, the martingale equality can be proven for BM:

$$
\begin{aligned}
    E[W_{t} | \mathcal{F}_{s}]
    &= E[W_{s} + (W_{t} - W_{s}) | \mathcal{F}_{s}] \\
    &= E[W_{s} | \mathcal{F}_{s}] + E[(W_{t} - W_{s}) | \mathcal{F}_{s}] \\
    &= \underbrace{W_{s}}_{\text{Adapted Process}} + \underbrace{E(W_{t} - W_{s})}_{\text{Strong Markov}} \\
    &= W_{s} + (0 - 0) \\
    &= W_{s}
\end{aligned}
$$

!!! Tip

    The other two conditions are more intuitive:

    * Finite mean can be **proven via integration** that integrating from negative to positive infinity yields a result
    * Adapted process is implied **based on the definition of the filtration** in a stochastic calculus context

### **Conditional Distribution**

Combining the information above, we can obtain a conditional distribution for the process:

$$
\begin{aligned}
    E(W_{t} | \mathcal{F}_{s}) &= W_{s} \\
    \\
    \Var{W_{t} | \mathcal{F}_{s}}
    &= t - s \\
    \\
    \therefore W_{t} | \mathcal{F}_{s} &\sim N(W_{s}, t - s)
\end{aligned}
$$

## **BM Variations**

The BM discussed is known as a **Standard Brownian Motion**. Other types of BMs build upon the standard variant.

### **Arithmetic Brownian Motion**

### **Geometric Brownian Motion**

## **Ito Calculus**





### **Taylor Series**

### **Partial Derivatives**

## **Integration**

## **Differential Equation**

### **Ito’s Lemma**





