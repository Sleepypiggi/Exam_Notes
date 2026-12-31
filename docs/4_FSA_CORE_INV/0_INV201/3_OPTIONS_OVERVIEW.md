# **Options Overview**

## **Introduction**

Contract that gives its holder the **right** (not obligation) to **buy or sell** a specified underlying asset at a **fixed price** (known as the **Strike Price**):

* **Call Option** ("Call") - Right to purchase at the Strike Price
* **Put Option** ("Put") - Right to sell at the Strike Price

The counterparty who has has an **obligation** sell or buy at the strike price is known as the **Option Writer**. They MUST fulfil the trade should the **Option Holder** exercise their right to do so:

* **Option Holder** - Long Position
* **Option Writer** - Short Position

An option contract is only in force for limited time (ranging from days to years); the ending date is known as the **Expiration Date**. However, exercising the option can only be done at specific times, depending on the **type of option**:

* **European Option** - Exercise ONLY on the Expiration date (Default)
* **American Option** - Exercise ANYTIME while it is in force
* **Bermudean Option** - Exercise only during specified time periods
* The name of the different type options has nothing to do with where the options are available to be traded; the naming is largely due to historical reasons

!!! Tip

    An easy way to remember the different option types:

    * "E" for European for Expiration
    * "A" for American for Anytime
    * "B" for Bermudean for Between (European and American)

!!! Note

    The maturity for shorter term options is often expressed in terms of **Days to Expiration** (DTE). For instance, a call expiring in 90 days is known as a 90 DTE Call.

The key to understanding options is that the option holder will **only exercise their right when it is favourable for them** to do so:

* Market Price **more Favourable** - Do not exercise option; trade at market price
* Market Price **equally Favourable** - Do not exercise the option; trade at market price (same as strike price)
* Market Price **less Favourable** - Exercise option to trade at Strike Price
* Owning an option guarantees that the trade will be executed at the **Strike Price OR BETTER**; the strike price will form the **least favourable** in the transaction
  
!!! Warning

    Options will not be exercised when the Market and Strike prices are the same; it does not make sense to go through additional steps for no benefit.

!!! Warning

    "Least Favourable" is chosen over "Minimum" or "Maximum" because it does not imply any directionality; the favourable direction depends on the type of option:

    * Call - Buy - Lower prices more favourable
    * Put - Sell - Higher prices more favourable

Options will never harm the option holder and will never benefit the option writer. Thus, there must be a **price** to the option, known as the **Option Premium**. It is paid to the option writer at the **beginning of the contract** to **compensate them for taking on the risk** that the option will be exercised to their detriment. 

## **Moneyness**

The **Intrinsic Value** is the cashflow to the *option holder* if they must decide on exercising the option **immediately**:

<center>

|               **Call Option**               |               **Put Option**                |
| :-----------------------------------------: | :-----------------------------------------: |
|       Exercise only if $S_{T} \gt K$        |       Exercise only if $S_{T} \lt K$        |
| Buy at strike and sell in market for higher | Buy in market and sell at strike for higher |
|    $max(0, S_{t} - K) = (S_{t} - K)_{+}$    |    $max(0, K - S_{t})= (K - S_{t})_{+}$     |

</center>

$$
\begin{aligned}
    \text{Call Intrinsic Value}
    &= \begin{cases} 
        0, & S_{t} \le K \\
        S_{t} - K, & S_{t} \gt K
    \end{cases} \\
    \\
    \text{Put Intrinsic Value}
    &= \begin{cases} 
        K - S_{t}, & S_{t} \lt K \\
        0, & S_{t} \ge K
    \end{cases}
\end{aligned}
$$

!!! Warning

    The Intrinsic Value for a European and Bermudean option is often just a **theoretical quantity**, as it may not be possible for the options to be exercised immediately in practice. 

Moneyness is a quick indication of the intrinsic value:

* **In the Money** (ITM) - Strictly positive intrinsic value
* **At the Money** (ATM) - Strictly 0 intrinsic value
* **Out the Money** (ITM) - Strictly positive intrinsic value

<center>

| **Moneyness** |   **Calls**   |   **Puts**    |
| :-----------: | :-----------: | :-----------: |
|      ITM      | $S_{t} \gt K$ | $S_{t} \lt K$ |
|      ATM      |  $S_{t} = K$  |  $S_{t} = K$  |
|      OTM      | $S_{t} \lt K$ | $S_{t} \gt K$ |

</center>

The Payoff of an option is the cashflow at the **time of exercise**. Unlike intrinsic value, it considers BOTH the option holder (long) and option writer's (short) perspective:

* **Long Payoff** - Same as intrinsic value 
* **Short Payoff** - **Opposite** of long payoff (zero sum game)

<center>

| **Position** |      **Calls**      |      **Puts**       |
| :----------- | :-----------------: | :-----------------: |
| Long         | $max(0, S_{T} - K)$ | $max(0, K - S_{T})$ |
| Short        | $min(0, K - S_{T})$ | $min(0, S_{T} - K)$ |

</center>

!!! Tip

    Recall the identity:

    $$
        \max(x) = \min(-x)
    $$

!!! Warning

    Since we assume we are working with European options by default, exercising the option can only occur at the expiration of the option. Thus, notice the subscript change from current time $t$ to expiration time $T$.

The above concepts can be easily visualized in a **Payoff Diagram**:

<!-- Self Made -->
![OPTION_DIAGRAM](Assets/3_OPTIONS_OVERVIEW.md/OPTION_DIAGRAM.png){.center}

A key result here is that long Calls have **unlimited upside** (asset price could go to infinity) while puts have **limited upside** (asset can at most become 0). The corresponding short positions have the **opposite result**.

## **Put Call Parity**

Put Call Parity is a known relationship where for an **otherwise identical** (same parameters) call and put:


$$
    \text{Long Call} + \text{Short Put} = \text{Long Forward} \\
$$

<center>

| Portfolio         | $S_{T} \lt K$ | $S_{T} = K$ | $S_{T} \gt K$ |
| :---------------- | :-----------: | :---------: | :-----------: |
| **Long Call**     |       0       |      0      |  $S_{t} - K$  |
| **Short Put**     |  $S_{t} - K$  |      0      |       0       |
| **Net Postition** |  $S_{t} - K$  | $S_{T}-K=0$ |  $S_{t} - K$  |

</center>

!!! Warning

    Put Call Parity only holds for **European Options**.

By the no arbitrage principle, the two must have the **same starting cashflow**. The starting cashflow of the forward can be replicated using a Cash and Carry strategy, borrowing money to purchase a stock:

$$
\begin{aligned}
    c_{0} - p_{0} &= S_{0} - Ke^{-rt} \\
    c_{0} - p_{0} &= e^{-rt} \cdot (S_{0} \cdot e^{rt} - K) \\
    c_{0} - p_{0} &= e^{-rt} \cdot (F_{0} \cdot e^{rt} - K)
\end{aligned}
$$

!!! Tip

    The above equation is from a **cost perspective**:

    * Positive - Long
    * Negative - Short

The parity equation is meant to be used with **non-dividend paying assets**. However, if the underlying asset pays dividends, it can be converted to a non-dividend equivalent by adjusting out the **dividends payable during the life of the option**:

$$
\begin{aligned}
    S_{0, \text{No Dividend}} &= S_{0, \text{Dividend}} - \text{PV(Dividend)} \\
    S_{0, \text{No Dividend}} &= S_{0, \text{Dividend}} \cdot e^{-qt}
\end{aligned}
$$

!!! Tip

    This also means that **at expiration**, the dividend and non-dividend equivalent **price are the same**, as there are no more dividends payable during the option period and hence nothing to adjust out.

!!! Warning

    Only dividends paid **DURING** the life of the option should be considered. Questions may intentionally provide more information to mislead under time pressure. 

Difference for american options
Inequality

Niche application for company equity structure

## **Price Bounds**

Call Price Bounds:

* **Lower Bound** $(0)$ - Option can **never hurt** the holder; should be non-negative
* **Lower Bound** $(S_{0} - Ke^{-rt})$ - From **put call parity**, since put price is also non-negative
* **Upper Bound** $(C_{0})$ - American option is **more flexible**; can never be cheaper
* **Upper Bound** $(S_{0})$ - Maximum profit is $S_{T}$ at expiration, cannot cost more than this on PV basis (current stock price)

$$
    0 \le S_{0} - Ke^{-rt} \le c_{0} \le S_{0}
$$

!!! Note

    The lower bounds can be streamlined to $(S_{0} - Ke^{-rt})_{+}$:

    $$
        (S_{0} - Ke^{-rt})_{+} \le c_{0} \le C_{0} \le S_{0}
    $$

!!! Tip

    The upper bound can be proven using a no-arbitrage argument. Consider the following portfolio:

    * Long Stock
    * Short Call

    Since the payoff of this portfolio is strictly positive, the starting cashflow must be negative. This is true for any time before expiration $t$, thus **also applies to american options**.

    <center>

    |                   |   **Time 0**    | **Time T**  |
    | :---------------- | :-------------: | :---------: |
    | **Long Stock**    |    $-S_{0}$     |   $S_{T}$   |
    | **Short Call**    |     $c_{0}$     | $K - S_{T}$ |
    | **Net Portfolio** | $c_{0} - s_{0}$ |     $K$     |

    </center>

    $$
    \begin{aligned}
        K \gt 0 \implies c_{0} - s_{0} \lt 0 \\
        \therefore c_{0} \lt s_{0}
    \end{aligned}
    $$

Put Price Bounds:

* **Lower Bound** $(0)$ - Option can **never hurt** the holder; should be non-negative
* **Lower Bound** $(Ke^{-rt} - S_{0})$ - From **put call parity**, since call price is also non-negative
* **Upper Bound** $(Ke^{-rt})$ - Maximum profit is $K$ at expiration, cannot cost more than this on PV basis

$$
    0 \le Ke^{-rt} - S_{0} \lt p_{0} \lt Ke^{-rt}
$$

!!! Note

    The lower bounds can be streamlined to $(Ke^{-rt} - S_{0})_{+}$:

    $$
        (Ke^{-rt} - S_{0})_{+} \le p_{0} \le S_{0}
    $$

!!! Tip

    The upper bound can be proven using a no-arbitrage argument. Consider the following portfolio:

    * Long Bond
    * Short Put

    Since the payoff of this portfolio is strictly positive, the starting cashflow must be negative. This is true for any time before expiration $t$, thus **also applies to american options**.

    <center>

    |                   |     **Time 0**     | **Time T**  |
    | :---------------- | :----------------: | :---------: |
    | **Long Bond**     |    $-Ke^{-rt}$     |     $K$     |
    | **Short Put**     |      $p_{0}$       | $S_{T} - K$ |
    | **Net Portfolio** | $p_{0} - Ke^{-rt}$ |   $S_{T}$   |

    </center>

    $$
    \begin{aligned}
        S_{T} \gt 0 \implies p_{0} - Ke^{-rt} \lt 0 \\
        \therefore p_{0} \lt Ke^{-rt}
    \end{aligned}
    $$

<!-- Self Made -->
![EURO_PRICE_BOUND](Assets/3_OPTIONS_OVERVIEW.md/EURO_PRICE_BOUND.png){.center}

If any of the price bounds are violated, an arbitrage opportunity exists and can be exploited by buying low and selling high.

## **American Options**

The key benefit of long American Options is the **flexibility to exercise** the option anytime prior to expiration. The key is to understand WHEN it is optimal to exercise the option early:

* **Call Options** - Never exercise early
* **Put Options** - ONLY if the option sufficiently ITM

Exercising calls early only has downsides:

* Paying the strike earlier incurs an **opportunity cost** on the amount
* Loss of price insurance
  * **Price increase after exercise** - Gain; would still experience gain if exercise was delayed
  * **Price decrease after exercise** - Loss; would not experience loss if exercise was delayed as the option would not be exercised
  * Delaying exercise retains upside exposure and with downside protection; should **never exercise early**

Puts have a slightly different consideration:

* Payoff is capped at $K$
* Exercising early allows the payoff to be **reinvested** for more returns
* Given a **sufficiently large payoff** (deep ITM) and/or long enough time, exercising early will result in **greater returns**

$$
    (K - S_{t}) \cdot e^{r(T-t)} \gt K \implies \text{Early Exercise}
$$

!!! Note

    Implicit assumption in this section that the option is currently ITM, since exercising the option is being considered.

The difference in price between an American and European option is purely due to the flexibility:

* **Call** - Never exercise early; flexibility is worthless; American worth the same
* **Put** - May exercise early; flexibility has value; American worth slightly more
  * Since it may be exercised early, the put price will **never be lower than the current intrinsic value**
  * This is a **stronger condition** than European options, which uses put call parity

$$
\begin{aligned}
    (S_{0} - Ke^{-rt})_{+} \le (C_{0} = c_{0}) \le S_{0} \\
    (K - S_{0})_{+} \le (P_{0} \gt p_{0}) \le Ke^{-rt}
\end{aligned}
$$

!!! Tip

    The upper bound for puts has also been changed from $Ke^{-rt}$ to just $K$. This is to follow the previous logic that the upper bound was the **PV of the maximum profit** that could be earned at expiry, but reflect the possibility of early exercise which means that the maximum profit **does not need to be discounted** as it could be realized immediately.

If the underlying asset pays dividends, then BOTH american calls and puts have a possibility of early exercise:

* **Calls** - Early exercise allows **earlier receipt of dividends** which can also be reinvested (new upside)
  * Possible to have situations where optimal to exercise early (although rare); not impossible now
* **Puts** - Early exercise causes **loss of dividends** which could have been reinvested (new downside)
  * Fewer scenarios where optimal to exercise early; but still exist nonetheless
* Exact scenarios depend on specific cost benefit analysis

!!! Tip

    Questions might come up with other unusual scenarios to justify early exercise - EG. Investor believes that stock price will not drop further; thus they will exercise the put immediately.

American options do not have a put-call parity, but rather an inequality:

$$
    S_{0} - K \lt C - P \lt S_{0} - Ke^{-rt}
$$

The upper bound is a result of **put call parity**. For a non-dividend stock, american and european calls are the same. American puts will always cost as much or more than american ones:

$$
    C - P \lt c - p = S_{0} - Ke^{-rt}
$$

TBC lower bound.
