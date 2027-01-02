# **Black Scholes Model**

The Black Scholes Merton model is an option pricing model in **continuous time**. The name of the model is derived from the three individuals who helped develop it. The B/S model is rooted in **stochastic calculus**, but the majority of this section will avoid stochastic calculus to first build a strong understanding. The exact stochastic calculus treatment will be covered in the next section.

!!! Note

    The tree model will result in the B/S model as the number of periods and possible price movements increase to infinity.

The model assumes that asset prices follow a **Geometric Brownian Motion**, which can be expressed as the following:

$$
    S_{t} = S_{0} \cdot e^{\left(\mu - \frac{1}{2}\sigma^{2} \right)t + \sigma \cdot Z_{t}}
$$

$Z_{t}$ is known as a **Standard Brownian Motion** variable, which is the centerpiece of stochastic calculus. At this juncture it is sufficient to know that it is normally distributed;

$$
    Z_{t} \sim N(0, t)
$$

The other two parameters are straightforward:

* $\mu$ - Continuously compounded **expected** return on the stock (annualized)
* $\sigma$ - **Standard deviation** of the continously compounded rate of return (annualized)

## **Rate of Return Distribution**

Let $X$ be the random variable denoting the rate of return on the stock:

$$
\begin{aligned}
    S_{t} &= S_{0} \cdot e^{Xt} \\
    e^{Xt} &= \frac{S_{t}}{S_{0}} \\
    Xt
    &= \ln \frac{S_{t}}{S_{0}} \\
    &= \frac{1}{t} \ln \frac{S_{t}}{S_{0}} \\
    &= \frac{1}{t} \ln e^{\left(\mu - \frac{1}{2}\sigma^{2} \right)t + \sigma \cdot Z_{t}} \\
    &= \frac{1}{t} \left(\mu - \frac{1}{2}\sigma^{2} \right)t + \sigma \cdot   \\
    &= \mu - \frac{1}{2}\sigma^{2} + \frac{\sigma}{t} Z_{t}
\end{aligned}
$$

Since $Z_{t}$ is normal and linear combinations of normal variables are normal, $X$ is **normally distributed** as well:

$$
\begin{aligned}
    E(X)
    &= E \left(\mu - \frac{1}{2}\sigma^{2} + \frac{\sigma}{t} Z_{t} \right) \\
    &= \mu - \frac{1}{2}\sigma^{2} + \frac{\sigma}{t} E(Z_{t}) \\
    &= \mu - \frac{1}{2}\sigma^{2} + \frac{\sigma}{t} (0) \\
    &= \mu - \frac{1}{2}\sigma^{2} \\
    \\
    \text{Var}(X)
    &= \text{Var} \left(\mu - \frac{1}{2}\sigma^{2} + \frac{\sigma}{t} Z_{t} \right) \\
    &= \text{Var} \left(\mu - \frac{1}{2}\sigma^{2} \right) + \left(\frac{\sigma}{t} \right)^{2} + \text{Var}(Z_{t}) \\
    &= 0 + \frac{\sigma^{2}}{t^{2}} (t) \\
    &= \frac{\sigma^{2}}{t} \\
    \\
    \therefore X &\sim N \left(\mu - \frac{1}{2}\sigma^{2}, \frac{\sigma^{2}}{t} \right)
\end{aligned}
$$

## **Volatility Drag**

Notice that the definitions are worded in a specific manner, but is still prone to confusion:

$$
\begin{aligned}
    \mu &\ne E(X) \\
    \sigma &= \text{Var}(X)
\end{aligned}
$$

$\mu$ is the continuously compounded rate of return *implied* by the **Expected Stock Price**, while $E(X)$ is the **direct expectation** on the rate of return:

$$
\begin{aligned}
    E(S_{t})
    &= E \left [S_{0} \cdot e^{\left(\mu - \frac{1}{2}\sigma^{2} \right)t + \sigma \cdot Z_{t}} \right] \\
    &= S_{0} \cdot e^{\left(\mu - \frac{1}{2}\sigma^{2} \right)t} \cdot E(e^{\sigma \cdot Z_{t}}) \\
    &= S_{0} \cdot e^{\left(\mu - \frac{1}{2}\sigma^{2} \right)t} \cdot \underbrace{e^{\frac{1}{2}\sigma^{2}t}}_{\text{MGF}} \\
    &= S_{0} \cdot e^{\mu t}
\end{aligned}
$$

!!! Note

    In essence, the difference is due to different approaches to calculating return; neither are wrong but it is important to know the difference.

It can be shown via **Jensen's Inequality** for non-linear, concave functions that $E(X)$ will always be smaller.

$$
\begin{aligned}
    E[f(y)] &\lt f[E(y)] \\
    \\
    X &= \frac{1}{t} \ln \frac{S_{t}}{S_{0}} \\
    E(X) &=  \frac{1}{t} E \left(\ln \frac{S_{t}}{S_{0}} \right) \\
    \\
    \mu &= \frac{1}{t} \ln \frac{E(S_{t})}{S_{0}} \\
    \\
    f &= \ln (.) \\
    \therefore E(X) &\lt \mu \\
\end{aligned}
$$

!!! Note

    Another method to prove it using the fact that the Geometric Mean will **always be smaller** than the Arithmetic Mean:

    * $\mu$ - Arithmetic Mean of the returns
    * $E(X)$ - Geometric Mean of the returns

    $$
    \begin{aligned}
        \text{GM} &\lt \text{AM} \\
        e^{E(\ln y)} &\lt E(y) \\
        \\
        y &= \frac{S_{t}}{S_{0}} \\
        \\
        E(X) &= e^{E \left(\ln \frac{S_{t}}{S_{0}} \right)t} \\
        \mu &= E \left (\ln \frac{S_{t}}{S_{0}} \right)t \\
        \\
        \therefore \frac{E(X)}{t} &\lt \frac{\mu}{t} \\
        E(X) &\lt \mu
    \end{aligned}
    $$

The difference is often known as the **Volatility Drag**. It encapsulates the idea that losses are more damaging than gains when compounding, all else equal:

* Initial losses require larger gains to offset the impact
* Initial gains result in larger losses

$$
    \text{Volatility Drag} = \frac{1}{2} \sigma^{2}
$$

Another visualization is that:

* $\mu$ - Average return
* $E(x)$ - Typical return
* The average is higher than the typical due to the pull from extreme cases

<!-- From Math with Ming -->
![VOLATILITY_DRAG](Assets/7_BLACK_SCHOLES_MODEL.md/VOLATILITY_DRAG.png){.center}

## **Asset Price Distribution**

Given that the rate of return is normally distributed, the log of the asset price is normally distributed (linear combination). Thus, the underlying asset price can be said to be **lognormally distributed**:

$$
\begin{aligned}
    S_{t} &= S_{0} e^{Xt} \\
    \ln S_{t} &= \ln S_{0} + Xt \\
    \\
    E(\ln S_{t})
    &= \ln S_{0} + E(Xt) \\
    &= \ln S_{0} + (\mu - \frac{1}{2}\sigma^{2})t \\
    \\
    \text{Var}(\ln S_{t})
    &= t^{2} \text{Var}(X) \\
    &= t^{2} \cdot \frac{\sigma^{2}}{t} \\
    &= \sigma^{2} t \\
    \\
    \ln S_{t} &\sim N \left(\ln S_{0} + (\mu - \frac{1}{2}\sigma^{2})t, \sigma^{2} t \right) \\
    \therefore S_{t} \sim \text{Lognormal} 
\end{aligned}
$$

The direct lognormal distribution parameters are **MUCH more complicated** than using the normal distribution via the log. Thus, it is better to convert to the logged asset price before performing any calculations.

$$
\begin{aligned}
    E(S_{t}) &= S_{0} \cdot e^{\mu t} \\
    \\
    E(S_{t}^{2})
    &= E \left(S^{2}_{0} e^{2 \left [\left(\mu - \frac{1}{2}\sigma^{2} \right)t + \sigma Z_{t} \right]} \right) \\
    &= E \left(S^{2}_{0} e^{(2 \mu - \sigma^{2})t + 2 \sigma Z_{t}} \right) \\
    &= S^{2}_{0} e^{(2 \mu - \sigma^{2})t} \cdot E(e^{2 \sigma Z_{t}}) \\
    &= S^{2}_{0} e^{(2 \mu - \sigma^{2})t} \cdot \underbrace{e^{\frac{1}{2}t \cdot (2 \sigma Z_{t})^{2}}}_{\text{MGF}} \\
    &= S^{2}_{0} e^{(2 \mu - \sigma^{2})t} \cdot e^{2t \sigma^{2}} \\
    &= S^{2}_{0} \cdot e^{(2 \mu + \sigma^{2})t} \\
    \\
    \text{Var}(S_{t})
    &= E(S_{t}^{2}) - [E(S_{t})]^{2} \\
    &= S^{2}_{0} \cdot e^{(2 \mu + \sigma^{2})t} - S^{2}_{0} \cdot e^{2 \mu t} \\
    &= S^{2}_{0} \cdot e^{2 \mu t} \cdot e^{\sigma^{2}t} - S^{2}_{0} \cdot e^{2 \mu t} \\
    &= S^{2}_{0} \cdot e^{2 \mu t} (e^{\sigma^{2}t} - 1) \\
    \\
    \therefore S_{t} &\sim \text{LN} \left(S_{0} \cdot e^{\mu t}, S^{2}_{0} \cdot e^{2 \mu t} (e^{\sigma^{2}t} - 1) \right)
\end{aligned}
$$

Consider the probability of the asset price falling below the strike price at a given time:

$$
\begin{aligned}
    P(S_{t} \lt K)
    &= P(\ln S_{t} \lt \ln K) \\
    &= P(Z \lt \frac{\ln K - E(\ln S_{T})}{\sqrt{\text{Var}(\ln S_{T})}}) \\
    &= P(Z \lt \frac{\ln K - \ln S_{0} - (\mu - \frac{1}{2}\sigma^{2})t}{\sqrt{\sigma^{2} t}}) \\
    &= P(Z \lt \frac{\ln \frac{K}{S_{0}} - (\mu - \frac{1}{2}\sigma^{2})t}{\sigma \sqrt{t}}) \\
    &= P(Z \lt - \frac{\ln \frac{S_{0}}{K} + (\mu - \frac{1}{2}\sigma^{2})t}{\sigma \sqrt{t}}) \\
    &= \Phi(- \hat{d}_{2}) \\
    \\
    P(S_{t} \gt K)
    &= 1 -  P(S_{t} \lt K) \\
    &= \underbrace{1 -  \Phi(- \hat{d}_{2})}_{\text{Symmetrical about 0}} \\
    &= \Phi(\hat{d}_{2})
\end{aligned}
$$

We also define another similar quantity $\hat{d}_{1}$, with the key difference being the **sign inside** the return component:

$$
\begin{aligned}
    \hat{d}_{1}
    &= \frac{\ln \frac{S_{0}}{K} + (\mu + \frac{1}{2}\sigma^{2})t}{\sigma \sqrt{t}} \\
    &= \hat{d}_{2} + \sigma \sqrt{t}
\end{aligned}
$$

!!! Warning

    $\Phi(d_{1})$ and $\Phi(d_{2})$ are **NOT complements**:

    * $\Phi(d_{2})$ is the **probability** of the asset price being above the strike
    * $\Phi(d_{1})$ is the **Delta** of the option

## **Option Pricing**

The same RN valuation method from the tree model can be applied as well. However, several changes to the above results need to be made in the RN world:

* The $\boldsymbol{Q}$ is used to denote that the process is in a RN world
* All instances of $\mu$ are replaced with $r$
* Hat accent is removed, leaving just $d_{1}$ and $d_{2}$

$$
\begin{aligned}
    S^{\boldsymbol{Q}}_{t} &= S_{0} \cdot e^{\left(r - \frac{1}{2}\sigma^{2} \right)t + \sigma \cdot Z_{t}} \\
    \\
    P(S_{t}^{\boldsymbol{Q}} \lt K)
    &= \hat{\Phi}( - d_{2}) \\
    &= P(Z \lt - \frac{\ln \frac{S_{0}}{K} + (r - \frac{1}{2}\sigma^{2})t}{\sigma \sqrt{t}})
\end{aligned}
$$

Consider a European Call. Using the RN valuation method, its price can be expressed as:

$$
\begin{aligned}
    c_{0} &= e^{-rt} \cdot E^{\boldsymbol{Q}} [\max (S_{T} - K)] \\
    \\
    E^{\boldsymbol{Q}} [\max (S_{T} - K)]
    &= E^{\boldsymbol{Q}} [S_{T} - K | S_{T} \gt K] \cdot P^{\boldsymbol{Q}}(S_{T} \gt K)
    + \underbrace{E^{\boldsymbol{Q}} [0 | S_{T} \le K] \cdot P^{\boldsymbol{Q}}(S_{T} \le K)}_{0} \\
    &= (E^{\boldsymbol{Q}} [S_{T}| S_{T} \gt K] - K) \cdot P^{\boldsymbol{Q}}(S_{T} \gt K) \\
    &= E^{\boldsymbol{Q}} [S_{T}| S_{T} \gt K] \cdot P^{\boldsymbol{Q}}(S_{T} \gt K) - K \cdot P^{\boldsymbol{Q}}(S_{T} \gt K) \\
    &= E^{\boldsymbol{Q}} [S_{T}| S_{T} \gt K] \cdot \Phi (d_{2}) - K \cdot \Phi (d_{2})
\end{aligned}
$$

The formal proof for the conditional expectation is tedious and will be at the end of this subsection. Skipping to the final result:

$$
\begin{aligned}
    E^{\boldsymbol{Q}} [S_{T}| S_{T} \gt K]
    &= S_{0}e^{-rt} \cdot \frac{\Phi(d_{1})}{\Phi(d_{2})} \\
    \therefore c_{0}
    &= e^{-rt} [S_{0}e^{-rt} \cdot \Phi(d_{1}) -  K \cdot \Phi (d_{2})] \\
    &= S_{0} \Phi(d_{1}) - Ke^{-rt} \Phi (d_{2})
\end{aligned}
$$

Using put call parity, the price of an equivalent put can be easily derived:

$$
\begin{aligned}
    c_{0} - p_{0} &= S_{0} - Ke^{-rt} \\
    p_{0}
    &= c_{0} - S_{0} + Ke^{-rt} \\
    &= S_{0} \Phi (d_{1}) - Ke^{-rt} \Phi (d_{2}) - S_{0} + Ke^{-rt} \\
    &= S_{0} (\Phi (d_{1}) - 1) + Ke^{-rt} (1 - \Phi (d_{2})) \\
    &= S_{0} (-1) (1 - \Phi (d_{1})) + Ke^{-rt} (1 - \Phi (d_{2})) \\
    &= - S_{0} \Phi (-d_{1}) + Ke^{-rt} \Phi (-d_{2}) \\
    &= Ke^{-rt} \Phi (-d_{2}) - S_{0} \Phi (-d_{1})
\end{aligned}
$$

!!! Tip

    The major change is from Calls to Puts is that the **signs are flipped** - the two components flip signs and the two ds become negative.

The full proof of the conditional expectation is below:

$$
\begin{aligned}
    E^{\boldsymbol{Q}} [S_{T}| S_{T} \gt K]
    &= \frac{E^{\boldsymbol{Q}} [S_{T} \cdot 1_{S_{T} \gt K}]}{P^{\boldsymbol{Q}}(S_{T} \gt K)} \\
    &= \frac{E^{\boldsymbol{Q}} [S_{T} \cdot 1_{S_{T} \gt K}]}{\Phi (d_{2})} \\
    \\
    Z_{t} &= \sqrt{T} Z \\
    S_{T} &= S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t + \sigma \cdot \sqrt{T} z}
    \\
    E^{\boldsymbol{Q}} [S_{T} \cdot 1_{S_{T} \gt K}]
    &= \int^{\infty}_{-d_{2}} S_{T} \cdot \phi(Z) \\
    &= \int^{\infty}_{-d_{2}} S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t + \sigma \cdot \sqrt{T} z} \cdot \phi(Z) \\
    &= S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t} \int^{\inf}_{-d_{2}} e^{\sigma \sqrt{T} z} \cdot \phi(Z) \\
    \\
    \phi(Z)
    &= \frac{1}{\sqrt{2 \pi \sigma^{2}}} e^{-\frac{1}{2} \cdot \frac{(z - \mu)^{2}}{\sigma^{2}}} \\
    &= \frac{1}{\sqrt{2 \pi}} e^{-\frac{1}{2} \cdot z^{2}} \\
    \\
    \therefore E^{\boldsymbol{Q}} [S_{T} \cdot 1_{S_{T} \gt K}]
    &= S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t} \int^{\infty}_{-d_{2}} e^{\sigma \sqrt{T} z} \cdot \frac{1}{\sqrt{2 \pi}} e^{-\frac{1}{2} \cdot z^{2}} \\
    &= S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t} \int^{\infty}_{-d_{2}} \frac{1}{\sqrt{2 \pi}} e^{\sigma \sqrt{T} z - \frac{1}{2} \cdot z^{2}} \\
    \\
    \underbrace{\sigma \sqrt{T}}_{a} z - \frac{1}{2} \cdot z^{2}
    &= az - \frac{1}{2} z^{2} \\
    &= - \frac{1}{2} (z^{2} - 2az) \\
    &= - \frac{1}{2} (z^{2} - 2az + a^{2} - a^{2}) \\
    &= - \frac{1}{2} [(z - a)^{2} - a^{2}] \\
    &= - \frac{(z - a)^{2}}{2} + \frac{a^{2}}{2} \\ 
    \\
    \therefore E^{\boldsymbol{Q}} [S_{T} \cdot 1_{S_{T} \gt K}]
    &= S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t} \int^{\infty}_{-d_{2}} \frac{1}{\sqrt{2 \pi}} e^{ - \frac{(z - a)^{2}}{2} + \frac{a^{2}}{2}} \\
    &= S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t} e^{\frac{a^{2}}{2}} \int^{\infty}_{-d_{2}} \frac{1}{\sqrt{2 \pi}} e^{ - \frac{(z - a)^{2}}{2}} \\
    &= S_{0} \cdot e^{(r - \frac{1}{2}\sigma^{2})t} e^{\frac{1}{2} \sigma^{2} t} \int^{\infty}_{-d_{2}} \frac{1}{\sqrt{2 \pi}} e^{ - \frac{(z - a)^{2}}{2}} \\
    &= S_{0} \cdot e^{rt} \int^{\infty}_{-d_{2}} \frac{1}{\sqrt{2 \pi}} e^{ - \frac{(z - a)^{2}}{2}} \\
    &= S_{0} \cdot e^{rt} \Phi (-d_{2} - a) \\
    &= S_{0} \cdot e^{rt} \Phi (-d_{2} - \sigma \sqrt{T}) \\
    &= S_{0} \cdot e^{rt} \Phi (d_{2} + \sigma \sqrt{T}) \\
    &= S_{0} \cdot e^{rt} \Phi (d_{1}) \\
    \\
    \therefore E^{\boldsymbol{Q}} [S_{T}| S_{T} \gt K] &= S_{0} \cdot e^{rt} \frac{\Phi (d_{1})}{\Phi (d_{2})}
\end{aligned}
$$

!!! Note

    The limits of the integration are meant to represent $S_{T} \gt K$. As seen from previous results, in terms of the standard normal variable:

    $$
    \begin{aligned}
        P(S_{t} \gt K)
        &= \Phi(d_{2}) \\
        &= P(Z \lt d_{2}) \\
        &= P(Z \gt -d_{2})
    \end{aligned}
    $$

## **Key Assumptions & Limitations**

There are 10 key assumptions in the B/S model:

1. Asset **volatility is known and constant** throughout life of the option
2. Asset price **changes smoothly**; no large jumps in price
3. Asset pays **NO dividends** throughout life of the option
4. **Interest rate is known and constant** throughout the life of the option
5. **Traders** can borrow & lend **any amount** at the specified interest rate
6. Traders do **NOT have any restrictions on short selling**; can fully use all the proceeds and receive returns on them
7. Trades do **NOT incur any trading costs**
8. Trades do **NOT have any impact on taxes**
9. Option can ONLY be **exercised at expiration**; european
10. Option can NOT be prematurely terminated

Most of them are admittedly **unrealistic**, thus it is important to know the **implications on the model** if they are violated and how to account for them.

### **Asset Assumptions (3)**

### **Interest Assumptions (2)**

The model assumes **constant** interest rates over the life of the option. However, bond yields are typically **different across various maturities**, indicating **varying interest rates**:

* **Actual interest is higher** - Calls underpriced, puts overpriced
* **Actual interest is lower** - Calls overpriced, puts underpriced
* Intuition comes from the greek $\rho$
* Traders should **trade directly in fixed income securities** if they have a strong opinion on the interest rates

However, this can be controlled for by instead using the yield of **zero-coupon bond** with the **same maturity** as the option.

The model also assumes that traders can borrow and lend any amount at the specified rate. In reality, this is **not true**:

* ***Borrowing rates tend to be higher** than lending rates
* There are **margin requirements** for borrowing, which may limit the amount that can be borrowed

Borrowing in practice is thus much more difficult, which might lead to the following:

* **Demand for calls might increase**, driving up prices - Calls can be seen as a form of **leverage**; substitute for borrowing to buy a stock
* If rates are better, traders might use **synthetic bonds** based on **put call parity** to borrow over market yields

### **Trader Assumptions (3)**

The model assumes that there are no restrictions on short selling. In reality, there are many restrictions:

* Uptick Rule - 
* Collateral or Margin - Receiving little or no interest on the amount

The model can account for this by **including the cost of shorting** in the assumed interest rate, similar to the adjustment for forwards. The above rules also mainly apply to the underlying asset; shorting the option itself often has limited restrictions:

* Shorting calls can be seen as an **alternative to shorting the asset**; demand for short calls might increase, driving down call prices
* Conversely, strategies that involve lending the stock might be more attractive

### **Options Assumptions (2)**