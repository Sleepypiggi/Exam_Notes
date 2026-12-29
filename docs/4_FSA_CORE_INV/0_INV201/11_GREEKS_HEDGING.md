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

Key properties of Delta:

* Positive for calls, Negative for puts
* Magnitude **increases with moneyness** of the option:
  * **Deep OTM** - Exercise is **extremely unlikely**; small price increase **will not change outcome**; $\Delta \approx 0$
  * **Deep ITM** - Exercise is **extremely likely**; small price increase will have **direct impact on payoff**; $\Delta \approx 1$
  * Maximum magnitude of 1
* Magnitude **decreases with the time to expiry** of the option:
  * Longer maturity means more opportunities for prices to move
  * **ITM** - **Shorter maturity better**; already positive, lesser opportunity to swing to OTM is better
  * **OTM** - **Longer maturity better**; currently negative, more opportunity to swing to ITM is better

<!-- Obtained from Barchart -->
![DELTA_PUT_CALL](Assets/11_GREEKS_HEDGING.md/DELTA_PUT_CALL.png){.center}

!!! Tip

    A deep ITM option is akin to forward contract as exercising is almost guaranteed.

!!! Warning

    $\Delta$ **cannot be more than 1** as no rational actor will pay more than the potential increase in payoff. It is likely to be very much lower than 1, as the **increase in payoff is often not guaranteed**.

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

Key properties of Gamma:

* Always positive
* Magnitude dependent on the moneyness of the option:
  * **Deep OTM** - $\Delta \approx 0$; further increase will not change $\Delta$; $\Gamma \approx 0$
  * **Deep ITM** - $\Delta \approx 1$; further increase will not change $\Delta$; $\Gamma \approx 0$
  * Higher when asset is **underlying asset is ATM**; better able to take advantage of uncertainty (volatility)
* Higher for **shorter maturity** options - lesser chance to swing; any change in stock likely to be realized in the option

<!-- From tradingblock -->
![GAMMA_PUT_CALL](Assets/11_GREEKS_HEDGING.md/GAMMA_PUT_CALL.png){.center}

!!! Tip

    Can infer the size of gamma by comparing the tangents of the Delta graphs.

### **Theta**

**Theta** ($\Theta$) is the partial derivative of the option price with respect to the time to the **current time**. If the current time increases, then the **time to expiration decreases**; it is the **sensitivity to the age** of the option. Given a **small decrease in the time to maturity** $x$, the option price is expected to change by $\Theta \cdot x$.

Time appears in almost all components of the B/S model, hence $\Theta$ is the **most complicated greek**. Additionally, time in the B/S model is defined in the form of **years**. Thus, sensitivity to days or any other frequency will require **additional conversions**:

* Per calendar day - Divide by 365
* Per trading day - Divide by 252

$$
\begin{aligned}
    \theta_{c}
    &= \frac{\partial}{\partial t} \left[S_{0} e^{-q(T-t)} N(d_{1}) - Ke^{-r(T-t)} N(d_{2}) \right] \\
    &= q(T-t) S_{0} e^{-q(T-t)} N(d_{1}) + S_{0} e^{-q(T-t)} N'(d_{1}) \cdot \frac{\partial}{\partial t} d_{1} 
    - [r Ke^{-r(T-t)} N(d_{2}) + Ke^{-r(T-t)} N'(d_{2}) \cdot \frac{\partial}{\partial t} d_{2}] \\
    \\
    \frac{\partial}{\partial t} d_{1}
    &= \frac{\partial}{\partial t} (d_{2} + \sigma \sqrt{T-t}) \\
    &= \frac{\partial}{\partial t} d_{2} + \frac{\sigma}{\sqrt{T-t}} \cdot -1 \\
    &= \frac{\partial}{\partial t} d_{2} - \frac{\sigma}{\sqrt{T-t}} \\
    \\
    &= q(T-t) S_{0} e^{-q(T-t)} N(d_{1}) + S_{0} e^{-q(T-t)} N'(d_{1}) \cdot (\frac{\partial}{\partial t} d_{2} - \frac{\sigma}{\sqrt{T-t}})
    - r Ke^{-r(T-t)} N(d_{2}) -  Ke^{-r(T-t)} N'(d_{2}) \cdot \frac{\partial}{\partial t} d_{2} \\
    &= \frac{\partial}{\partial t} d_{2} \cdot \underbrace{[S_{0} e^{-q(T-t)} N'(d_{1}) - Ke^{-r(T-t)} N'(d_{2})]}_{0} 
    + q(T-t) S_{0} e^{-q(T-t)} N(d_{1})
    - S_{0} e^{-q(T-t)} N'(d_{1}) \frac{\sigma}{\sqrt{T-t}}
    - r Ke^{-r(T-t)} N(d_{2}) \\
    &= \underbrace{q(T-t) S_{0} e^{-q(T-t)} N(d_{1})}_{\text{Dividend impact}}
    - \underbrace{r Ke^{-r(T-t)} N(d_{2})}_{\text{Trade stock earlier}}
    - \underbrace{S_{0} e^{-q(T-t)} N'(d_{1}) \frac{\sigma}{\sqrt{T-t}}}_{\text{Less uncertainty}}
\end{aligned}
$$

!!! Warning

    The discounting exponents are actually all **positive** $t$, hence the derivatives dropped the negative:

    $$
    \begin{aligned}
        -r(T-t) &= -rT + rt
        -q(T-t) &= -qT + qt
    \end{aligned}
    $$

Using Put Call Parity, we can find the theta for an equivalent put:

$$
\begin{aligned}
    c_{t} - p{t} &= S_{t} e^{-q(T-t)} - Ke^{-r(T-t)} \\
    \theta_{c} - \theta_{p} &= q S_{t} e^{-q(T-t)} - r Ke^{-r(T-t)} \\
    \theta_{p} &= q S_{t} e^{-q(T-t)} - r Ke^{-r(T-t)} - \theta_{c}
\end{aligned}
$$

Key properties of Theta:

* No definite sign but *Tends* to be negative (Time Decay of options)
  * **Less uncertainty** - Negative impact for all options (**Time Decay**)
  * **Trade stock earlier** - Negative for calls (pay earlier); Positive for puts (receive money earlier)
  * **Dividends** - Positive for calls (receive dividends earlier); Negative for puts (lose dividends earlier)
  * Very *extreme cases* where the positive effects outweigh time decay
* Higher when asset is **underlying asset is ATM**; better able to take advantage of uncertainty

!!! Tip

    The positive theta cases can be determined intuitively by considering the effects.

### **Vega**

**Vega** ($\mathcal{V}$) is the partial derivative of the option price **with respect to volatility**. Given a small increase in volatility $x$, the option price is expected to increase by $\mathcal{V} \cdot x$.

!!! Warning

    In the B/S model, the volatility is technically assumed to be **constant** throughout the life of the option. Thus, it is counter-intuitive that to consider the partial derivative with respect to volatility. However, in reality, the volatility is variable, thus it is important to understand Vega.

$$
\begin{aligned}
    \mathcal{V}_{c}
    &= \frac{\partial f_{c}}{\partial \sigma} \\
    &= \frac{\partial}{\partial \sigma} \left[S_{0} e^{-q(T-t)} N(d_{1}) - Ke^{-r(T-t)} N(d_{2}) \right] \\
    &= S_{0} e^{-q(T-t)} \cdot N'(d_{1}) \cdot \frac{\partial}{\partial \sigma} d_{1}
        - Ke^{-r(T-t)} \cdot N'(d_{2}) \cdot \frac{\partial}{\partial \sigma} d_{2} \\
    \\
    \frac{\partial}{\partial \sigma} d_{1}
    &= \frac{\partial}{\partial \sigma} (d_{2} + \sigma \sqrt{T-t}) \\
    &= \frac{\partial}{\partial \sigma} d_{2} + \sqrt{T-t} \\
    \\
    \therefore \mathcal{V}_{c}
    &= S_{0} e^{-q(T-t)} \cdot N'(d_{1}) \cdot (\frac{\partial}{\partial \sigma} d_{2} + \sqrt{T-t})
    - Ke^{-r(T-t)} \cdot N'(d_{2}) \cdot \frac{\partial}{\partial \sigma} d_{2} \\
    &= S_{0} e^{-q(T-t)} \cdot N'(d_{1}) \sqrt{T-t}
    + \underbrace{\frac{\partial}{\partial \sigma} d_{2} [S_{0} e^{-q(T-t)} \cdot N'(d_{1}) - Ke^{-r(T-t)} \cdot N'(d_{2})]}_{0} \\
    &= S_{0} e^{-q(T-t)} \cdot N'(d_{1}) \sqrt{T-t}
\end{aligned}
$$

Using Put Call Parity, we can show that the Vega for both Calls and Puts are **identical**: 

$$
\begin{aligned}
    c_{t} - p{t} &= S_{t} e^{-q(T-t)} - Ke^{-r(T-t)} \\
    \mathcal{V}_{c} - \mathcal{V}_{p} &= 0 - 0 \\
    \mathcal{V}_{c} &= \mathcal{V}_{p}
\end{aligned}
$$

Key properties of Vega:

* Always **positive**
* Higher when asset is **underlying asset is ATM**; better able to take advantage of uncertainty (volatility)
* Higher when option has **longer time to maturity**; better able to take advantage of uncertainty (volatility) 

<!-- Obtained from Merilledge -->
![VEGA_PUT_CALL](Assets/11_GREEKS_HEDGING.md/VEGA_PUT_CALL.png){.center}

!!! Tip

    The whole point of an option is **take advantage of price movements** - upwards for calls, downwards for puts.
    
    All else equal, assets with higher volatility tend to lead to greater price movements, benefitting optionholders.

### **Rho**

**Rho** ($\rho$) is the partial derivative of the option price **with respect to interest rates**. Given a small increase in interest rates $r$, the option price is expected to increase by $\rho \cdot x$.

$$
\begin{aligned}
    \rho_{c}
    &= \frac{\partial f_{c}}{\partial r} \\
    &= \frac{\partial f_{c}}{\partial r} \left[S_{0} e^{-q(T-t)} N(d_{1}) - Ke^{-r(T-t)} N(d_{2}) \right] \\
    &= S_{0} e^{-q(T-t)} N'(d_{1}) \frac{\partial}{\partial r} d_{1}
    - \left[-r(T-t)Ke^{-r(T-t)} N(d_{2}) + Ke^{-r(T-t)} N'(d_{2}) \frac{\partial}{\partial r} d_{2} \right] \\
    \\
    \frac{\partial}{\partial r} d_{1}
    &= \frac{\partial}{\partial r} d_{2} - \sigma \sqrt{T-t} \\
    &= \frac{\partial}{\partial r} d_{2} \\
    \\
    &= S_{0} e^{-q(T-t)} N'(d_{1}) \frac{\partial}{\partial r} d_{2}
    - \left[-r(T-t)Ke^{-r(T-t)} N(d_{2}) + Ke^{-r(T-t)} N'(d_{2}) \frac{\partial}{\partial r} d_{2} \right] \\
    &= r(T-t) Ke^{-r(T-t)} N(d_{2})
    \underbrace{\frac{\partial}{\partial r} d_{2} (S_{0} e^{-q(T-t)} N'(d_{1}) - Ke^{-r(T-t)} N'(d_{2}))}_{0} \\
    &= r(T-t) Ke^{-r(T-t)} N(d_{2})
\end{aligned}
$$

Using Put Call Parity, we can find the Rho for an equivalent put. It is simply a **downshifted** call rho:

$$
\begin{aligned}
    c_{t} - p{t} &= S_{t} e^{-q(T-t)} - Ke^{-r(T-t)} \\
    \rho_{c} - \rho_{p} &= 0 - -r(T-t) \cdot Ke^{-r(T-t)} \\
    \rho_{c} - \rho_{p} &= r(T-t) \cdot Ke^{-r(T-t)} \\
    \rho_{p} &= \rho_{c} - r(T-t) \cdot Ke^{-r(T-t)}
\end{aligned}
$$

Key properties of Rho:

* **Positive for calls; Negative for puts** - Calls pay the PV strike, Puts receive PV strike; opposite relationship with discounting
* Magnitude **increases with moneyness** of the option (similar to Delta)
* Magnitude **increases with time to expiration** of the option (similar to Vega)

<!-- Obtained from Coaching Actuaries -->
![RHO_PUT_CALL](Assets/11_GREEKS_HEDGING.md/RHO_PUT_CALL.png){.center}

### **Comparison of Greeks**

<center>

|               |          **Delta**          | **Gamma** |      **Theta**       |   **Vega**   |           **Rho**           |
| :------------ | :-------------------------: | :-------: | :------------------: | :----------: | :-------------------------: |
| **Sign**      | Call positive, Put negative | Positive  | Tends to be negative |   Positive   | Call positive, Put negative |
| **Bounds**    |           $\pm 1$           |    NA     |          NA          |      NA      |             NA              |
| **Moneyness** |        Proportional         | ATM peak  |       ATM peak       |   ATM peak   |        Proportional         |
| **DTE**       |    Depends on moneyness     |  Inverse  |          NA          | Proportional |        Proportional         |

</center>

## **Hedging**

### **Delta Hedging**


1. Harvesting the Volatility Risk Premium (VRP)
Options are priced using implied volatility (IV). Historically, implied volatility tends to be higher than the realized volatility (RV) that actually occurs over the life of the contract because buyers are willing to pay a premium for protection. By selling the option and dynamically hedging away the directional price movements of the underlying asset, the seller locks in the spread between the high IV they sold and the lower RV they experience.
2. Collecting Time Decay (Theta)
Every option loses extrinsic value as it approaches expiration. By hedging out the directional risk (Delta), the option writer can sit back and collect daily Theta (time decay) without worrying about whether the underlying stock goes up or down, provided the stock does not make massive, sudden jumps.