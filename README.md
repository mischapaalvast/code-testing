//+------------------------------------------------------------------+
//|                           Advanced_EMA_Strategy_R_Multiples.mq5  |
//|                                            AI Fiesta Trading Bot |
//+------------------------------------------------------------------+
#property copyright "AI Fiesta"
#property version   "1.12"
#property strict

#include <Trade\Trade.mqh>
#include <Trade\PositionInfo.mqh>
#include <Trade\OrderInfo.mqh>

//-----------------------------
// Forward Declarations
//-----------------------------
bool UpdateIndicators();
bool IsTradingTime();
void CheckEmaBias();
void ManagePositions();
bool IsNewBar();
void CheckForEntry();
void CheckForBreakSetup();
void CheckForBreakEntry();
bool Check3BarBullishPattern();
bool Check3BarBearishPattern();
bool Check3BarBullishSetup();
bool Check3BarBearishSetup();
bool CheckBullishEntry();
bool CheckBearishEntry();
double CalculateStopLoss(ENUM_ORDER_TYPE orderType);
double CalculateTakeProfit(ENUM_ORDER_TYPE orderType);
double CalculateLotSize(double stopLoss);
double ComputeOneR(ENUM_POSITION_TYPE pos_type, double entry, double sl);
double PriceAtR(ENUM_POSITION_TYPE pos_type, double entry, double r_multiple, double one_r);
bool UpdatePositionCache();
bool ModifySL(double new_sl);

//-----------------------------
// Enumerations
//-----------------------------
enum ENUM_SL_TYPE
{
    SL_FIXED_POINTS = 0,           // Fixed points
    SL_CONTEXT_BASED = 1           // Based on entry context candles
};

enum ENUM_CONTEXT_CANDLE
{
    CONTEXT_PREVIOUS = 0,          // Previous opposite candle (that was exceeded)
    CONTEXT_BEFORE_PREVIOUS = 1    // Candle before the previous opposite candle
};

enum ENUM_CANDLE_PART
{
    CANDLE_FULL = 0,               // Full candle (high/low)
    CANDLE_BODY = 1                // Candle body only (open/close)
};

enum ENUM_ENTRY_TIMING
{
    ENTRY_ON_CLOSE = 0,            // Enter after bar closes
    ENTRY_ON_BREAK = 1             // Enter on break of previous bar (market execution)
};

enum ENUM_ENTRY_PATTERN
{
    PATTERN_ORIGINAL = 0,          // Original logic (find any opposite bar)
    PATTERN_3BAR_PLAY = 1          // 3-Bar pattern (Bull->Bear->Bull exceeds)
};

//-----------------------------
// Inputs
//-----------------------------
input group "=== EMA Settings ==="
input ENUM_TIMEFRAMES TimeFrame = PERIOD_H1;

input group "=== Trading Hours ==="
input int StartHour   = 8;
input int StartMinute = 0;
input int EndHour     = 17;
input int EndMinute   = 0;

input group "=== Entry Pattern Settings ==="
input ENUM_ENTRY_PATTERN EntryPattern = PATTERN_3BAR_PLAY;
input ENUM_ENTRY_TIMING  EntryTiming  = ENTRY_ON_BREAK;
input bool RequirePriceAboveEMA       = true;
input int ConsecutiveBars             = 2;
input bool BarMustExceedPrevious      = true;

input group "=== Risk Management ==="
input double LotSize                 = 0.1;
input double RiskPercent             = 2.0;
input ENUM_SL_TYPE StopLossType      = SL_CONTEXT_BASED;
input double StopLossPoints          = 500;   // used if SL_FIXED_POINTS or as fallback
input ENUM_CONTEXT_CANDLE ContextCandle = CONTEXT_PREVIOUS;
input ENUM_CANDLE_PART   CandlePart     = CANDLE_FULL;
input double StopLossBuffer            = 20;  // points buffer beyond context level

input group "=== R-Multiple Targets and Management ==="
input double RMultipleTP            = 2.0;   // TP in R (e.g., 2R)
input double RMultipleBE            = 1.0;   // move SL to BE at 1R
input double RMultipleTrailStart    = 1.5;   // activate trailing at 1.5R
input double RMultipleTrailStep     = 0.5;   // trail step of 0.5R

input group "=== EMA Bias Settings ==="
input bool WaitForCrossDuringHours = true;

input group "=== System Settings ==="
input int MagicNumber = 123456;

//-----------------------------
// Globals
//-----------------------------
CTrade trade;
CPositionInfo position;
COrderInfo order;

int ema20Handle, ema200Handle;
double ema20[], ema200[];
bool emaBiasSet = false;
int currentBias = 0;
datetime lastBarTime = 0;
bool breakEvenSet = false;

int lastExceededCandleIndex = -1;
bool waitingForBreak = false;
double breakLevel = 0;
int breakDirection = 0;

// R-multiple management cache
double entryPrice = 0.0;
double initialSL  = 0.0;
double oneR       = 0.0;
double nextTrailTrigger = 0.0;

//+------------------------------------------------------------------+
//| Expert initialization function                                   |
//+------------------------------------------------------------------+
int OnInit()
{
    trade.SetExpertMagicNumber(MagicNumber);

    ema20Handle  = iMA(_Symbol, TimeFrame, 20, 0, MODE_EMA, PRICE_CLOSE);
    ema200Handle = iMA(_Symbol, TimeFrame, 200, 0, MODE_EMA, PRICE_CLOSE);

    if(ema20Handle == INVALID_HANDLE || ema200Handle == INVALID_HANDLE)
    {
        Print("Error creating EMA indicators");
        return(INIT_FAILED);
    }

    ArraySetAsSeries(ema20, true);
    ArraySetAsSeries(ema200, true);

    Print("EA initialized successfully");
    return(INIT_SUCCEEDED);
}

//+------------------------------------------------------------------+
//| Expert deinitialization function                                 |
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
    if(ema20Handle != INVALID_HANDLE)  IndicatorRelease(ema20Handle);
    if(ema200Handle != INVALID_HANDLE) IndicatorRelease(ema200Handle);
}

//+------------------------------------------------------------------+
//| Expert tick function                                             |
//+------------------------------------------------------------------+
void OnTick()
{
    if(!UpdateIndicators()) return;
    if(!IsTradingTime())    return;

    CheckEmaBias();
    ManagePositions();

    if(position.Select(_Symbol))
    {
        // Position open; skip new entries
        waitingForBreak = false;
        return;
    }

    if(EntryTiming == ENTRY_ON_CLOSE)
    {
        if(!IsNewBar()) return;
        CheckForEntry();
    }
    else // ENTRY_ON_BREAK
    {
        if(IsNewBar())
            CheckForBreakSetup();

        CheckForBreakEntry();
    }
}

//+------------------------------------------------------------------+
//| Check if new bar                                                 |
//+------------------------------------------------------------------+
bool IsNewBar()
{
    datetime currentBarTime = iTime(_Symbol, TimeFrame, 0);
    if(currentBarTime != lastBarTime)
    {
        lastBarTime = currentBarTime;
        return true;
    }
    return false;
}

//+------------------------------------------------------------------+
//| Update indicator values                                          |
//+------------------------------------------------------------------+
bool UpdateIndicators()
{
    if(CopyBuffer(ema20Handle, 0, 0, 10, ema20) < 0) return false;
    if(CopyBuffer(ema200Handle, 0, 0, 10, ema200) < 0) return false;
    return true;
}

//+------------------------------------------------------------------+
//| Check if within trading hours                                    |
//+------------------------------------------------------------------+
bool IsTradingTime()
{
    MqlDateTime dt;
    TimeToStruct(TimeCurrent(), dt);

    int currentMinutes = dt.hour * 60 + dt.min;
    int startMinutes   = StartHour * 60 + StartMinute;
    int endMinutes     = EndHour   * 60 + EndMinute;

    return (currentMinutes >= startMinutes && currentMinutes <= endMinutes);
}

//+------------------------------------------------------------------+
//| Check and set EMA bias                                           |
//+------------------------------------------------------------------+
void CheckEmaBias()
{
    static bool tradingHoursStarted = false;

    if(!IsTradingTime())
    {
        tradingHoursStarted = false;
        return;
    }

    if(!tradingHoursStarted)
    {
        tradingHoursStarted = true;

        if(!WaitForCrossDuringHours)
        {
            if(ema20[1] > ema200[1])
                currentBias = 1;
            else if(ema20[1] < ema200[1])
                currentBias = -1;

            emaBiasSet = true;
        }
    }

    if(WaitForCrossDuringHours || !emaBiasSet)
    {
        if(ema20[2] <= ema200[2] && ema20[1] > ema200[1])
        {
            currentBias = 1;
            emaBiasSet = true;
        }
        else if(ema20[2] >= ema200[2] && ema20[1] < ema200[1])
        {
            currentBias = -1;
            emaBiasSet = true;
        }
    }
}

//+------------------------------------------------------------------+
//| Manage existing positions (R-multiple BE/Trailing)               |
//+------------------------------------------------------------------+
void ManagePositions()
{
    if(!position.Select(_Symbol)) return;
    if(!UpdatePositionCache())    return;

    ENUM_POSITION_TYPE pt = (ENUM_POSITION_TYPE)position.PositionType();
    if(oneR <= 0) return;

    double bid   = SymbolInfoDouble(_Symbol, SYMBOL_BID);
    double ask   = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
    double price = (pt == POSITION_TYPE_BUY) ? bid : ask;

    // Break-even to entry at RMultipleBE
    if(RMultipleBE > 0 && !breakEvenSet)
    {
        double be_trigger = PriceAtR(pt, entryPrice, RMultipleBE, oneR);
        bool reached = (pt == POSITION_TYPE_BUY) ? (price >= be_trigger)
                                                 : (price <= be_trigger);
        if(reached)
        {
            double be_price = entryPrice;
            double currentSL = position.SL();
            bool canTighten = (currentSL == 0.0) ||
                              (pt == POSITION_TYPE_BUY && be_price > currentSL) ||
                              (pt == POSITION_TYPE_SELL && be_price < currentSL);
            if(canTighten)
            {
                if(ModifySL(NormalizeDouble(be_price, _Digits)))
                    breakEvenSet = true;
            }
        }
    }

    // Trailing stops in R
    if(RMultipleTrailStart > 0 && RMultipleTrailStep > 0)
    {
        double start = PriceAtR(pt, entryPrice, RMultipleTrailStart, oneR);
        bool trailActive = (pt == POSITION_TYPE_BUY) ? (price >= start)
                                                     : (price <= start);
        if(trailActive)
        {
            double progressedR = (pt == POSITION_TYPE_BUY) ? (price - entryPrice) / oneR
                                                           : (entryPrice - price) / oneR;

            double stepsBeyondStart = MathFloor((progressedR - RMultipleTrailStart) / RMultipleTrailStep);
            if(stepsBeyondStart < 0) stepsBeyondStart = 0;

            double intendedTriggerR = RMultipleTrailStart + stepsBeyondStart * RMultipleTrailStep;

            if(intendedTriggerR > nextTrailTrigger)
            {
                double protectR = intendedTriggerR - RMultipleTrailStep;
                if(protectR < 0) protectR = 0;

                double newSL = PriceAtR(pt, entryPrice, protectR, oneR);
                double currentSL = position.SL();
                bool tighten = (currentSL == 0.0) ||
                               (pt == POSITION_TYPE_BUY && newSL > currentSL) ||
                               (pt == POSITION_TYPE_SELL && newSL < currentSL);
                if(tighten)
                {
                    if(ModifySL(NormalizeDouble(newSL, _Digits)))
                        nextTrailTrigger = intendedTriggerR;
                }
            }
        }
    }
}

//+------------------------------------------------------------------+
//| Check for break setup                                            |
//+------------------------------------------------------------------+
void CheckForBreakSetup()
{
    if(!emaBiasSet || currentBias == 0) return;

    if(currentBias == 1)
    {
        if(Check3BarBullishSetup())
        {
            waitingForBreak = true;
            breakLevel = iHigh(_Symbol, TimeFrame, lastExceededCandleIndex);
            breakDirection = 1;
        }
    }
    else // currentBias == -1
    {
        if(Check3BarBearishSetup())
        {
            waitingForBreak = true;
            breakLevel = iLow(_Symbol, TimeFrame, lastExceededCandleIndex);
            breakDirection = -1;
        }
    }
}

//+------------------------------------------------------------------+
//| Check for break entry (market execution)                         |
//+------------------------------------------------------------------+
void CheckForBreakEntry()
{
    if(!waitingForBreak) return;

    double bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);
    double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);

    bool breakOccurred = false;

    if(breakDirection == 1 && ask > breakLevel)
    {
        breakOccurred = true;

        double sl   = CalculateStopLoss(ORDER_TYPE_BUY);
        double tp   = CalculateTakeProfit(ORDER_TYPE_BUY);
        double lots = CalculateLotSize(sl);

        if(trade.Buy(lots, _Symbol, 0, sl, tp, "3-Bar Break Buy"))
        {
            breakEvenSet = false;
            if(position.Select(_Symbol))
            {
                entryPrice = position.PriceOpen();
                initialSL  = position.SL();
                oneR = MathAbs(entryPrice - initialSL);
                nextTrailTrigger = 0.0;
            }
        }
    }
    else if(breakDirection == -1 && bid < breakLevel)
    {
        breakOccurred = true;

        double sl   = CalculateStopLoss(ORDER_TYPE_SELL);
        double tp   = CalculateTakeProfit(ORDER_TYPE_SELL);
        double lots = CalculateLotSize(sl);

        if(trade.Sell(lots, _Symbol, 0, sl, tp, "3-Bar Break Sell"))
        {
            breakEvenSet = false;
            if(position.Select(_Symbol))
            {
                entryPrice = position.PriceOpen();
                initialSL  = position.SL();
                oneR = MathAbs(entryPrice - initialSL);
                nextTrailTrigger = 0.0;
            }
        }
    }

    if(breakOccurred)
    {
        waitingForBreak = false;
        breakLevel = 0;
        breakDirection = 0;
    }
}

//+------------------------------------------------------------------+
//| Check for entry conditions                                       |
//+------------------------------------------------------------------+
void CheckForEntry()
{
    if(!emaBiasSet || currentBias == 0) return;

    if(currentBias == 1)
    {
        bool entryCondition = false;

        if(EntryPattern == PATTERN_ORIGINAL)
            entryCondition = CheckBullishEntry();
        else
            entryCondition = Check3BarBullishPattern();

        if(entryCondition)
        {
            double sl   = CalculateStopLoss(ORDER_TYPE_BUY);
            double tp   = CalculateTakeProfit(ORDER_TYPE_BUY);
            double lots = CalculateLotSize(sl);

            if(trade.Buy(lots, _Symbol, 0, sl, tp, "EMA Strategy Buy"))
            {
                breakEvenSet = false;
                if(position.Select(_Symbol))
                {
                    entryPrice = position.PriceOpen();
                    initialSL  = position.SL();
                    oneR = MathAbs(entryPrice - initialSL);
                    nextTrailTrigger = 0.0;
                }
            }
        }
    }
    else // currentBias == -1
    {
        bool entryCondition = false;

        if(EntryPattern == PATTERN_ORIGINAL)
            entryCondition = CheckBearishEntry();
        else
            entryCondition = Check3BarBearishPattern();

        if(entryCondition)
        {
            double sl   = CalculateStopLoss(ORDER_TYPE_SELL);
            double tp   = CalculateTakeProfit(ORDER_TYPE_SELL);
            double lots = CalculateLotSize(sl);

            if(trade.Sell(lots, _Symbol, 0, sl, tp, "EMA Strategy Sell"))
            {
                breakEvenSet = false;
                if(position.Select(_Symbol))
                {
                    entryPrice = position.PriceOpen();
                    initialSL  = position.SL();
                    oneR = MathAbs(entryPrice - initialSL);
                    nextTrailTrigger = 0.0;
                }
            }
        }
    }
}

//+------------------------------------------------------------------+
//| Check 3-Bar bullish pattern                                      |
//+------------------------------------------------------------------+
bool Check3BarBullishPattern()
{
    if(ema20[1] <= ema200[1]) return false;

    if(RequirePriceAboveEMA)
    {
        double close1 = iClose(_Symbol, TimeFrame, 1);
        if(close1 <= ema20[1]) return false;
    }

    double open1 = iOpen(_Symbol, TimeFrame, 1);
    double close1 = iClose(_Symbol, TimeFrame, 1);
    double high1 = iHigh(_Symbol, TimeFrame, 1);

    double open2 = iOpen(_Symbol, TimeFrame, 2);
    double close2 = iClose(_Symbol, TimeFrame, 2);
    double high2 = iHigh(_Symbol, TimeFrame, 2);

    double open3 = iOpen(_Symbol, TimeFrame, 3);
    double close3 = iClose(_Symbol, TimeFrame, 3);

    if(close3 > open3 && close2 < open2 && close1 > open1 && high1 > high2)
    {
        lastExceededCandleIndex = 2;
        return true;
    }

    return false;
}

//+------------------------------------------------------------------+
//| Check 3-Bar bearish pattern                                      |
//+------------------------------------------------------------------+
bool Check3BarBearishPattern()
{
    if(ema20[1] >= ema200[1]) return false;

    if(RequirePriceAboveEMA)
    {
        double close1 = iClose(_Symbol, TimeFrame, 1);
        if(close1 >= ema20[1]) return false;
    }

    double open1 = iOpen(_Symbol, TimeFrame, 1);
    double close1 = iClose(_Symbol, TimeFrame, 1);
    double low1 = iLow(_Symbol, TimeFrame, 1);

    double open2 = iOpen(_Symbol, TimeFrame, 2);
    double close2 = iClose(_Symbol, TimeFrame, 2);
    double low2 = iLow(_Symbol, TimeFrame, 2);

    double open3 = iOpen(_Symbol, TimeFrame, 3);
    double close3 = iClose(_Symbol, TimeFrame, 3);

    if(close3 < open3 && close2 > open2 && close1 < open1 && low1 < low2)
    {
        lastExceededCandleIndex = 2;
        return true;
    }

    return false;
}

//+------------------------------------------------------------------+
//| Check 3-Bar bullish setup                                        |
//+------------------------------------------------------------------+
bool Check3BarBullishSetup()
{
    if(ema20[1] <= ema200[1]) return false;

    if(RequirePriceAboveEMA)
    {
        double close1 = iClose(_Symbol, TimeFrame, 1);
        if(close1 <= ema20[1]) return false;
    }

    double open1 = iOpen(_Symbol, TimeFrame, 1);
    double close1 = iClose(_Symbol, TimeFrame, 1);
    double open2 = iOpen(_Symbol, TimeFrame, 2);
    double close2 = iClose(_Symbol, TimeFrame, 2);

    if(close2 > open2 && close1 < open1)
    {
        lastExceededCandleIndex = 1;
        return true;
    }

    return false;
}

//+------------------------------------------------------------------+
//| Check 3-Bar bearish setup                                        |
//+------------------------------------------------------------------+
bool Check3BarBearishSetup()
{
    if(ema20[1] >= ema200[1]) return false;

    if(RequirePriceAboveEMA)
    {
        double close1 = iClose(_Symbol, TimeFrame, 1);
        if(close1 >= ema20[1]) return false;
    }

    double open1 = iOpen(_Symbol, TimeFrame, 1);
    double close1 = iClose(_Symbol, TimeFrame, 1);
    double open2 = iOpen(_Symbol, TimeFrame, 2);
    double close2 = iClose(_Symbol, TimeFrame, 2);

    if(close2 < open2 && close1 > open1)
    {
        lastExceededCandleIndex = 1;
        return true;
    }

    return false;
}

//+------------------------------------------------------------------+
//| Check bullish entry (uses ConsecutiveBars only)                  |
//+------------------------------------------------------------------+
bool CheckBullishEntry()
{
    int bullishCount = 0;
    for(int i = 1; i <= ConsecutiveBars + 2; i++)
    {
        double open  = iOpen(_Symbol, TimeFrame, i);
        double close = iClose(_Symbol, TimeFrame, i);

        if(close > open)
            bullishCount++;
        else
            break;
    }

    if(bullishCount < ConsecutiveBars) return false;

    if(BarMustExceedPrevious)
    {
        double currentHigh = iHigh(_Symbol, TimeFrame, 1);

        for(int i = 2; i <= 10; i++)
        {
            double open  = iOpen(_Symbol, TimeFrame, i);
            double close = iClose(_Symbol, TimeFrame, i);

            if(close < open)
            {
                double bearishHigh = iHigh(_Symbol, TimeFrame, i);
                if(currentHigh > bearishHigh)
                {
                    lastExceededCandleIndex = i;
                    return true;
                }
                else
                {
                    return false;
                }
            }
        }
    }

    return true;
}

//+------------------------------------------------------------------+
//| Check bearish entry (uses ConsecutiveBars only)                  |
//+------------------------------------------------------------------+
bool CheckBearishEntry()
{
    int bearishCount = 0;
    for(int i = 1; i <= ConsecutiveBars + 2; i++)
    {
        double open  = iOpen(_Symbol, TimeFrame, i);
        double close = iClose(_Symbol, TimeFrame, i);

        if(close < open)
            bearishCount++;
        else
            break;
    }

    if(bearishCount < ConsecutiveBars) return false;

    if(BarMustExceedPrevious)
    {
        double currentLow = iLow(_Symbol, TimeFrame, 1);

        for(int i = 2; i <= 10; i++)
        {
            double open  = iOpen(_Symbol, TimeFrame, i);
            double close = iClose(_Symbol, TimeFrame, i);

            if(close > open)
            {
                double bullishLow = iLow(_Symbol, TimeFrame, i);
                if(currentLow < bullishLow)
                {
                    lastExceededCandleIndex = i;
                    return true;
                }
                else
                {
                    return false;
                }
            }
        }
    }

    return true;
}

//+------------------------------------------------------------------+
//| Calculate stop loss                                              |
//+------------------------------------------------------------------+
double CalculateStopLoss(ENUM_ORDER_TYPE orderType)
{
    double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
    double stopLoss = 0;

    if(StopLossType == SL_FIXED_POINTS)
    {
        double currentPrice = (orderType == ORDER_TYPE_BUY) ?
                              SymbolInfoDouble(_Symbol, SYMBOL_ASK) :
                              SymbolInfoDouble(_Symbol, SYMBOL_BID);

        double stopLossDistance = StopLossPoints * point;
        if(orderType == ORDER_TYPE_BUY)
            stopLoss = currentPrice - stopLossDistance;
        else
            stopLoss = currentPrice + stopLossDistance;
    }
    else // SL_CONTEXT_BASED
    {
        if(lastExceededCandleIndex == -1)
        {
            double currentPrice = (orderType == ORDER_TYPE_BUY) ?
                                  SymbolInfoDouble(_Symbol, SYMBOL_ASK) :
                                  SymbolInfoDouble(_Symbol, SYMBOL_BID);
            double stopLossDistance = StopLossPoints * point;
            return (orderType == ORDER_TYPE_BUY) ?
                   currentPrice - stopLossDistance :
                   currentPrice + stopLossDistance;
        }

        int candleIndexToUse = lastExceededCandleIndex;
        if(ContextCandle == CONTEXT_BEFORE_PREVIOUS)
            candleIndexToUse = lastExceededCandleIndex + 1;

        if(orderType == ORDER_TYPE_BUY)
        {
            double referenceLevel = 0;

            if(CandlePart == CANDLE_FULL)
                referenceLevel = iLow(_Symbol, TimeFrame, candleIndexToUse);
            else // CANDLE_BODY
            {
                double o  = iOpen(_Symbol, TimeFrame, candleIndexToUse);
                double c  = iClose(_Symbol, TimeFrame, candleIndexToUse);
                referenceLevel = MathMin(o, c);
            }

            stopLoss = referenceLevel - (StopLossBuffer * point);
        }
        else // SELL
        {
            double referenceLevel = 0;

            if(CandlePart == CANDLE_FULL)
                referenceLevel = iHigh(_Symbol, TimeFrame, candleIndexToUse);
            else // CANDLE_BODY
            {
                double o  = iOpen(_Symbol, TimeFrame, candleIndexToUse);
                double c  = iClose(_Symbol, TimeFrame, candleIndexToUse);
                referenceLevel = MathMax(o, c);
            }

            stopLoss = referenceLevel + (StopLossBuffer * point);
        }
    }

    double currentPrice = (orderType == ORDER_TYPE_BUY) ?
                          SymbolInfoDouble(_Symbol, SYMBOL_ASK) :
                          SymbolInfoDouble(_Symbol, SYMBOL_BID);
    double minStopLevelPoints = (double)SymbolInfoInteger(_Symbol, SYMBOL_TRADE_STOPS_LEVEL);
    double minStopLevel = minStopLevelPoints * point;

    if(orderType == ORDER_TYPE_BUY)
    {
        if(currentPrice - stopLoss < minStopLevel)
            stopLoss = currentPrice - minStopLevel;
    }
    else
    {
        if(stopLoss - currentPrice < minStopLevel)
            stopLoss = currentPrice + minStopLevel;
    }

    return NormalizeDouble(stopLoss, _Digits);
}

//+------------------------------------------------------------------+
//| Calculate lot size                                               |
//+------------------------------------------------------------------+
double CalculateLotSize(double stopLoss)
{
    if(RiskPercent <= 0.0) return LotSize;

    double balance = AccountInfoDouble(ACCOUNT_BALANCE);
    double riskAmount = balance * RiskPercent / 100.0;

    // Use bid as base
    double currentPrice = SymbolInfoDouble(_Symbol, SYMBOL_BID);
    double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);

    double stopLossPoints = MathAbs(currentPrice - stopLoss) / point;
    if(stopLossPoints <= 0.0) return LotSize;

    double tickValue = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_VALUE);
    double tickSize  = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_SIZE);
    if(tickSize <= 0.0) tickSize = point;

    double pipValue  = (tickSize != 0.0) ? (tickValue * point / tickSize) : 0.0;
    if(pipValue <= 0.0) return LotSize;

    double calculatedLots = riskAmount / (stopLossPoints * pipValue);

    double minLot  = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN);
    double maxLot  = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX);
    double lotStep = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);

    if(lotStep <= 0.0) lotStep = 0.01;

    calculatedLots = MathMax(calculatedLots, minLot);
    calculatedLots = MathMin(calculatedLots, maxLot);
    calculatedLots = NormalizeDouble(calculatedLots / lotStep, 0) * lotStep;

    return calculatedLots;
}

//+------------------------------------------------------------------+
//| Calculate take profit (R-multiple)                               |
//+------------------------------------------------------------------+
double CalculateTakeProfit(ENUM_ORDER_TYPE orderType)
{
    double entry = (orderType == ORDER_TYPE_BUY) ? SymbolInfoDouble(_Symbol, SYMBOL_ASK)
                                                 : SymbolInfoDouble(_Symbol, SYMBOL_BID);
    double sl    = CalculateStopLoss(orderType);
    double r     = MathAbs(entry - sl);
    if(r <= 0.0) return 0.0;

    double tp = (orderType == ORDER_TYPE_BUY) ? entry + RMultipleTP * r
                                              : entry - RMultipleTP * r;
    return NormalizeDouble(tp, _Digits);
}

//+------------------------------------------------------------------+
//| Helpers for R-multiple management                                |
//+------------------------------------------------------------------+
double ComputeOneR(ENUM_POSITION_TYPE pos_type, double entry, double sl)
{
    return MathAbs(entry - sl);
}

double PriceAtR(ENUM_POSITION_TYPE pos_type, double entry, double r_multiple, double one_r)
{
    if(pos_type == POSITION_TYPE_BUY)
        return entry + r_multiple * one_r;
    else
        return entry - r_multiple * one_r;
}

bool UpdatePositionCache()
{
    if(!position.Select(_Symbol)) return false;
    entryPrice = position.PriceOpen();
    initialSL  = position.SL();
    ENUM_POSITION_TYPE pt = (ENUM_POSITION_TYPE)position.PositionType();
    double sl_use = initialSL;

    if(sl_use == 0.0)
    {
        sl_use = (pt == POSITION_TYPE_BUY) ? CalculateStopLoss(ORDER_TYPE_BUY)
                                           : CalculateStopLoss(ORDER_TYPE_SELL);
    }
    oneR = ComputeOneR(pt, entryPrice, sl_use);
    return true;
}

bool ModifySL(double new_sl)
{
    if(!position.Select(_Symbol)) return false;
    double tp = position.TP();
    return trade.PositionModify(_Symbol, new_sl, tp);
}
//+------------------------------------------------------------------+



