# **Option Strategies**

## **Option + Bond**

**Principal Protected Notes** (PPN) are a combination of:

* Long Call (Strike = Current asset price; ATM)
* Long Bond (Face = Current asset price)

|                   |           **Time 0**           |       **Time T**       |
| :---------------- | :----------------------------: | :--------------------: |
| **Long Call**     |            $-c_{0}$            | $max(S_{T} - S_{0},0)$ |
| **Long Bond**     |     $-S_{0} \cdot e^{-rt}$     |        $S_{0}$         |
| **Net Portfolio** | $-c_{0} - S_{0} \cdot e^{-rt}$ |   $max(S_{T},S_{0})$   |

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

**Covered Calls** are a combination of:

* Short Call
* Long Asset

|                   |   **Time 0**    |     **Time T**      |
| :---------------- | :-------------: | :-----------------: |
| **Short Call**    |     $c_{0}$     | $-max(S_{T} - K,0)$ |
| **Long Asset**    |    $-S_{0}$     |       $S_{T}$       |
| **Net Portfolio** | $c_{0} - S_{0}$ |   $max(K,S_{T})$    |

The terminology comes from the exposure to risk:

* **Naked** - Does NOT own underlying asset; if assigned, **must buy** shares from open market; **fully exposed** to market risk
* **Covered** - Owns underlying asset; if assigned, hand over **existing** shares; **not exposed** to market risk

<!-- Self Made -->
![COVERED_CALL](Assets/4_OPTION_STRATEGIES.md/COVERED_CALL.png){.center}

!!! Warning

    The time 0 cashflow is **non-positive**, as the current stock price is the **upper bound** for a call.

    This is not a typical scenario for a short position, as shorts typically have positive cashflow as time 0.

**Protective Puts** are a combination of:

* Long Put
* Long Asset

|                   |    **Time 0**    |     **Time T**     |
| :---------------- | :--------------: | :----------------: |
| **Long Put**      |     $-p_{0}$     | $max(K - S_{T},0)$ |
| **Long Asset**    |     $-S_{0}$     |      $S_{T}$       |
| **Net Portfolio** | $-p_{0} - S_{0}$ |   $max(K,S_{T})$   |

The intention is for the put to **protect the selling price** of the asset:

* **Asset price increases** - Dont exericse the put; sell at market price
* **Asset price decreases** - Exercises put; sell at strike price

<!-- Self Made -->
![PROTECTIVE_PUT](Assets/4_OPTION_STRATEGIES.md/PROTECTIVE_PUT.png){.center}

!!! Warning

    Covered calls and protective puts have the same mathematical payoff function, but the **regions** in which they take on those values are different.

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

### **Spreads**

Same type of option

#### **Bull Spread**
Two calls, one with higher strike, one buy one sell
Net cost to setup
Limit downside risk but caps upside risk
benefit from upside, hence bull

Aggressiveness >> Depending on how ITM

Can also be constructud using puts

#### **Bear Spread**

Opposite of bull spread
benefit from price decrease

#### Box Spread

Not technically a spread by defintiion because it uses both puts and calls
Combination of bull and bear spread
Constant payoff
Risk free investment, akin to zcp

Must be european
American will risk early assignment on oe of the legs>> Ironyman

#### **Butterfly Spread**

Buy call and sell calls
Maximize around the midpoint
believe in low volatility but dont want to get burnt

#### **Calendar Spread**

Different expiration date?

### Combinations

Different type of options

#### **Straddle**

Put & call
benefit from high volatility

#### **Strangle**

CHeaper straddle, but need more to benefit

#### **Strips & Straps**

One direction omre favoured to the other

#### Collar/Range

### Synthetic Strategies

Custom strategies, intuition