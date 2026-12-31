# **Option Strategies**

## **Option + Bond**

### **Principal Protected Note**

**Principal Protected Notes** (PPN) are a combination of:

* Long Call (Strike = Current asset price; ATM)
* Long Bond (Face = Current asset price)

<center>

|                   |           **Time 0**           |       **Time T**       |
| :---------------- | :----------------------------: | :--------------------: |
| **Long Call**     |            $-c_{0}$            | $max(S_{T} - S_{0},0)$ |
| **Long Bond**     |     $-S_{0} \cdot e^{-rt}$     |        $S_{0}$         |
| **Net Portfolio** | $-c_{0} - S_{0} \cdot e^{-rt}$ |   $max(S_{T},S_{0})$   |

</center>

It provides **upside potential with no downside risk**, great for conservative investors:

* **Asset Increases** - Exercise call, use bond proceeds to fund purchase; **earning price increase**
* **Asset Decreases** - Dont exercise call, receive bond proceeds (starting price); **no earnings**

!!! Tip

    $K$ represents both the **Strike Price and Face Value** of the bond, both equal to the **starting asset price**.

It is typically sold through the Bank as a **Structured Product**, where the bank **charges the customer the starting asset price**. In practice, it is sold as a **deposit linked to an investment component**, which provides the potential for greater return than a regular deposit while protecting the principal amount.

It can be shown that the Bank will **NEVER make money** offering such a product at fair value:

$$
\begin{aligned}
    \text{Bank Profit}
    &= S_{0} - (c_{0} + S_{0} \cdot e^{-rt}) \\
    &= S_{0} - S_{0} \cdot e^{-rt} - c_{0} \\
    &= S_{0} - K \cdot e^{-rt} - c_{0} \\
    \\
    c_{0} - p_{0} &= S_{0} - K \cdot e^{-rt} \\
    c_{0} \le S_{0} - K \cdot e^{-rt} \\
    \\
    \therefore \text{Bank Profit} &\le 0
\end{aligned}
$$

The Bank thus takes the following approaches to turn a profit:

* Building in an **explicit profit margin**; charging more than the fair value
* Using a **dividend paying asset** instead; profits proportional to the dividends
* Using **exotic options** with lower costs but similar outcomes

!!! Warning

    Customers can technically replicate this portfolio themselves. However, they may face wider bid-ask spreads when dealing with the call or may not get as attractive yields for the bond. Thus, going through the bank (even when they have a profit margin) might be cheaper; the bank making profit does not mean there is no benefit to the customer.

    The primary risk is Counterparty risk, as they are dependent on the bank being solvent to receive the payout

However, if the underlying asset pays dividends, then offering at fair value **MAY result in profit for the bank** depending on the size of the dividend:

$$
    c_{0} \le S_{0, \text{No Dividend}} - K \cdot e^{-rt} - \text{PV(Dividends)}
$$

Thus, the bank may build in an **explicit profit margin** into the product, **charging more than the initial price** of the asset at inception.

## **Option + Asset**

### **Covered Call**

**Covered Calls** are a combination of:

* Short Call
* Long Asset

<center>

|                   |   **Time 0**    |     **Time T**      |
| :---------------- | :-------------: | :-----------------: |
| **Short Call**    |     $c_{0}$     | $-max(S_{T} - K,0)$ |
| **Long Asset**    |    $-S_{0}$     |       $S_{T}$       |
| **Net Portfolio** | $c_{0} - S_{0}$ |   $max(K,S_{T})$    |

</center>

The terminology comes from the exposure to risk:

* **Naked** - Does NOT own underlying asset; if assigned, **must buy** shares from open market; **fully exposed** to market risk
* **Covered** - Owns underlying asset; if assigned, hand over **existing** shares; **not exposed** to market risk

<!-- Self Made -->
![COVERED_CALL](Assets/4_OPTION_STRATEGIES.md/COVERED_CALL.png){.center}

!!! Warning

    The time 0 cashflow is **non-positive**, as the current stock price is the **upper bound** for a call.

    This is not a typical scenario for a short position, as shorts typically have positive cashflow as time 0.

### **Protective Put**

**Protective Puts** are a combination of:

* Long Put
* Long Asset

<center>

|                   |    **Time 0**    |     **Time T**     |
| :---------------- | :--------------: | :----------------: |
| **Long Put**      |     $-p_{0}$     | $max(K - S_{T},0)$ |
| **Long Asset**    |     $-S_{0}$     |      $S_{T}$       |
| **Net Portfolio** | $-p_{0} - S_{0}$ |   $max(K,S_{T})$   |

</center>

The intention is for the put to **protect the selling price** of the asset:

* **Asset price increases** - Dont exericse the put; sell at market price
* **Asset price decreases** - Exercises put; sell at strike price

<!-- Self Made -->
![PROTECTIVE_PUT](Assets/4_OPTION_STRATEGIES.md/PROTECTIVE_PUT.png){.center}

!!! Warning

    Covered calls and protective puts have the same mathematical payoff function, but the **regions** in which they take on those values are different.

### **Parellel Shifted**

Using Put Call Parity, it can be shown that the two combinations can also be made using an **otherwise equivalent other type of option** that has been upshifted using a bond:

* **Covered Call** - Short Put with a Long Bond
* **Protective Put** - Long Call with a Long Bond
* Payoff diagrams **parallel shifted upwards**

$$
\begin{aligned}
    c_{0} - p_{0} &= S_{0} - Ke^{-rt} \\
    c_{0} - S_{0} &= p_{0} - Ke^{-rt} \\
    S_{0} - c_{0} &= Ke^{-rt} - p_{0} \\
    \text{Covered Call} &= \text{Short Put} + \text{Long Bond} \\
    \\
    c_{0} - p_{0} &= S_{0} - Ke^{-rt} \\
    - p_{0} - S_{0} &= - c_{0} - Ke^{-rt} \\
    p_{0} + S_{0} &= c_{0} + Ke^{-rt} \\
    \text{Protective Put} &= \text{Long Call} + \text{Long Bond}
\end{aligned}
$$

## **Option + Option**

When working with portfolios of multiple options, care must be taken to account for any **combined effects**. This is best done bottom's up from considering a **payoff table** with the different ranges of the payoff function. If the portfolio is well-known, **memorizing the payoff chart** with the respective price bounds will be much faster.

General tip for determining payoff charts quickly:

* **Calls** - Start from RHS; for each strike - Long (+1), Short (-1)
* **Puts** - Start from LHS; for each strike - Long (+1), Short (-1)

### **Spreads**

Spreads are strategies that use two or more options of the **SAME type**.

#### **Bull Spread**

**Bull Spreads** are made up of

* **Long** Call at **lower Strike** $K_{1}$
* **Short** Call at **higher Strike** $K_{2}$

!!! Tip

    This can easily be remembered by "Buy Low Sell High".

<center>

|                   | **$S_{T} \lt K_{1}$** | **K_{1} \lt $S_{T} \lt K_{2}$** | **$K_{2} \lt S_{T}$** |
| :---------------- | :-------------------: | :-----------------------------: | :-------------------: |
| **Long Call**     |           0           |         $S_{T} - K_{1}$         |    $S_{T} - K_{1}$    |
| **Short Call**    |           0           |                0                |    $K_{2} - S_{T}$    |
| **Net Portfolio** |           0           |         $S_{T} - K_{1}$         |    $K_{2} - K_{1}$    |

</center>

<!-- Self Made -->
![BULL_CALL_SPREAD](Assets/4_OPTION_STRATEGIES.md/BULL_CALL_SPREAD.png){.center}

Given that call prices increases with the strike price, the strategy always involves a **net cost**:

$$
    \text{Bull Call Spread Cost} = c_{0,k_{1}} - c_{0,k_{2}} \ge 0
$$

It is known as a **Bull** spread as it benefits from the **price of the underlying increasing**. It can be thought of as a long call that trades the **unlimited upside potential for a lower cost**. The relative size of strikes can be tailored to meet a variety of risk appetites or objectives.

It is also possible to construct a bull spread **using Puts**:

* Long Put at lower strike $K_{1}$
* Short Put at higher strike $K_{2}$

<center>

|                   | **$S_{T} \lt K_{1}$** | **K_{1} \lt $S_{T} \lt K_{2}$** | **$K_{2} \lt S_{T}$** |
| :---------------- | :-------------------: | :-----------------------------: | :-------------------: |
| **Long Put**      |    $K_{1} - S_{T}$    |                0                |           0           |
| **Short Put**     |    $S_{T} - K_{2}$    |         $S_{T} - K_{2}$         |           0           |
| **Net Portfolio** |  $-(K_{2} - K_{1})$   |         $S_{T} - K_{2}$         |           0           |

</center>

<!-- Self Made -->
![BULL_PUT_SPREAD](Assets/4_OPTION_STRATEGIES.md/BULL_PUT_SPREAD.png){.center}

!!! Tip

    Although it now uses puts, the same mmemonic of "Buy Low Sell High" can be used.

!!! Warning

    The spread is now $K_{1} - K_{2}$, reflecting that is **negative**.

The key difference is that this strategy **generates revenue at time 0 with non-positive payoff** in future; can be thought of as the **"short" variant** to the bull spread:

$$
    \text{Bull Put Spread Cost} = p_{0,k_{1}} - p_{0,k_{2}} \le 0
$$

Similarly, it is known as a bull spread because it benefits from price increases (**lower loss when prices remain high**). It can be thought of a short put with trades a **lower maximum loss for lower starting revenue**.

The payoff for both differ by the strike spread. Using put call parity, it can be shown that the difference in starting cashflow is simply the **PV of this strike spread**:

$$
\begin{aligned}
    c_{0,k_{1}} - p_{0,k_{1}} &= S_{0} - K_{1} \cdot e^{-rt} \\
    c_{0,k_{2}} - p_{0,k_{2}} &= S_{0} - K_{2} \cdot e^{-rt} \\
    (c_{0,k_{1}} - c_{0,k_{2}}) - (p_{0,k_{1}} - p_{0,k_{2}}) &= (K_{2} - K_{1}) \cdot e^{-rt}
\end{aligned}
$$

!!! Warning

    Recall that we described the put variant as a "short" variant of the bull spread. It is evident from the above that this is **NOT technically true**.

    The payoffs for the two variants are not equal and opposite. Thus, the starting cashflow is also not equal and opposite. The call spread **costs more** than the revenue of an equivalent put spread; though the difference is exactly equal to the difference in payoffs.

#### **Bear Spread**

**Bear Spreads** are the OPPOSITE of bull spreads; they are made up of:

* **Short** Put at **lower strike** $K_{1}$
* **Long** Put at **higher strike** $K_{2}$

<center>

|                   | **$S_{T} \lt K_{1}$** | **K_{1} \lt $S_{T} \lt K_{2}$** | **$K_{2} \lt S_{T}$** |
| :---------------- | :-------------------: | :-----------------------------: | :-------------------: |
| **Short Put**     |    $S_{T} - K_{1}$    |                0                |           0           |
| **Long Put**      |    $K_{2} - S_{T}$    |         $K_{2} - S_{T}$         |           0           |
| **Net Portfolio** |    $K_{2} - K_{1}$    |         $K_{2} - S_{T}$         |           0           |

</center>

Similarly, they can also be constructed using Calls:

* **Short** Call at **lower strike** $K_{1}$
* **Long** Call at **higher strike** $K_{2}$

<center>

|                   | **$S_{T} \lt K_{1}$** | **K_{1} \lt $S_{T} \lt K_{2}$** | **$K_{2} \lt S_{T}$** |
| :---------------- | :-------------------: | :-----------------------------: | :-------------------: |
| **Short Call**    |           0           |         $K_{1} - S_{T}$         |    $K_{1} - S_{T}$    |
| **Long Call**     |           0           |                0                |    $S_{T} - K_{2}$    |
| **Net Portfolio** |           0           |         $K_{1} - S_{T}$         |  $-(K_{2} - K_{1})$   |

</center>

<!-- Self Made -->
![BEAR_PUT_CALL_SPREAD](Assets/4_OPTION_STRATEGIES.md/BEAR_PUT_CALL_SPREAD.png){.center}

The qualities of the bear spread **mirror** the bull spread:

* Known as Bear spreads as they benefit from price decreases or lower prices
* Put Approach can be thought of as a long put with lower upside but lower cost
* Call Approach can be thought of as short call with lower revenue but lower downside

|             |        **Call Approach**        |        **Put Approach**         |
| :---------- | :-----------------------------: | :-----------------------------: |
| Bull Spread | Initial Cost, Subsequent Payoff | Initial Payoff, Subsequent Cost |
| Bear Spread | Initial Payoff, Subsequent Cost | Initial Cost, Subsequent Payoff |

#### **Box Spread**

**Box Spreads** are made up of:

* "Long" Bull Spread (Calls)
* "Long" Bear Spread (Puts)

!!! Note

    It is not technically a spread by definition because it uses a combination of calls and options.

<center>

|                   | **$S_{T} \lt K_{1}$** | **K_{1} \lt $S_{T} \lt K_{2}$** | **$K_{2} \lt S_{T}$** |
| :---------------- | :-------------------: | :-----------------------------: | :-------------------: |
| **Long Bull**     |           0           |         $S_{T} - K_{1}$         |    $K_{2} - K_{1}$    |
| **Long Bear**     |    $K_{2} - K_{1}$    |         $K_{2} - S_{T}$         |          $0$          |
| **Net Portfolio** |    $K_{2} - K_{1}$    |         $K_{2} - K_{1}$         |    $K_{2} - K_{1}$    |

</center>

<!-- Self Made -->
![BOX_SPREAD](Assets/4_OPTION_STRATEGIES.md/BOX_SPREAD.png){.center}

The strategy has an **initial cost** and always results in a **fixed positive payoff** (riskless). It is essentially a **Zero Coupon Bond**; the two **must be equivalent** in the absence of arbitrage opportunities.

Box spreads can ONLY be executed using **European options**. This is because all the underlying options **exercised at the same time** for the perfect offset resulting in the constant payoff; european ensures it all occurs at maturity. American options have the risk of one of the **short positions being assigned early**, with the other short position left unassigned or not in time to exercise the long positions.

!!! Note

    This was the downfall of the infamous WallStreetBets user 1r0nyman.

!!! Note

    It is possible to construct a "short" box spread by using the short variants of the bull & bear spreads. In this case, the box spread is akin to **borrowing money**.

#### **Butterfly Spread**

**Butterfly Spreads** are made up of:

* Long Option at **lower strike** $K_{1}$
* Short Option at middle strike $K_{2}$ X2
* Long Option at **higher strike** $K_{3}$

The strike prices are chosen such that:

* $K_{2}$ is the **middle** of $K_{1}$ and $K_{3}$
* $K_{2}$ is approximately equal to the **current stock price**

<center>

| Call Approach         | $S_{T} \lt K_{1}$ | $K_{1} \lt S_{T} \lt K_{2}$ | $K_{2} \lt S_{T} \lt K_{3}$ | $S_{T} \gt K_{3}$  |
| :-------------------- | :---------------: | :-------------------------: | :-------------------------: | :----------------: |
| **Long Call K1**      |         0         |       $S_{T} - K_{1}$       |       $S_{T} - K_{1}$       |  $S_{T} - K_{1}$   |
| **TWO Short Call K2** |         0         |              0              |     -2 (S_{T] - K_{2})      | -2 (S_{T] - K_{2}) |
| **Long Call K3**      |         0         |              0              |              0              |  $S_{T} - K_{3}$   |
| **Net Portfolio**     |         0         |       $S_{T} - K_{1}$       |       $K_{3} - S_{T}$       |         0          |

</center>

The spread can be constructed using otherwise equivalent **Puts** as well with the exact same payoff:

<center>

| Put Approach         | $S_{T} \lt K_{1}$ | $K_{1} \lt S_{T} \lt K_{2}$ | $K_{2} \lt S_{T} \lt K_{3}$ | $S_{T} \gt K_{3}$ |
| :------------------- | :---------------: | :-------------------------: | :-------------------------: | :---------------: |
| **Long Put K1**      |  $K_{1} - S_{T}$  |              0              |              0              |         0         |
| **TWO Short Put K2** | -2(K_{2} - S_{T}) |      -2(K_{2} - S_{T})      |              0              |         0         |
| **Long Put K3**      |  $K_{3} - S_{T}$  |       $K_{3} - S_{T}$       |       $K_{3} - S_{T}$       |         0         |
| **Net Portfolio**    |         0         |       $S_{T} - K_{1}$       |       $K_{3} - S_{T}$       |         0         |

</center>

<!-- Self Made Diagram -->
![BUTTERFLY_SPREAD](Assets/4_OPTION_STRATEGIES.md/BUTTERFLY_SPREAD.png){.center}

It is known as a Butterfly spread as the payoff diagram looks like it has "wings" on both sides. It is used when it is believed that the underlying asset has **low volatility**; staying around the **same starting price** $K_{2}$ while still having downside protection in the event large price movements.

#### **Calendar Spread**

**Calendar Spreads** are made up of:

* Short Option with **shorter maturity** t
* Long Option with **longer maturity** T

The payoff of the spread is determined at **expiration of the shorter maturity option**, which involves selling the longer dated call:

| Calendar Spread   | **$S_{T}$ is very low below $K$** |     **$S_{T}$ is very close to $K$**      |       **$S_{T}$ is very high above $K$**        |
| :---------------- | :-------------------------------: | :---------------------------------------: | :---------------------------------------------: |
| **Short Call**    |      Deep OTM; no assignment      | Assigned for small amount (if any at all) |          Assigned for intrinsic value           |
| **Long Call**     |        Deep OTM; worthless        |         High market value (Theta)         | Deep ITM; market price close to intrinsic value |
| **Net Portfolio** |                ~0                 |          Long Call Market Price           |                       ~0                        |

<!-- Self Made -->
![CALENDAR_SPREAD](Assets/4_OPTION_STRATEGIES.md/CALENDAR_SPREAD.png){.center}

!!! Warning

    Although it looks similar to a butterfly spread, the key difference is that the diagram is **non-linear**, reflecting the relationship between option prices and underlying asset prices.

Given that option prices increases with the strike price, the strategy always involves a **net cost**:

$$
    \text{Bull Call Spread Cost} = c_{0,T} - c_{0,t} \ge 0
$$

It is known as a **Calendar Spread** as it making use of the **option's time value** to make money. There a variety of variations that can be constructed:

* **Neutral Spread** - ATM Options; highest payoff when **price remains the same**
* **Bullish Spread** - OTM Options; highest payoff when **price increases to specified target**
* **Bearish Spread** - ITM Options; highest payoff when **price decreases to specified target**

### **Combinations**

Combination are strategies that use two or more options of the **DIFFERENT types**.

#### **Straddle**

**Straddles** are made up of:

* Long Call (ATM)
* Long Put (ATM)

<center>

| Portfolio         | $S_{T} \lt K$ | $K \lt S_{T}$ |
| :---------------- | :-----------: | :-----------: |
| **Long Call**     |       0       |  $S_{T} - K$  |
| **Long Put**      |  $K - S_{T}$  |       0       |
| **Net Portfolio** |  $K - S_{T}$  |  $S_{T} - K$  |

</center>

<!-- Self Made -->
![STRADDLE_COMBINATION](Assets/4_OPTION_STRATEGIES.md/STRADDLE_COMBINATION.png){.center}

It is known as a **Straddle** as the payoff diagram looks like a straddle position from above. It is used when the underlying asset is believed to have **high volatility** and **large price movements** in either direction are expected.

!!! Tip

    Since they are otherwise equal options, put call parity can be used be to quickly determine the costs.

#### **Strangle**

**Strangles** are made up of:

* Long Call (OTM; $K_{1}$)
* Long Put (OTM; $K_{2}$)

| Portfolio             | $S_{T} \lt K_{1}$ | $K_{1} \lt S_{T} \lt K_{2}$ | $K_{2} \lt S_{T}$ |
| :-------------------- | :---------------: | :-------------------------: | :---------------: |
| **Long Call $K_{1}$** |         0         |              0              |  $S_{T} - K_{2}$  |
| **Long Put $K_{2}$**  |  $K_{1} - S_{T}$  |              0              |         0         |
| **Net Portfolio**     |  $K_{1} - S_{T}$  |              0              |  $S_{T} - K_{2}$  |

<!-- Self Made Diagram -->
![STRANGLE_COMBINATION](Assets/4_OPTION_STRATEGIES.md/STRANGLE_COMBINATION.png){.center}

It is known as a **Strangle** because the two OTM strike prices appear to choke the current market price of the asset from both sides. It is meant to be a **cheaper straddle**:

* Smaller loss when volatility is low
* Smaller gain when volatility is high

<!-- Obtained from Coaching Actuaries -->
![STRANGLE_VS_STRADDLE](Assets/4_OPTION_STRATEGIES.md/STRANGLE_VS_STRADDLE.png){.center}

#### **Straps & Strips**

**Straps & Strips** are variations of of Straddles where two of one type of option is used instead of one:

* **Straps** - Two Long Calls & One Long Puts
* **Strips** - One Long Call & Two Long Puts

<center>

| **Straps**        | $S_{T} \lt K$ | $K \lt S_{T}$  |
| :---------------- | :-----------: | :------------: |
| **Two Long Call** |       0       | $2(S_{T} - K)$ |
| **Long Put**      |  $K - S_{T}$  |       0        |
| **Net Portfolio** |  $K - S_{T}$  | $2(S_{T} - K)$ |

</center>

<center>

| **Strips**        | $S_{T} \lt K$  | $K \lt S_{T}$ |
| :---------------- | :------------: | :-----------: |
| **Long Call**     |       0        |  $S_{T} - K$  |
| **Long Put**      | $2(K - S_{T})$ |       0       |
| **Net Portfolio** | $2(K - S_{T})$ |  $S_{T} - K$  |

</center>

<!-- Self Made Diagram -->
![STRAPS_STRIPS_COMBINATION](Assets/4_OPTION_STRATEGIES.md/STRAPS_STRIPS_COMBINATION.png){.center}

Strips and Straps are known as such due to trading floor slang:

* **Straps** - Gains more on upward movements (Bullish); *strapped* on for the ride
* **Strips** - Gains more on downward movements (Bearish); *stripped* of value

They are meant to be a **more expensive straddle** that has a higher payoff when the price moves in a **specified direction**. The payoff in the specified direction increases **twice as much** as an ordinary straddle (reflecting that double the number of options were bought).

!!! Tip

    Straddles, Strangles, Strips, Straps and butterflies all have to do with volaility. Apart from trading objectives, another perspective to consider is the **availability of the options required**:

    * One type of option only - Butterfly
    * ATM options only - Straddle, Straps, Strips

#### **Range Forward**

### **Custom Strategies**

During the exam, questions may have **complex payoff functions**. There is usually a an **option payoff embedded** within it - the key is transform that portion into the typical option payoff:

* **Duality** - $-max(a,b) = \min (-a, -b)$; vice-versa
* **Positive Scaling** - $\max(ca, cb) = c \cdot \max (a, b)$
* **Negative Scaling** - $\max(ca, cb) = -c \cdot \min (a, b)$; implied from Duality
* **Translation** - $max(a+c, b+c) = c + \max(a, b)$

The transformation will typically result in the payoff of a stock or bond appearing. Consolidate the entire equivalent portfolio and to confirm the payoff and initial cashflow.