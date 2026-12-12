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

!!! Tip

    An easy way to remember the different option types:

    * "E" for **E**uropean for **E**xpiration
    * "A" for **A**merican for **A**nytime
    * "B" for **B**ermudean for **B**etween (European and American)

!!! Warning

    The name of the different type options has nothing to do with where the options are available to be traded; the naming is largely due to historical reasons. 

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
    \text{Intrinsic Value}_{\text{Call}}
    \text{Intrinsic Value}_{\text{Put}}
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

| **Position** |      **Calls**      |      **Puts**       |
| :----------- | :-----------------: | :-----------------: |
| Long         | $max(0, S_{T} - K)$ | $max(0, K - S_{T})$ |
| Short        | $min(0, K - S_{T})$ | $min(0, S_{T} - K)$ |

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

A key result here is that long Calls have **unlimited upside potential** (asset price could go to infinity) while **Puts have limited upside** (asset can at most become 0). The corresponding short positions have the opposite result.

## **Put Call Parity**

Put Call Parity is a known relationship where a portfolio with 

| Portfolio | $S_{T} \lt K$ | $S_{T} = K$ | $S_{T} \gt K$ | 
| **Long Call** | $S_{t}-K$ | ||
| **Short Put**||
| Net ||


European Option only
Options with the same paramaeters
C - P = Stock - Bond

Difference for american options
Inequality

Niche application for company equity structure

## **Price Bounds**

Calls
Puts
Price charts

Factors affecting the option price (Greeks, brief introduction?)

## American Options