# 42 Macro Visualized

An independent visual guide to [42 Macro](https://42macro.com/).  

The diagrams are my interpretation of Darius Dale's work at 42 Macro. This project is not affiliated with or endorsed by 42 Macro. The diagrams simplify the models and may contain errors. They are for education, not investment advice.

## 1. Research · Preparing for regime change

```mermaid
%%{init: {"flowchart":{"padding":5,"nodeSpacing":10,"rankSpacing":16,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    subgraph FUND["RESEARCH"]
        direction TB
        A1["Growth and<br/>inflation"]
        A3["Monetary and<br/>fiscal policy"]
        A5["Global liquidity"]
        A6["Positioning"]
        A1 --> GRID["Economic GRID"]
        A1 & A3 & A5 & A6 --> WEATHER["<b>Macro Weather</b><br/>2–3 months<br/>per asset"]
        A5 --> LIQ["<b>Liquidity Model</b><br/>Trend and leading<br/>indicators"]
        A6 --> REV["<b>Positioning Model</b><br/>Correction and<br/>crash risk"]
        GRID & WEATHER & LIQ & REV --> OUTLOOK["Quantitative outlook"]
        CROWD["<b>Crowding Model</b><br/>ETF flows and RSI"] --> TACT["Tactical outlook"]
        RANGE["<b>Probable Range Model</b><br/>Overbought or oversold"] --> TACT
        THEMES["Fundamental<br/>research themes"] & OUTLOOK & TACT --> RESEARCH["Research and future scenarios"]
    end

    classDef orange fill:#854d0e,stroke:#facc15,color:#fff
    class GRID,WEATHER,OUTLOOK,TACT,RESEARCH orange
```

## 2. Market analysis and risk management

```mermaid
%%{init: {"flowchart":{"padding":5,"nodeSpacing":10,"rankSpacing":16,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    subgraph MARKET["Positioning for today's regime"]
        direction TB
        PRICE["Price · Volatility · Momentum"] --> VAMS["VAMS<br/>Volatility-Adjusted Momentum Signal"]
        VAMS --> MATRIX["Global Macro Risk Matrix<br/>42 markets · GRID scores"]
        MATRIX --> REGIME["Current market regime"]
        REGIME --> ON["RISK-ON<br/>Goldilocks · Reflation"]
        REGIME --> OFF["RISK-OFF<br/>Inflation · Deflation"]
        REGIME --> EXPECT["Expected direction<br/>per asset"]
        REGIME --> TOP["KISS · Top-Down Overlay<br/>Target weight per asset"]
        EXPECT --> DRMO["Dr. Mo<br/>Direction vs. asset VAMS"]
        TOP --> KISS["KISS · Bottom-Up Overlay<br/>Target × asset VAMS multiplier"]
        DRMO --> POS["Long · Short · Cash"]
        KISS --> PORT["Portfolio allocation"]
    end

    classDef green fill:#14532d,stroke:#22c55e,color:#fff
    classDef red fill:#7f1d1d,stroke:#ef4444,color:#fff
    classDef blue fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef purple fill:#581c87,stroke:#c084fc,color:#fff
    class ON green
    class OFF red
    class VAMS,MATRIX,REGIME blue
    class DRMO,TOP,KISS purple
```

<!-- diagrams:start -->
## 3. Church and State · Simplified overview

```mermaid
%%{init: {"flowchart":{"padding":5,"nodeSpacing":10,"rankSpacing":16,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    subgraph RESEARCH["RESEARCH · Preparing for regime change"]
        direction TB
        C["Crowding Model"] --> T["Tactical outlook"]
        P["Probable Range Model"] --> T
        W["Macro Weather"] --> Q["Quantitative outlook"]
        G["Economic GRID"] --> Q
        L["Global Liquidity"] --> Q
        POS["Positioning Model"] --> Q
        F["Fundamental research"] --> S["Research and future scenarios"]
        Q --> S
        T --> S
    end

    subgraph RISK["RISK MANAGEMENT · Positioning for today's regime"]
        direction TB
        V["VAMS"] --> M["Global Macro Risk Matrix"]
        M --> R["Market Regime"]
        R --> K["KISS"]
        R --> D["Dr. Mo"]
        V --> K
        V --> D
    end

    classDef orange fill:#854d0e,stroke:#facc15,color:#fff
    classDef blue fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef purple fill:#581c87,stroke:#c084fc,color:#fff
    class T,Q,S orange
    class V,M,R blue
    class K,D purple
```

Research explores what might change. Risk management sets exposure using today's regime and each asset's VAMS. The two sides are deliberately unconnected.

 

## 4. Market analysis and risk management · Detailed view

```mermaid
%%{init: {"flowchart":{"padding":7,"nodeSpacing":22,"rankSpacing":32,"subGraphTitleMargin":{"top":4,"bottom":18},"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    subgraph MARKET["Market-based analysis"]
        PRICE["Price data"]
        VOL["Volatility"]
        MOM["Momentum"]
        PRICE & VOL & MOM --> VAMS["VAMS<br/>Volatility-Adjusted Momentum Signal"]
        VAMS --> ASSETS["42 markets<br/>Equities · Rates · FX<br/>Commodities · Crypto"]
        ASSETS --> MATRIX["Global Macro Risk Matrix"]
        MATRIX --> SCORE["GRID scores"]
        SCORE --> REGIME["Top-Down Market Regime<br/>What are markets pricing in now?"]
    end

    REGIME --> G["Goldilocks"]
    REGIME --> R["Reflation"]
    REGIME --> I["Inflation"]
    REGIME --> D["Deflation"]
    G & R --> ON["RISK-ON"]
    I & D --> OFF["RISK-OFF"]

    subgraph RISK["Risk management"]
        REGIME --> EXPECT["Expected direction<br/>per asset"]
        EXPECT --> DRMO["Dr. Mo"]
        VAMS --> DRMO
        REGIME --> TOP["<b>Top-Down Overlay</b><br/>Target weight per asset"]
        VAMS --> BOTTOM["<b>Bottom-Up Overlay</b><br/>Asset VAMS multiplier<br/>100% · 50% · 0%"]
        TOP & BOTTOM --> KISS["KISS Model Portfolio<br/>Target × multiplier"]
    end

    subgraph OUTPUT["Investment decisions"]
        DRMO --> POS["Position per asset<br/>Long · Short · Cash"]
        KISS --> PORT["Dynamic portfolio<br/>allocation"]
    end

    classDef green fill:#14532d,stroke:#22c55e,color:#fff
    classDef red fill:#7f1d1d,stroke:#ef4444,color:#fff
    classDef blue fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef purple fill:#581c87,stroke:#c084fc,color:#fff
    class G,R,ON green
    class I,D,OFF red
    class VAMS,MATRIX,SCORE,REGIME blue
    class TOP,BOTTOM purple
    style KISS fill:#3b48e5,stroke:#3cdb3c,stroke-width:2px,color:#fff
    style DRMO fill:#854d0e,stroke:#facc15,stroke-width:2px,color:#fff
```

**VAMS plays two roles.** Across 42 markets, it informs the market regime. For each asset, its own VAMS determines how much of the  KISS target to hold: 100% if bullish, 50% if neutral and 0% if bearish.

## 5. Economic GRID

```mermaid
%%{init: {"flowchart":{"padding":3,"nodeSpacing":12,"rankSpacing":20,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    GDP["Quarterly real GDP<br/>Smoothed and nowcast monthly"] --> ECON["US growth and inflation trends"]
    PCE["Core PCE inflation"] --> ECON
    ECON --> UP["Growth accelerating"]
    ECON --> DOWN["Growth slowing"]
    UP --> G["GOLDILOCKS<br/>Growth ↑<br/>Inflation ↓"]
    UP --> R["REFLATION<br/>Growth ↑<br/>Inflation ↑"]
    DOWN --> I["INFLATION<br/>Growth ↓<br/>Inflation ↑"]
    DOWN --> D["DEFLATION<br/>Growth ↓<br/>Inflation ↓"]
    G & R --> ON["RISK-ON"]
    I & D --> OFF["RISK-OFF"]
    style G fill:#166534,color:#fff
    style R fill:#15803d,color:#fff
    style I fill:#b45309,color:#fff
    style D fill:#991b1b,color:#fff
    style ON fill:#14532d,color:#fff
    style OFF fill:#7f1d1d,color:#fff
```

The arrows describe changes in growth and inflation rates. **Deflation** here can mean slowing growth and easing inflation even if prices are still rising.


## 6. Global Macro Risk Matrix

```mermaid
%%{init: {"flowchart":{"padding":8,"nodeSpacing":12,"rankSpacing":20,"subGraphTitleMargin":{"top":4,"bottom":16},"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    subgraph INPUT["42 instruments"]
        EQ["Equities<br/>ES · NQ · RTY · Nikkei"]
        FI["Rates and<br/>credit"]
        FX["Currencies<br/>DXY · EUR · JPY"]
        COM["Commodities<br/>Oil · Gold · Metals"]
        BTC["Bitcoin"]
        OTHER["Other<br/>markets"]
    end
    EQ & FI & FX & COM & BTC & OTHER --> V["Calculate VAMS per instrument"]
    V --> BULL["Bullish +2"]
    V --> NEUT["Neutral 0"]
    V --> BEAR["Bearish -2"]
    BULL & NEUT & BEAR --> MAP["Instrument-specific voting rules"]
    MAP --> G["G score"]
    MAP --> R["R score"]
    MAP --> I["I score"]
    MAP --> D["D score"]
    G & R & I & D --> SUM["Confirming markets<br/>Count and share per regime"]
    SUM --> WIN{"Which regime<br/>scores highest?"}
    WIN -->|Single winner| NEW["Select winning regime"]
    WIN -->|Tie| OLD["Keep prior regime"]
    NEW & OLD --> RESULT["MARKET REGIME"]
    SUM --> STRENGTH["Strength of Signal"]
    SUM --> SHARE["Risk-on / Risk-off shares"]
    RESULT --> HISTORY["Regime history<br/>Transition statistics"]
    style BULL fill:#166534,color:#fff
    style NEUT fill:#854d0e,color:#fff
    style BEAR fill:#991b1b,color:#fff
    style RESULT fill:#1e40af,color:#fff
    style MAP fill:#581c87,color:#fff
```

The highest individual score determines the regime, not the combined risk-on or risk-off share.

## 7. Dr. Mo · Discretionary Risk Management Overlay

```mermaid
%%{init: {"flowchart":{"padding":3,"nodeSpacing":12,"rankSpacing":20,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    REG["Market Regime"] --> DIR["Expected direction for<br/>this asset in this regime"]
    VAMS["Asset VAMS"] --> CHECK
    DIR --> CHECK{"Does VAMS match<br/>the expected direction?"}
    CHECK -->|Yes| FULL["Full position"]
    CHECK -->|Neutral| HALF["Half position"]
    CHECK -->|No| CASH["No position"]
    FULL --> LONG["100% Long"]
    FULL --> SHORT["100% Short"]
    HALF --> HL["50% Long"]
    HALF --> HS["50% Short"]
    CASH --> ZERO["Cash"]
    style REG fill:#1e3a8a,color:#fff
    style VAMS fill:#1e3a8a,color:#fff
    style CHECK fill:#581c87,color:#fff
    style LONG fill:#166534,color:#fff
    style HL fill:#15803d,color:#fff
    style SHORT fill:#991b1b,color:#fff
    style HS fill:#b45309,color:#fff
    style ZERO fill:#475569,color:#fff
```

The expected direction determines long versus short. Not all instruments allow short positions.


## 8. Bitcoin · Simplified Dr. Mo decision tree

```mermaid
%%{init: {"flowchart":{"padding":3,"nodeSpacing":12,"rankSpacing":20,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    BTC["Bitcoin"] --> REG{"Market Regime"}
    REG -->|Risk-on| ON["Expected positive direction"]
    REG -->|Risk-off| OFF["Expected negative direction"]
    ON --> V1{"BTC VAMS"}
    OFF --> V2{"BTC VAMS"}
    V1 -->|Bullish| A["Dr. Mo +2<br/>100% Long"]
    V1 -->|Neutral| B["Dr. Mo +1<br/>50% Long"]
    V1 -->|Bearish| C["Dr. Mo 0<br/>Cash"]
    V2 -->|Bullish| D["Dr. Mo 0<br/>Cash"]
    V2 -->|Neutral| E["Theoretical<br/>half short"]
    V2 -->|Bearish| F["Dr. Mo -2<br/>100% Short"]
    style ON fill:#166534,color:#fff
    style OFF fill:#991b1b,color:#fff
    style A fill:#166534,color:#fff
    style B fill:#15803d,color:#fff
    style C fill:#475569,color:#fff
    style D fill:#475569,color:#fff
    style E fill:#b45309,color:#fff
    style F fill:#991b1b,color:#fff
```

This is a simplified model. Half short does not exist.

## 9. Bitcoin · Simplified KISS decision tree

```mermaid
%%{init: {"flowchart":{"padding":3,"nodeSpacing":12,"rankSpacing":20,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    BTC["Bitcoin (FBTC)"] --> REG{"Market Regime"}
    REG -->|Risk-on| ON["Goldilocks or Reflation<br/>10% target"]
    REG -->|Risk-off| OFF["Inflation or Deflation<br/>5% target"]
    ON --> V1{"FBTC VAMS"}
    OFF --> V2{"FBTC VAMS"}
    V1 -->|Bullish| A["10% Bitcoin"]
    V1 -->|Neutral| B["5% Bitcoin"]
    V1 -->|Bearish| C["0% Bitcoin"]
    V2 -->|Bullish| D["5% Bitcoin"]
    V2 -->|Neutral| E["2.5% Bitcoin"]
    V2 -->|Bearish| F["0% Bitcoin"]
    style ON fill:#166534,color:#fff
    style OFF fill:#991b1b,color:#fff
    style A fill:#166534,color:#fff
    style B fill:#15803d,color:#fff
    style C fill:#475569,color:#fff
    style D fill:#166534,color:#fff
    style E fill:#15803d,color:#fff
    style F fill:#475569,color:#fff
```

Percentages are **shares of the entire portfolio**. Bullish VAMS uses the full target, neutral uses half and bearish moves the entire target to cash. Unlike Dr. Mo, KISS never shorts Bitcoin.




## 10. KISS · Portfolio construction

```mermaid
%%{init: {"flowchart":{"padding":3,"nodeSpacing":12,"rankSpacing":20,"diagramPadding":4,"useMaxWidth":true}}}%%
flowchart TD
    REG{"Risk Matrix<br/>Market regime"}
    REG -->|Goldilocks or Reflation| ON["60% · 30% · 10%"]
    REG -->|Inflation| INF["30% · 15% · 5%"]
    REG -->|Deflation| DEF["30% · 30% · 5%"]
    ON & INF & DEF --> TOP["Top-Down Overlay<br/>Stocks · Gold · Bitcoin targets"]
    VAMS{"VAMS for each asset"}
    VAMS -->|Bullish| FULL["100% of target"]
    VAMS -->|Neutral| HALF["50% of target"]
    VAMS -->|Bearish| ZERO["0% of target"]
    FULL & HALF & ZERO --> BOTTOM["Bottom-Up Overlay<br/>Asset-specific multiplier"]
    TOP & BOTTOM --> ALLOC["Actual weight per asset<br/>Target × multiplier"]
    ALLOC --> C["Cash = 100% minus<br/>sum of actual weights"]
    ALLOC & C --> FINAL["KISS Model Portfolio"]
    style REG fill:#1e3a8a,color:#fff
    style TOP fill:#581c87,color:#fff
    style BOTTOM fill:#581c87,color:#fff
    style ALLOC fill:#854d0e,color:#fff
    style FINAL fill:#166534,color:#fff
```

**Gold is the exception.** Both risk-off regimes halve the strategic weights for stocks and Bitcoin. Only Inflation halves gold. With neutral gold VAMS, the actual gold weight is 7.5% in Inflation and 15% in Deflation.