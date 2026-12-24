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

1. Martingale Equality -
2. Finite Mean
3. Adapted Process - 

The key to the proof is understandinf

### **Conditional Distribution**

## **BM Variations**

### **Arithmetic Brownian Motion**

### **Geometric Brownian Motion**

## **Ito Calculus**

### **Ordinary Calculus**

Before diving into the core of *stochastic* calculus, it is necessary to have a strong intuitive understanding of *ordinary* calculus.

Please refer to the primer on ordinary calculus for more details.

Loosely speaking, calculus is the study of change:

* **Differentiation** - Rate of change
* **Integration** - Accumulation of changes

!!! Tip

    A useful analogy is driving a car. Movement can be thought of as change in distance with respect to time:

* Differentiation - What is the speed of the car at a specific time?
* Integration - What is the exact distance the car has travelled at a specific time?


## **Differentiation**

Differentiation can be defined as the rate of change in function $f$ with respect to $x$ given an infinitely small change in $x$, where $x$ is an input to $f$.

$$
    \frac{df}{dx} = \lim \frac{f(x + \Delta x) - f(x)}{\Delta x}
$$

The above is almost never directly solved. Instead, a set of differential rules are used to differentiate:

* bring …
* Product Rule
* Chain Rule
* 

Key terminology:

* $d$ - Differential operator; to produce differentials
* $dy$ - Differential of $y$; small changes in $y$
* $dx$ - Differential of $x$; small changes in $x$
* $\frac{dy}{dx} - Derivative of $y$ with respect to $x$

 


!!! Tip

    d is known as the differential symbol and represents the variable being changed (numerator) or the variable that the change is with respect to (denominator)



### **Taylor Series**

### **Partial Derivatives**

## **Integration**

## **Differential Equation**

### **Ito’s Lemma**





