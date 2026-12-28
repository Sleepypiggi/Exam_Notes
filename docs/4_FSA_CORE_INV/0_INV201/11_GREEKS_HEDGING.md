# **Greeks & Hedging**

The sensitivities of the B/S option price to its various inputs are known as the **Option Greeks**. They are the **partial derivatives** of the option price with respect to each input.

## **Greeks** 

### **Delta**

**Delta** ($\Delta$) is the partial derivative of the option price with respect to the **underlying asset price**. Given a small increase in the underlying asset price $x$, the option price should change by $\Delta \cdot x$.

$$
\begin{aligned}
    \Delta_{c}
    &= \frac{\partial c_{t}}{\partial S} \\
    &= \frac{\partial}{\partial S} \cdot [S_{t} N(d_{1}) - Ke^{-r(T-t)} N(d_{2})] \\
    &= N(d_{1}) + S_{t} \frac{\partial}{\partial S} N(d_{1}) - 0 + Ke^{-r(T-t)} \frac{\partial}{\partial S} N(d_{2}) \\
    \\
    \frac{\partial}{\partial S} N(d_{1}) &= N(d_{1}) \cdot \frac{\partial}{\partial S} d_{1} \\
    \frac{\partial}{\partial S} N(d_{2})
    &= N(d_{2}) \cdot \frac{\partial}{\partial S} d_{2} \\
    &= N(d_{2}) \cdot \frac{\partial}{\partial S} (d_{1} - \sigma \sqrt{t}) \\
    &= N(d_{2}) \cdot \frac{\partial}{\partial S} d_{1} \\
    \\
    \therefore \Delta_{t}
    &= N(d_{1}) + S_{t} N(d_{1}) \cdot \frac{\partial}{\partial S} d_{1} + Ke^{-r(T-t)} N(d_{2}) \cdot \frac{\partial}{\partial S} d_{1}
    &= N(d_{1}) + \frac{\partial}{\partial S} \underbrace{(S_{t} N(d_{1}) + Ke^{-r(T-t)} N(d_{2}))}_{0} \\
    &= N(d_{1})
\end{aligned}
$$

!!! Warning

    $d_{1}$ and $d_{2}$ contain the $S$, thus the chain and product rule need to be applied accordingly.

    The final result is coincidentally the same if we treated $d_{1}$ and $d_{2}$ to be independent of $S$, thus do NOT make this mistake.

Using Put Call Parity, the $\Delta$ for an otherwise equivalent put can be obtained:

* **Calls** - Positive Delta; higher stock = higher payoff = higher price (positive)
* **Puts** - Negative Delta; higher stock = lower payoff = lower price (negative)

$$
\begin{aligned}
    c_{t} - p{t} &= S_{t} - Ke^{-r(T-t)} \\
    \Delta_{c} - \Delta_{p} &= 1 - 0 \\
    \Delta_{p}
    &= 1 - \Delta_{c} \\
    &= 1 - N(d_{1}) \\
    &= N(-d_{1})
\end{aligned}
$$

The **size** of $\Delta$ depends on the current asset price:

* **Deep OTM** - Exercise is **extremely unlikely**; small price increase **will not change outcome**; $\Delta \approx 0$
* **Deep ITM** - Exercise is **extremely likely**; small price increase will have **direct impact on payoff**; $\Delta \approx 1$

<!-- Self Made -->

!!! Tip

    A deep ITM option is akin to forward contract as exercising is almost guaranteed.

!!! Warning

    $\Delta$ **cannot be more than 1** as no rational actor will pay more than the potential increase in payoff. It is likely to be very much lower than 1, as the **increase in payoff is often not guaranteed**.

The size of delta is **also impacted by the time to expiry**. The key idea is that longer time left means more price movements, which could change the current situation (from ITM to OTM vice-versa):

<center>

|        **In-the-Money**         |        **Out-the-Money**        |
| :-----------------------------: | :-----------------------------: |
|    More chance to expire OTM    |    More chance to expire ITM    |
| Less chance of realizing payoff | More chance of realizing payoff |
|   *Relatively* lower $\Delta$   |  *Relatively* higher $\Delta$   |

</center>

### **Gamma**

**Gamma** ($\Gamma$) is the partial derivative of the option **Delta** with respect to price; **second order** partial derivative of the option price with respect to asset price. Given a small increase in the underlying asset price $x$, the option Delta should change by $\Gamma \cdot x$.

$$
\begin{aligned}
    \Gamma_{c}
    &= \frac{\partial \Delta}{\Partial S} \Delta \\
    &= \frac{\partial \Delta}{\Partial S} N(d_{1}) \\
    &= N'(d_{1}) \cdot \frac{\partial \Delta}{\Partial S} d_{1} \\
    \\
    \frac{\partial \Delta}{\Partial S} d_{1} \\
    &= \frac{\partial \Delta}{\Partial S} \left(\frac{\ln S - \ln K + (r - \frac{1}{2} \sigma^{2})(T-t)}{\sigma \sqrt{T-t}} \right) \\
    &= \frac{\partial \Delta}{\Partial S} \frac{\ln S}{\sigma \sqrt{T}} \\
    &= \frac{1}{S \cdot \sigma \sqrt{T-t}} \\
    \\
    \therefore \frac{N'(d_{1})}{S \cdot \sigma \sqrt{T-t}}
\end{aligned}
$$

!!! Tip

    Recall that $N(d_{1})$ is the standard normal CDF, which is the **defininite integral** up to $d_{1}$. Thus, its derivative is simply the **standard normal PDF**:

    $$
        N'(d_{1}) = \frac{1}{\sqrt{2 \pi}} e^{- \frac{1}{2} d^{2}_{x}}
    $$

Using Put Call Parity, we can show that the Gamma for both Calls and Puts are identical: 

$$
\begin{aligned}
    c_{t} - p{t} &= S_{t} - Ke^{-r(T-t)} \\
    \Gamma_{c} - \Gamma_{p} &= 0 - 0 \\
    \Gamma_{c} &= \Gamma_{p}
\end{aligned}
$$

!!! Tip

    This result should be expected based on our Delta section, as the Deltas for calls and puts are just **parallel shifts** of one another - the shape is identical.

Similarly, the **size** of $\Gamma$ depends on the current asset price:

* **Deep OTM** - $\Delta \approx 0$; further increase will not change $\Delta$; $\Gamma \approx 0$
* **Deep ITM** - $\Delta \approx 1$; further increase will not change $\Delta$; $\Gamma \approx 0$
* Gamma is highest when the option is **ATM**

<!-- Self Made -->

### **Theta**

**Theta** ($\Theta$) is the partial derivative of the option price with respect to the time to the **current time**. If the current time increases, then the **time to expiration decreases**; it is the **sensitivity to the age** of the option. Given a **small decrease in the time to maturity** $x$, the option price is expected to change by $\Theta \cdot x$.

Time appears in almost all components of the B/S model, hence $\Theta$ is the **most complicated greek**. Additionally, time in the B/S model is defined in the form of **years**. Thus, sensitivity to days or any other frequency will require **additional conversions**:

* Per calendar day - Divide by 365
* Per trading day - Divide by 252

### **Vega**

**Vega** ($\mathcal{V}$) is the partial derivative of the option price **with respect to volatility**. Given a small increase in volatility $x$, the option price is expected to increase by $\mathcal{V} $

## **Rho**