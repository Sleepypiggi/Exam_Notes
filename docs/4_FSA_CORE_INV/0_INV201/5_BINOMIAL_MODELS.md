# **Tree Models: Binomial Model**

**Tree Models** are an option pricing model where the underlying asset price is modelled in **discrete time**. Over multiple periods, the asset price movement resembles a tree, hence the name. Although it is not representative of actual asset prices, it serves as a simple model to build key intuition around option pricing.

The most basic variation is known as the **Binomial Model**, where it is assumed that the asset price can only move in **two possible ways** each period (hence Binomial). For simplicity, we will first consider a **one-period** binomial model where there is only one future time $T$:

* **Up Node** - Changes by a factor of $u$
* **Down Node** - Changes by a factor of $d$

$$
\begin{aligned}
    S_{T,u} &= S_{0} \cdot u \\
    S_{T,d} &= S_{0} \cdot d \\
    \\
    \text{Payoff}_{T,u} &= f_{u} \\
    \text{Payoff}_{T,d} &= f_{d} \\
\end{aligned}
$$

<!-- Self Made -->
![ONE_PERIOD_BINOMIAL](Assets/5_BINOMIAL_MODELS.md/ONE_PERIOD_BINOMIAL.png){.center}

!!! Warning

    "Up" and "Down" refer to the tree diagram, NOT the stock price - both factors could result in the stock price increasing or decreasing.

## **One Period Model**

### **Replicating Portfolio Method**

It can be shown that it is possible to construct a portfolio of a **Stock and Bond that replicates the payoff** of an option. Thus, by the no-arbitrage principle, the two portfolios must cost the same. Consider a portfolio of $\Delta$ stock and $B$ bonds that will replicate the payoff at time $T$ **regardless of the price movement**:

* $\Delta$ - Number of units of underlying asset to buy
* $B$ - Amount of bonds to buy (Lend)

$$
\begin{aligned}
    \Delta \cdot S_{u} + B \cdot e^{rt} &= f_{u} \\
    \Delta \cdot S_{d} + B \cdot e^{rt} &= f_{d} \\
    \\
    \Delta \cdot S_{0} + B &= f_{0} &= \text{Option Price} 
\end{aligned}
$$

Solving the above simultaneous equations:

$$
\begin{aligned}
    \Delta \cdot S_{u} - \Delta \cdot S_{d} &= f_{u} - f_{d} \\
    \Delta (S_{u} - S_{d}) &= f_{u} - f_{d} \\
    \Delta &= \frac{f_{u} - f_{d}}{S_{u} - S_{d}} \\
    \Delta &= \frac{f_{u} - f_{d}}{S_{0} \cdot (u - d)} \\
    \Delta &= \frac{\text{Difference in Payoff}}{\text{Difference in Stock}} \\
    \\
    B \cdot e^{rt} &= f_{u} - \Delta \cdot S_{u} \\
    B \cdot e^{rt} &= f_{u} - \frac{f_{u} - f_{d}}{S_{0} \cdot (u - d)}  \cdot S_{0} \cdot u \\
    B \cdot e^{rt} &= f_{u} - \frac{u \cdot (f_{u} - f_{d})}{u - d} \\
    B \cdot e^{rt} &= \frac{f_{u} \cdot (u - d) - u \cdot (f_{u} - f_{d})}{u - d} \\
    B \cdot e^{rt} &= \frac{u f_{d} - d f_{u}}{u - d} \\
    B &= e^{-rt} \cdot \frac{u f_{d} - d f_{u}}{u - d}
\end{aligned}
$$

The solved parameters have the following properties:

* **Calls** - Long underlying stock ($\Delta \gt 0$) & Short bond ($B \lt 0$)
* **Puts** - Short underlying stock ($\Delta \lt 0$) & Long bond ($B \gt 0$)

!!! Note

    The above result is intuitive. Consider a call:

    * Receive stock price at time $T$ - Sell the long stock in open market
    * Pay strike at time $T$ - Pay back the bond

!!! Tip

    Using this replicating portfolio, it is possible to take advantage of any mispriced options by buying low and selling high, similar to before.

### **Risk Neutral Method**

Intuitively, the option price should be the **expected present value** of the payoffs of the option:

$$
    f_{0} = e^{-\delta t} \left[p \cdot f_{u} + (1 - p) \cdot f_{d} \right]
$$

However, the key challenge with this method is knowing the inputs:

* $\delta$ represents the **expected return** of the asset, which is **hard to observe** in reality
* $p$ represents the **probability** of the up node, which is also **hard to observe**

While keeping this in mind, consider the result from the replicating portfolio method:

$$
\begin{aligned}
    f_{0}
    &= \Delta \cdot S_{0} + B \\
    &= \frac{f_{u} - f_{d}}{S_{0} \cdot (u - d)} \cdot S_{0} + e^{-rt} \cdot \frac{u f_{d} - d f_{u}}{u - d} \\
    &= \frac{f_{u} - f_{d}}{u - d} + e^{-rt} \cdot \frac{u f_{d} - d f_{u}}{u - d} \\
    &=\frac{f_{u} - f_{d} + e^{-rt} \cdot u f_{d} - e^{-rt} \cdot d f_{u}}{u - d} \\
    &= \frac{f_{u} - e^{-rt} \cdot d f_{u}}{u - d} + \frac{e^{-rt} \cdot u f_{d} - f_{d}}{u - d} \\
    &= \frac{1 - e^{-rt} \cdot d}{u - d} \cdot f_{u} + \frac{e^{-rt} \cdot u - 1}{u - d} \cdot f_{d} \\
    &= e^{-rt} \cdot \left[\frac{e^{rt} - d}{u - d} \cdot f_{u} + \frac{u - e^{rt}}{u - d} \cdot f_{d}\right] \\
    \\
    p^{*} &= \frac{e^{rt} - d}{u - d} \\
    1 - p^{*}
    &= 1 - \frac{e^{rt} - d}{u - d} \\
    &= \frac{u - d - e^{rt} + d}{u - d}\\
    &= \frac{u - e^{rt}}{u - d} \\
    \\
    \therefore f_{0} &= e^{-rt} \left[p^{*} \cdot f_{u} + (1 - p^{*}) \cdot f_{d} \right]
\end{aligned}
$$

Notice that the result looks extremely similar to the EPV method. However, there are two key differences:

* The expression is discounted using the **risk free rate**, not the expected return
* The probability-like quantities are not probabilities of the price movement

This result can thus be intepreted as the EPV of the option in a **Risk Neutral World** (RN, opposed to Real World RW), where investors are neutral to risk and hence do not require any additional compensation for taking on risk; they are fine with **earning just the risk free rate**, hence all assets can be discounted using the RFR. The corresponding **probabilities of price movement** in THIS WORLD is $p^{*}$.

The key understanding is that regardless whether we are in the RW or RN World, the **replicating portfolio for the option is the same**, as it is independent of the risk preferences of investors. Thus, this means that the **option price in a RN world is the same as the option in the RW**. This allows us to price options in the RN world, which is **MUCH simpler** as both the discount rate and probabilities are known.

$$
    \text{Replicating Portfolio Price} = \text{RN Price} = \text{RW Price}
$$

!!! Tip

    To illustrate the point on expected returns, consider the expected return of the asset in the RN world - it is simply the beginning stock price accumulated at the risk free rate:

    $$
    \begin{aligned}
        E(S_{T})
        &= p^{*} \cdot S_{u} + (1 - p^{*}) \cdot S_{d} \\
        &= \frac{e^{rt} - d}{u - d} \cdot S_{0} \cdot u + \frac{u - e^{rt}}{u - d} \cdot S_{0} \cdot d \\
        &= S_{0} \cdot \left( \frac{ue^{rt} - ud + ud - de^{rt}}{u-d} \right) \\
        &= S_{0} \cdot \left( \frac{ue^{rt} - de^{rt}}{u-d} \right) \\
        &= S_{0} \cdot e^{rt} \left( \frac{u - d}{u - d} \right) \\
        &= S_{0} \cdot e^{rt}
    \end{aligned}
    $$

## **Two Period Model**

Consider a more complicated two period model instead, where the **up and down factors remain the same**:

<!-- Self Made -->
![TWO_PERIOD_BINOMIAL](Assets/5_BINOMIAL_MODELS.md/TWO_PERIOD_BINOMIAL.png){.center}

The key result here is that instead of 4 terminal nodes, there are only **three unique terminal nodes**, because the the middle nodes result in the **same value**. Generally speaking, the number of unique terminal nodes is $N+1$, where $N$ is the number of **future periods** being considered.

### **Replicating Portfolio Method**

The same approach from the one-period model can be used. However, it must now be done **recursively**:

* Find the valueS at time 1 that will result time 2 valueS
* Find the value at time 0 (price) that will result in the above time 1 valueS

!!! Warning

    It is NOT possible to directly solve for the replicating portfolio using the ending payoffs. It can only reliably be done one period at a time.

The mechanics of replacication as follows:

* Purchase replicating portfolio at time 0
* At time 1, the replicating portfolio **must be rebalanced** to match the required replicating portfolio at that time to ensure that the payoffs at time 2 are met
* The rebalancing process is **costless**, because the replicating portfolio was set to ensure that it will meet the required value based on the assume price movements

The above approach can be repeated for any number of periods and nodes, as long as the portfolio is **dynamically rebalanced** after each price movement to maintain the match. However, this process can quickly become very tedious, thus the RN valuation method is generally preferred once again.

!!! Tip

    If the goal is to only find the replicating portfolio, the RN method can be used to find the **option value at all future times** then only directly use the replicating portfolio method **only at the time required** to find the replicating portfolio.

### **Risk Neutral Method**

Unlike the replicating portfolio method, the RN method remains the same; the option price can be calculated as the EPV of the payoff:

$$
    f_{0} = e^{-rT} \cdot \text{E(Payoff)}
$$

Given that the up and down factors remain the same, the resulting **RN probabilities are the same** as well, allowing for the following practical tips:

* Probabilities can be quickly determined by treating the model as a **probability tree**
* Since prices decreaes from top to bottom, once one of the payoffs is 0, **all subsequent payoffs above or below must be 0 as well** given that prices are strictly decreasing from top to bottom
    * Calls - Check top to bottom
    * Puts - Check bottom to top

The above method can easily be extended for any number of periods & nodes with relative ease:

* Probabilities can be easily found using the **Binomial Distribution** with $p = p^{*}$
* Only need to calculate the payoff until a zero node is found and **drop all subsequent nodes** (as they are guaranteed 0), greatly simplifying the problem

!!! Warning

    The RN probability formula uses the **timespan of one period**.

!!! Warning

    Remember that the middle nodes have an **additional term** $\binom{n}{x}$!

## **American Options**

Since american options have the ability to be exercised early, there is no fixed time of payoff. Thus, it is **NOT possible** to use the RN valuation method.

It is necessary to recursively check each prior node on whether to **exercise the option or continue to hold it**, depending on which is more valuable:

* Market Price > Intrinsic Value - **Hold** option to next period
* Intrinsic Value > Market Price - **Exercise** immediately
* The value of the option at intermediate nodes is **dependent** on the above choice

$$
    \text{Intermediate Node} = \max(\text{Hold Value}, \text{Exercise Value})
$$

Using the above **CHOSEN** values at each node, the **replicating portfolio** method can be used to price the option.

!!! Warning

    It is necessary to check the time 0 node as well.

!!! Tip

    For American Calls on non-dividend paying assets, the usual RN valuation method can be used, since they will never be exercised early (functionally european).

## **Path Dependent Options**

Path-dependent options have the payoffs that are directly dependent on historical asset prices. For simplicity, it is assumed that all the path dependent options in this section are **European**. However, the principles can be extended to an American Option case.

### **Asian Options**

Asian Options use the **Average of the asset price** over the life of the option to replace **EITHER the Asset Price or Strike Price** in the payoff function.

!!! Warning

    Although the average asset price is used, the replacement target is BOTH the asset price or the strike price.

There are **four possible variants** of each type of Asian Option and their respective payoffs:

* **Arithmetic Average** - Replace Asset Price | Replace Strike Price
* **Geometric Average** - Replace Asset Price | Replace Strike Price

!!! Note

    For avoidance of doubt, the following average formulas are assumed:

    $$
    \begin{aligned}
        \text{AM} = \frac{1}{n} \cdot \Sigma S_{t} \\
        \text{GM} = (\Pi S_{t})^{\frac{1}{n}}
    \end{aligned}
    $$

    The average should **NOT include** the starting stock price.

!!! Warning

    If the question provides raw data, it is advised to use the **table function** to ensure all information is keyed in and correctly.

For multi-period models (EG. Two Period), each **non-extreme terminal node** has multiple **different paths** that result in the same terminal value:

* The total **number of paths** is equal to the binomial coefficient $\binom{n}{x}$
* Each path has a **different average and hence has a different payoff**
* The probability of each path should drop the binomial coefficient
* Usual RN valuation method can be used to determine the price

<!-- Self Made -->
![BINOMIAL_TREE_PATH_DEPENDENT](Assets/5_BINOMIAL_MODELS.md/BINOMIAL_TREE_PATH_DEPENDENT.png){.center}

### **Barrier Options**

Barrier Options’ status (Inforce or not) depend on the underlying asset price **crossing ($\ge$) a specified barrier**. The barrier only needs to be crossed ONCE for the status to change. Subsequent price reversal will not restore the barrier (permanently broken).

<center>

|               |                          **Up**                          |                         **Down**                         |
| :------------ | :------------------------------------------------------: | :------------------------------------------------------: |
| **Knock In**  |  Starts invalid & below barrier; cross to become valid   |  Starts invalid & above barrier; cross to become valid   |
| **Knock Out** | Starts valid & below barrier; if crossed becomes invalid | Starts valid & above barrier; if crossed becomes invalid |

</center>

Note there is **NO CHANGE to the payoff**; it is simply a regular european option that is conditional on certain events happening or not. Thus, it will always **cost less than an otherwise regular option**.

!!! Tip

    Barrier Options can thus be used to lower the costs of certain strategies in exchange for some additional risk.

!!! Note

    Given the **same barrier threshold**, a portfolio of a Knock In and Knock Out option will result in the **same payoff** of a regular option.

Similar to asian options, non-extreme terminal nodes need to be **split into their underlying paths** before going with the usual RN valuation method. Note that each split path has to be evaluated seperately on whether the barrier was crossed.

!!! Tip

    If the binomial tree is drawn to scale (relative price positions are correct), a line can be drawn to signify where the barrier sits to avoid confusion:

    <!-- Obtained from Coaching Actuaries -->
    ![BINOMIAL_BARRIER](Assets/5_BINOMIAL_MODELS.md/BINOMIAL_BARRIER.png){.center}

### **Lookback Options**

Lookback Options uses the **most favourable** underlying asset price over the life of the option to replace **either the Strike Price or Asset Price**. Option is said to “lookback in time” to choose the best possible price for the payoff.

!!! Warning

    Similar to asian options, although the most favourable asset price is used, the replacement target is BOTH the asset price or the strike price.

!!! Tip

    Most favourable is always determined from the **option holders perspective** (Long).

There are four possible variations, each with different results for the most favourable price:

<center>

| **Lookback Options** |                             **Fixed**                              |                                  **Floating**                                   |
| :------------------- | :----------------------------------------------------------------: | :-----------------------------------------------------------------------------: |
| **Call**             | Replace asset with highest price <br> $max(S_{\text{max}} - K, 0)$ | Replace Strike with lowest price <br> $max(S_{T} - S_{\text{min}}, S_{T} - K)$  |
| **Put**              | Replace asset with lowest price <br> $max(K - S_{\text{min}}, 0)$  | Replace Strike with highest price <br> $max(S_{\text{max}} - S_{T}, K - S_{T})$ |

</center>

Key points to note:
Note that there is **no guarantee** that most favorable asset price will be better than the strike:

* **Fixed Lookback** - Option might not be exercised; payoff still floored at 0
* **Floating Lookback** - Original strike might still be used; payoff will **always be positive** as both components use the same asset price

* Under a Fixed Lookback, there is **no guarantee** that the most favourable asset price will cross the strike. Thus, the option may not be exercised and hence the payoff still contains a flooring at 0
* Under a Floating Lookback, there is no guarantee that the most favourable asset 

!!! Tip

    The name of the options refer to the strike price:

    * Fixed (Strike) Lookback - Asset variable, strike fixed
    * Floating (Strike) Lookback - Asset fixed, Strike floating

Similar to asian options, non-extreme terminal nodes need to be **split into their underlying paths** before going with the usual RN valuation method. Note that each split path has to be evaluated seperately on the minimum or maximum values.

!!! Warning

    When using Put Call Parity, the Call and the Put must be using OPPOSITE lookback types:

    * Floating Call + Fixed Put - Minimum asset price used
    * Fixed Call + Floating Put - Maximum asset price used

    This is because the above combinations result in the **same lookback asset prices being used**; both min or both max. Only the above combinations will result in the payoff of the mispriced forward, allowing for put call parity to be used:

    |                        |  $S_{\text{min}} \lt K$  |          $S_{\text{min}} \gt K$          |
    | :--------------------- | :----------------------: | :--------------------------------------: |
    | **Long Floating Call** | $S_{T} - S_{\text{min}}$ | $max(S_{T} - S_{\text{min}}, S_{T} - K)$ |
    | **Short Fixed Put**    | $-(K - S_{\text{min}})$  |                    0                     |
    | **Net Portfolio**      |       $S_{T} - K$        |               $S_{T} - K$                |

    Note that since $S_{\text{min}} \gt K$, the the payoff for the floating call will always be $S_{T} - K$.
