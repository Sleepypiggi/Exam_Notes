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

The other key property of BMs is the **Martingale Property**. The key idea is that **best guess for the future value is simply the current value** of the process; there is **no predictable** upward or downward drift in the process.

Formally, there are three conditions required for a process to be a Martingale:

1. **Martingale Equality** - $E[W_{t} | \mathcal{F}_{t}] = W_{s}$
2. **Finite Mean** - $E(\abs(X)) < \infty$
3. **Adapted Process** - Current value of the process can be determined by available information at the time $\mathcal{F}_{t}$

In order to prove the martingale equality, it is important to understand the implications of being an adapted process. If $\mathcal{F}_{t}$ already has information about the process at the current time, then the current value has already been realized and hence the **expected value is simply the realized value**; it is "not random":

$$
    \text{Adapted Process} \implies E(W_{t} | \mathcal{F}_{t}) = W_{t}
$$

!!! Note

    Naturally, this means that if the time of the process is **less than or equal to the time of the filtration**, the expectation will also result in the **realized value**:

    $$
        s \lt t \implies E(W_{s} | \mathcal{F}_{t}) = W_{s}
    $$

!!! Note

    Another implication is that since the adapted realized variable is "not random", it can be **factorized out** of the expression:

    $$
        E(W_{s} \cdot W_{s+t} | \mathcal{F}_{s}) = W_{s} \cdot E( W_{s+t} | \mathcal{F}_{s})
    $$  

!!! Tip

    An older term for an "Adapted Process" is a **Non-Anticipating Process**; which is in reference to the fact that the process cannot use information beyond the current time (does not anticipate). 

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

!!! Tip

    The key intuition is that martingales is what allows options to be priced as the expected present value of the payoffs:

    $$
    \begin{aligned}
        \text{Option Price} &= \text{Replicating Portfolio Price} \\
        E(\text{Replicating Portfolio; Option Process}) &= \text{Payoff}
    \end{aligned}
    $$

### **Conditional Distribution**

Combining the information above, we can obtain a conditional distribution for the process:

$$
\begin{aligned}
    E(W_{t} | \mathcal{F}_{s}) &= W_{s} \\
    \\
    \text{Var}{W_{t} | \mathcal{F}_{s}}
    &= E(W^{2}_{t} | \mathcal{F}_{s}) - [E(W_{t} | \mathcal{F}_{s})]^{2} \\
    &= (W^{2}_{t} + t - s) - W^{2}_{t} \\
    &= t - s \\
    \\
    \therefore W_{t} | \mathcal{F}_{s} &\sim N(W_{s}, t - s)
\end{aligned}
$$

The proof for the squared BM can be found below:

$$
\begin{aligned}
    E(W^{2}_{t} | \mathcal{F}_{s})
    &= E(W^{2}_{t} | \mathcal{F}_{s}) \\
    &= E(((W_{t} - W_{s}) + W_{s})^{2} | \mathcal{F}_{s}) \\
    &= E((W_{t} - W_{s})^{2} | \mathcal{F}_{s}) + E(2W_{s} \cdot (W_{t} - W_{s}) | \mathcal{F}_{s}) + E(W^{2}_{s} | \mathcal{F}_{s}) \\
    &= \underbrace{E((W_{t} - W_{s})^{2})}_{\text{Strong Markov}} + \underbrace{2 \cdot W_{s} \cdot E(W_{t} - W_{s} | \mathcal{F}_{s})}_{\text{Adapted, Factorize}} + \underbrace{W^{2}_{s}}_{\text{Adapted, Constant}} \\
    &= E((W_{t} - W_{s})^{2}) + 2 \cdot W_{s} \cdot \underbrace{E(W_{t} - W_{s})}_{\text{Strong Markov}} + W^{2}_{s} \\
    &= E((W_{t} - W_{s})^{2}) + 2 \cdot W_{s} \cdot E(W_{t} - W_{s}) + W^{2}_{s} \\
    \\
    W_{t} - W_{s} &\sim N(0, t-s) \\
    \text{Var}(W_{t} - W_{s}) &= t - s \\
    E((W_{t} - W_{s})^{2}) - E((W_{t} - W_{s}))^{2} &= t - s \\
    E((W_{t} - W_{s})^{2}) - 0 &= t - s \\
    E((W_{t} - W_{s})^{2}) &= t - s \\
    \\
    \therefore E(W^{2}_{t} | \mathcal{F}_{s})
    &= E(W^{2}_{t}| \mathcal{F}_{s}) + t \\
    &= W^{2}_{s} - s + t
    &= \text{Martingale}
\end{aligned}
$$

!!! Note

    The above proof of expanding the square can be applied to any polynomial of BM. However, it is useful to know that both the second and third order BMs are martingales.

## **BM Variations**

The BM discussed is known as a **Standard Brownian Motion**; other types of BMs introduce in this section build upon them.

It is useful to introduce two generic concepts to describe brownian motions:

* **Drift Rate** - Mean of the increments per unit time
* **Variance Rate** - Variance of the increments per unit time

For a standard BM, the rates can be shown to be the following:

$$
\begin{aligned}
    \text{Drift Rate}
    &= \frac{E(W_{t} - W_{s})}{t-s} \\
    &= \frac{0}{t-s} \\
    &= 0 \\
    \\
    \text{Variance Rate}
    &= \frac{\text{Var}(W_{t} - W_{s})}{t} \\
    &= \frac{t-s}{t-s} \\
    &= 1
\end{aligned}
$$

!!! Warning

    The key is understanding that the quantities are expressed **per unit time**. The reason for defining these parameters this way is because the differential equations for BMs are typically defined **with respect to time**:

    $$
        \text{Change in Value} = \text{Change Per Unit Time} \cdot \text{Change in Time}
    $$

### **Arithmetic Brownian Motion**

Let ${A_{t}}_{t \gt 0}$ denote an **Arithmetic** Brownian Motion (ABM) process:

$$
    A_{t} = A_{0} + at + b \cdot W_{t}
$$

Consider the distribution of the increments:

$$
\begin{aligned}
    A_{t} - A_{s}
    &= A_{0} + at + b \cdot W_{t} - (A_{0} + as + b \cdot W_{s}) \\
    &= a(t-s) + b \cdot (W_{t} - W_{s}) \\
    \\
    E(A_{t} - A_{s})
    &= E[a(t-s) + b \cdot (W_{t} - W_{s})] \\
    &= a(t-s) + b \cdot (0) \\
    &= a(t-s) \\
    \\
    \text{Var}(A_{t} - A_{s})
    &= \text{Var}(a(t-s) + b \cdot (W_{t} - W_{s})) \\
    &= 0 + b^{2} \cdot \text{Var}(W_{t} - W_{s}) \\
    &= b^{2} (t - s) \\
    \\
    \therefore A_{t} - A_{s} &\sim N \left(a(t-s), b^{2} (t - s) \right)
\end{aligned}
$$

!!! Note

    ABMs are also normally distributed as they are linear combinations of the standard BMs, which are normally distributed.

Thus, the drift and variance rates are:

$$
\begin{aligned}
    \text{Drift Rate}
    &= \frac{E(A_{t} - A_{s})}{t} \\
    &= \frac{a(t-s)}{t-s} \\
    &= a \\
    \\
    \text{Variance Rate}
    &= \frac{\text{Var}(W_{t} - W_{s})}{t-s} \\
    &= \frac{b^{2} (t - s)}{t-s} \\
    &= b^{2}
\end{aligned}
$$

Since they are simply linear combinations of SBMs, they inherit many of the same properties as well. They key difference is that the process **does NOT need to start at 0!**

1. The process is **continuous** in time
2. Increments in the process are **stationary**
3. **Non-overlapping** increments are **independent of one another**

### **Geometric Brownian Motion**

Let ${G_{t}}_{t \gt 0}$ denote an **Geometric** Brownian Motion (GBM) process. It is the **exponent of an ABM** with 0 starting value:

$$
    G_{t} = e^{at + b W_{t}} 
$$

Given that we are dealing with exponents, the increments for GBMs are considered in the form of ratios rather than linearly:

$$
\begin{aligned}
    \frac{G_{t}}{G_{s}}
    &= \frac{e^{at + b W_{t}}}{e^{as + b W_{s}}} \\
    &= e^{a(t-s) + b(W_{t} - W_{s})}
\end{aligned}
$$

The ratio increment for a GBM is simply just the **exponent of the ABM linear increment** as well. Thus, the ratio increment is lognormally distributed:

$$
    \frac{G_{t}}{G_{s}} \sim \text{Lognormal} \left(a(t-s), b^{2} (t - s) \right)
$$

Since they exponentiated ABMs, they have similar properties. The key difference is that as exponents, their values are **strictly positive!**

1. The process is **continuous** in time
2. *Ratio* increments in the process are **stationary**
3. **Non-overlapping** *ratio* increments are **independent of one another**

This is why GBMs are often used to model asset prices, where the ratio increments are the **asset returns**. Having a stationary asset return means that regardless of the stock price, the return will have the **same distribution**, which makes them easy to model.

!!! Tip

    If we set $a = \mu - \frac{1}{2} \sigma^{2}$ and $b = \sigma$, then the GBM will take the form of the stock price process introduced in the B/S model:

    $$
        S_{t} = S_{0} \cdot e^{(\mu - \frac{1}{2} \sigma^{2})t + \sigma W_{t}}
    $$

### **Fractional Brownian Motion**

Let ${F_{t}}_{t \gt 0}$ denote an **Fractional** Brownian Motion (FBM) process. It is a generalization of a SBM that allows increments to be correlated on non-overlapping intervals.

TBC

## **Ito Calculus**

European Options only payoff at expiration, thus only the terminal asset price is required. Exotic options are path dependent, thus understanding how the asset prices changes over time is critical. This can be done by considering a **differential equation for asset prices**.

### **Stochastic Differential Equations**

**Stochastic Differential Equations** (SDEs) refer to differential equations with a **stochastic component**. For the purposes of this exam, we are interested in **Ito Proceses**, which have SDEs in the following form:

* $X_{t}$ - Ito Process (**function** of the standard BM)
* $a(X_{t}, t)$ - Drift term
* $b(X_{t}, t)$ - Diffusion term

$$
    X_{t} = a(X_{t}, t) dt + b(X_{t}, t) dW_{t}
$$

!!! Note

    The ABM and GBMs are examples of Ito Processes as they are transformations of the standard BM.

!!! Info

    Non-stochastic DEs are known as **Ordinary Differential Equations** (ODE).

Given a specified ito process $X_{t} = G(W_{t}, t)$, the SDE can be determined using the **Taylor Expansion**:

$$
\begin{aligned}
    dX_{t}
    &= dG(X_{t}, t) \\
    &= \frac{\partial G(W_{t}, t)}{\partial W_{t}} dW_{t} + \frac{\partial G(W_{t}, t)}{\partial t} dt
        + \frac{1}{2} \left[
            \frac{\partial^{2} G(W_{t}, t)}{\partial (W_{t})^{2}} (dW_{t})^{2}
            + 2 \frac{\partial G(W_{t}, t)}{\partial W_{t} dt} dW_{t} \cdot dt
            + \frac{\partial^{2} G(W_{t}, t)}{\partial (t)^{2}} \underbrace{(dt)^{2}}_{0} \right]
        + \dots
\end{aligned}
$$

Under regular calculus, the $(dx)^{2}$ is assumed to be small enough to approximate to 0, causing the second order terms and higher to be dropped. **Ito's Lemma** is the **chain rule of stochastic calculus** which allows the following simplification:

$$
\begin{aligned}
    (dW_{t})^{2} &= dt \\
    dW_{t} \cdot dt &= 0 \\
    \\
    \therefore dX_{t}
    &= dG(X_{t}, t) \\
    &= \frac{\partial G(W_{t}, t)}{\partial W_{t}} dW_{t} + \frac{\partial G(W_{t}, t)}{\partial t} dt + \frac{1}{2} \frac{\partial^{2} G(W_{t}, t)}{\partial (W_{t})^{2}} dt \\
    &= \frac{\partial G(W_{t}, t)}{\partial W_{t}} dW_{t} + \left(\frac{\partial G(W_{t}, t)}{\partial t} + \frac{1}{2} \frac{\partial^{2} G(W_{t}, t)}{\partial (W_{t})^{2}} \right) dt
\end{aligned}
$$

!!! Note

    The formal proof for the simplifications from ito's lemma is not required.

!!! Warning

    Mathematically speaking, a stochastic variable is **non-differentiable** as it is not smooth. Thus, the proper method to apply derive the SDE is to:

    1. Define an otherwise equivalent function $G(w, t)$, replacing the BM component with a non-random variable $w$
    2. Determine the deterministic partial derivatives based on $w$
    3. Use Ito's Lemma to form the SDE and evaluate at the point $w = W_{t}$

    $$
    \begin{aligned}
        \frac{\partial G(W_{t}, t)}{\partial W_{t}} \implies \text{Not OK} \\
        \frac{\partial G(w, t)}{\partial w} |_{w = W_{t}} \implies \text{OK}
    \end{aligned}
    $$

    Given that the exam is written, it is better to err on the safer side with regard to notation to ensure clarity and no unnecessary lost of points.

### **GBM SDE**

Recall that we modelled asset prices as a GBM process:

$$
    S_{t} = S_{0} \cdot e^{\left(\mu - \frac{1}{2} \sigma^{2} \right)t} + \sigma W_{t}
$$

Consider a function $G(x, t) = S_{0} \cdot e^{\left(\mu - \frac{1}{2} \sigma^{2} \right)t} + \sigma x$ such that $S_{t} = G(W_{t}, t)$. Its partial derivatives are:

$$
\begin{aligned}
    \frac{\partial G(x,t)}{\partial x} &= \sigma \cdot G(x, t) \\
    \frac{\partial G(x,t)}{\partial t} &= (\mu - \frac{1}{2} \sigma^{2}) \cdot G(x, t) \\
    \frac{\partial^{2} G(x,t)}{\partial x^{2}} &= \sigma^{2} \cdot G(x, t)
\end{aligned}
$$

!!! Tip

    The second derivative can be easily found by differentiating the first derivative again.

Using Ito's Lemma, replacing $x$ with $X_{t}$ and letting $X_{t} = W_{t}$, the SDE of the asset price (GBM) can be shown to be:

$$
\begin{aligned}
    dG(x,t)
    &= dS_{t} \\
    &= \frac{\partial G(W_{t}, t)}{\partial x} dW_{t} + \left(\frac{\partial G(W_{t}, t)}{\partial t} + \frac{1}{2} \frac{\partial^{2} G(W_{t}, t)}{\partial x^{2}} \right) dt \\
    &= \sigma \cdot G(W_{t}, t) dW_{t} + \left[(\mu - \frac{1}{2} \sigma^{2}) \cdot G(x, t) + \frac{1}{2} \sigma^{2} \cdot G(x, t) \right] dt \\
    &= \sigma \cdot G(W_{t}, t) dW_{t} + \mu \cdot G(x, t) dt \\
    &= \mu S_{t} dt + \sigma S_{t} dW_{t}
\end{aligned}
$$

### **ABM SDE**

Recall that we modelled asset returns as an ABM process:

$$
    \ln S_{t} = \ln S_{0} + (\mu - \frac{1}{2} \sigma^{2})t + \sigma W_{t}
$$

Consider a function $G(x, t) = \ln S_{0} + (\mu - \frac{1}{2} \sigma^{2})t + \sigma x$ such that $\ln S_{t} = G(W_{t}, t)$. Its partial derivatives are:

$$
\begin{aligned}
    \frac{\partial G(x,t)}{\partial x} &= \sigma \\
    \frac{\partial G(x,t)}{\partial t} &= (\mu - \frac{1}{2} \sigma^{2}) \\
    \frac{\partial^{2} G(x,t)}{\partial x^{2}} &= 0
\end{aligned}
$$

Using Ito's Lemma, replacing $x$ with $X_{t}$ and letting $X_{t} = W_{t}$, the SDE of the asset return (ABM) can be shown to be:

$$
\begin{aligned}
    dG(x,t)
    &= d \ln S_{t} \\
    &= \frac{\partial G(W_{t}, t)}{\partial x} dW_{t} + \left(\frac{\partial G(W_{t}, t)}{\partial t} + \frac{1}{2} \frac{\partial^{2} G(W_{t}, t)}{\partial x^{2}} \right) dt \\
    &= \sigma dW_{t} + \left[(\mu - \frac{1}{2} \sigma^{2}) + 0 \right] dt \\
    &= \sigma dW_{t} + (\mu - \frac{1}{2} \sigma^{2}) dt \\
    &= (\mu - \frac{1}{2} \sigma^{2}) dt + \sigma dW_{t}
\end{aligned}
$$

### **ABM SDE (Alternative)**

Another method to approach the ABM SDE is using the **already proven GBM SDE**. The key difference is that the GBM $S_{t}$ is treated as the **underlying stochastic process**, rather than the SBM $W_{t}$.

Consider a function $G(x, t) = \ln x$ such that $\ln S_{t} = G(S_{t}, t)$. Its partial derivatives are:

$$
\begin{aligned}
    \frac{\partial G(x,t)}{\partial x} &= \frac{1}{x} \\
    \frac{\partial G(x,t)}{\partial t} &= 0 \\
    \frac{\partial^{2} G(x,t)}{\partial x^{2}} &= - \frac{1}{x^{2}}
\end{aligned}
$$

!!! Warning

    The relationship between the ABM and GBM does not involve $t$, hence the defined function and hence partial derivative is 0.

Using Ito's Lemma, replacing $x$ with $X_{t}$ and letting $X_{t} = S_{t}$, the SDE of the asset return (ABM) can be shown to be:

$$
\begin{aligned}
    dG(x,t)
    &= d \ln S_{t} \\
    &= \frac{\partial G(S_{t}, t)}{\partial S_{t}} dS_{t} + \frac{\partial G(S_{t}, t)}{\partial t} dt + \frac{1}{2} \frac{\partial^{2} G(S_{t}, t)}{\partial (S_{t})^{2}} (dS_{t})^{2} \\
    &= \frac{1}{S_{t}} dS_{t} + 0 dt - \frac{1}{2} \frac{1}{S^{2}_{t}} (dS_{t})^{2} \\
    &= \frac{1}{S_{t}} (\mu S_{t} dt + \sigma S_{t} dW_{t}) - \frac{1}{2} \frac{1}{S^{2}_{t}} (\sigma^{2} S^{2}_{t} dt) \\
    &= (\mu + \sigma dW_{t}) - \frac{1}{2} \sigma^{2} dt \\
    &= (\mu - \frac{1}{2} \sigma^{2}) dt + \sigma dW_{t}
\end{aligned}
$$

Sine the underlying stochastic process is the asset price process (which itself has an underlying SBM process), there are few changes to be aware of:

* The taylor expansion is **with respect the the asset process** $S_{t}$
* $dS_{t}$ is **already known** and hence is just substituted in
* $(dS_{t})^{2}$ does NOT simplify to $dt$; ito's lemma happens **inside of** it (still relevant):

$$
\begin{aligned}
    (dS_{t})^{2}
    &= (\mu S_{t} dt + \sigma S_{t} dW_{t})^{2} \\
    &= (\mu S_{t} dt)^{2} + 2 (\mu S_{t} dt) (\sigma S_{t} dW_{t}) + (\sigma S_{t} dW_{t})^{2} \\
    &= 0 + 0 + \underbrace{\sigma^{2} S^{2}_{t} dt}_{\text{Ito's Lemma}} \\
    &= \sigma^{2} S^{2}_{t} dt
\end{aligned}
$$

## **Ito Integrals**

Consider the reverse. Given the SDE, solve for the underlying process via integration. However, there is a unique integral with respect to the SBM that needs to be handled, known as an **Ito Integral**:

$$
\begin{aligned}
    d \ln S_{t} &= (\mu - \frac{1}{2} \sigma^{2}) dt + \sigma dW_{t} \\
    \ln S_{t} - \ln S_{0} &= \int^{t}_{0} (\mu - \frac{1}{2} \sigma^{2}) d \tau + \int^{t}_{0} \sigma dW_{\tau} \\
\end{aligned}
$$

More generally, they can be expressed as the following, where $\theta_{t}$ is an **adapted process**:

$$
    \text{Ito Integral} = \int^{T}_{0} \theta_{t} dW_{t}
$$

From first principles, integration is the **limit of the riemman sum** of rectangles under a curve. Since $\theta_{t}$ is adapted, the **left riemman sum** must be used:

$$
    \int^{T}_{0} \theta_{t} dW_{t} = \lim_{n \to \infty} \Sigma \theta_{t_{i}} \cdot (W_{t_{i+1}} - W_{t_{i}})
$$

However, since the components are stochastic, the ito integral is also stochastic and has no closed form. Thus, we consider its distribution instead. Focusing on the mean and variance:

$$
\begin{aligned}
    E \left[ \int^{T}_{0} \theta_{t} dW_{t} \right]
    &= E \left[\lim_{n \to \infty} \Sigma \theta_{t_{i}} \cdot (W_{t_{i+1}} - W_{t_{i}}) \right] \\
    &= \lim_{n \to \infty} \Sigma \theta_{t_{i}} E \left [W_{t_{i+1}} - W_{t_{i}} \right] \\
    &= \lim_{n \to \infty} \Sigma \theta_{t_{i}} (0) \\
    &= 0 \implies \text{Martingale} \\
    \\
    \text{Var} \left[ \int^{T}_{0} \theta_{t} dW_{t} \right]
    &= E \left[\int^{T}_{0} \theta_{t} dW_{t} \right]^{2} - \left(E \left[\int^{T}_{0} \theta_{t} dW_{t} \right] \right)^{2} \\
    &= E \left[\int^{T}_{0} \theta_{t} dW_{t} \right]^{2} - 0 \\
    &= E \left[\int^{T}_{0} \left (\theta_{t} dW_{t} \right)^{2} \right] \implies \text{Ito Isometry} \\
    &= \int^{T}_{0} E \left (\theta_{t} \right)^{2} dt
\end{aligned}
$$

The result of the variance is known as **Ito's Isometry**. Formally, it refers to a preservation of distance between the variables. In this context, it allows the transformations applied on the entire integral to be "brought inside" the integral. Using this, we can solve for the **covariance** as well

$$
\begin{aligned}
    \text{Cov \left[\int^{T}_{0} \theta_{t} dW_{t} \int^{T}_{0} \phi_{t} dW_{t} \right]}
    &= E \left[\int^{T}_{0} \theta_{t} dW_{t} \int^{T}_{0} \phi_{t} dW_{t} \right] - E \left(\int^{T}_{0} \theta_{t} dW_{t} \right) E \left(\int^{T}_{0} \phi_{t} dW_{t} \right) \\
    &= E \left[\int^{T}_{0} \theta_{t} dW_{t} \int^{T}_{0} \phi_{t} dW_{t} \right] - 0 \cdot 0 \\
    &= E \left[\int^{T}_{0} \theta_{t} \phi_{t} dt \right]
\end{aligned}
$$

!!! Warning

    If $\theta_{t_{i}}$ is stochastic as well, then the integral has a very **complex probability distribution** (unknown x normal). However, if it is **deterministic but not constant**, then the integral has a **normal distribution**, since the increments are normally distributed; sum of normal is also normal.

If $\theta_{t}$ is a **constant** instead, it can be factorized out of the summation. The resulting summation is a **telescoping sum**, allowing it to be further simplified into a **deterministic expression**:

$$
\begin{aligned}
    \int^{T}_{0} \theta_{t} dW_{t}
    &= \lim_{n \to \infty} \Sigma \theta \cdot (W_{t_{i+1}} - W_{t_{i}}) \\
    &= \lim_{n \to \infty} \theta \Sigma (W_{t_{i+1}} - W_{t_{i}}) \\
    &= \theta (W_{t} - W_{0}) \\
    &= \theta \cdot W_{t}
\end{aligned}
$$
    
!!! Note
    
A telescoping sum refers to a situation where neighbouring terms cancel each other, allowing the summation to collapse like a foldable telescope, leaving only the first and last terms.

Consider the distribution of the most common ito integral **of the brownian motion itself** - $\left (\int^{T}_{0} W_{s} dW_{s} \right)$:

$$
\begin{aligned}
    E \left [\int^{T}_{0} W_{s} dW_{s} \right] &= 0 \\
    \\
    \text{Var} \left [\int^{T}_{0} W_{s} dW_{s} \right]
    &= E \left [\int^{T}_{0} E(W_{s}) ds \right] \\
    &= E \left [\int^{T}_{0} s ds \right] \\
    &= [\frac{1}{2} t^{2}]^{T}_{0} \\
    &= \frac{1}{2} \cdot t^{2}
\end{aligned}
$$

!!! Tip

    Brownian motion can be understood to be a scaled standard normal via normalization. Hence, the squared standard normal can be shown to be a **scaled Chi-Squared distribution**:

    $$
    \begin{aligned}
        Z &= \frac{W_{t} - E(W_{t})}{\sqrt{\text{Var}(W_{t})}} \\
        Z &= \frac{W_{t} - 0}{\sqrt{t}} \\
        W_{t} &= \sqrt{t} \cdot Z \\
        \\
        \therefore W^{2}_{t}
        &= t \cdot Z^{2} \\
        &= t \cdot \chi^{2} \\
        \\
        \therefore W^{2}_{t}
        &\sim t \cdot \text{Chi}(1, 2t) \\
        &\sim \text{Chi}(t, 2t^{2}) \\
    \end{aligned}
    $$

## **Practical Applications of Ito's Lemma**

