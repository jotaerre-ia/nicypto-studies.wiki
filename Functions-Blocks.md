initbar = 1 //input(2)

R1 = highest(high[initbar],res_lenght)
B_R1 = -highestbars(high[initbar],res_lenght)
L1 = lowest(low[B_R1 + 1],res_lenght)
B_L1 = -lowestbars(low[B_R1 + 1],res_lenght) + B_R1

R2 = highest(high[B_L1 + 1],res_lenght)
B_R2 = -highestbars(high[B_L1 + 1],res_lenght) + B_L1
L2 = lowest(low[B_R2],res_lenght)
B_L2 = -lowestbars(low[B_R2],res_lenght) + B_R2

R3 = highest(high[B_L2+1], res_lenght)
B_R3 = -highestbars(high[B_L2+1], res_lenght) + B_L2
L3 = lowest(low[B_R3 + 1], res_lenght)
B_L3 = -lowestbars(low[B_R3 + 1], res_lenght) + B_R3

long = crossover(close, R1) and crossover(close, R2) and crossover(close, R3)
short = crossunder(close, L1) and crossunder(close, L2) and crossunder(close, L3)

buy = long
sell = short

alertcondition(long or short, title='Lateralization breakout', message='BREAKOUT NOW')

## 
### Setting for indicate if a candle is a Spike candle.

    // Some value
    midPoint = ((high + low)/2)
    candleArrow = iff(close >= midPoint, 1, -1) // Body less than 50% of the candle +50% -> UP, -50% -> DOWN


    highLowLength = input(title="-------------------- HIGH/LOW PARAM ---------------", type=input.integer, defval=4)

    // Função para descobrir fundo
    lastBottom(_length) =>
        last = lowest(low, _length)
        last

    lastTop(_length) =>
        last = highest(high, _length)
        last
        
    top = lastTop(highLowLength)
    bottom = lastBottom(highLowLength)


## Candle - Candle spike
### Setting for indicate if a candle is a Spike candle.

    //////////////////// CANDLE SPIKE ///////////////////////////
    show_spike = input(title="-------------------- SPIKE CANDLE PARAM ---------------", type=input.bool, defval=false)
    spikeClose= input(title="Close Sure", defval=0.8, type = input.float)
    spikeOpen= input(title="Open Sure", defval=0.6, type = input.float)

    candleIsSpike(_openPerc, _closePerc) =>
        spikeSide = 0
        candleSize = abs(high - low)
        if(candleArrow == 1)
            if(((abs(high - open) / candleSize) < (1 - _openPerc)) and ((abs(high - close) / candleSize) < (1 - _closePerc)))
                spikeSide := 1
        else if(candleArrow == -1)
            if(((abs(open - low) / candleSize) < (1 - _openPerc)) and ((abs(close - low) / candleSize) < (1 - _closePerc)))
                spikeSide := -1
        spikeSide

    spike = candleIsSpike(spikeOpen,spikeClose)
    plotarrow(iff(show_spike, spike, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________



## Candle - Candle sure parameter
### Setting for indicate if the candle has sure of direction

    //////////////////// CANDLE SURE ///////////////////////////
    show_sure_candle = input(title="-------------------- SURE CANDLE PARAM ---------------", type=input.bool, defval=false)
    candleSure(_surePerc, _index) =>
        sureSide = 0
        sure = false
        candleSize = high[_index] - low[_index]
        if(close[_index] >= midPoint[_index])
            if((candleSize*(1-_surePerc)) > (high[_index]-close[_index]))
                sureSide := 1
        if(close[_index] < midPoint[_index])
            if((candleSize*(1-_surePerc)) > (close[_index]-low[_index]))
                sureSide := -1
        sureSide

    sure = candleSure(0.7, 0)
    plotarrow(iff(show_sure_candle, sure, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________

## Candle - Candle Volume strength parameter
### Setting for a strong candle in this timeframe based on OHLC and Volume

    //////////////////// CANDLE VOLUME ///////////////////////////
    show_volume_candle = input(title="-------------------- VOLUME CANDLE PARAM ---------------", type=input.bool, defval=false)
    candleVolume(_volumePerc, _index) =>
        volumeSide = 0
        isVolume = volume[_index] > (sum(volume[_index + 1], 4)/4)*_volumePerc
        if(isVolume and close[_index] > midPoint[_index])
            volumeSide := 1
        if(isVolume and close[_index] < midPoint[_index])
            volumeSide := -1
        volumeSide

    volumeDir = candleVolume(2, 0)
    plotarrow(iff(show_volume_candle, volumeDir, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________


## Candle - Candle price strength parameter
### Setting for a strong candle in this timeframe based on OHLC only

    //////////////////// CANDLE STRENGTH ///////////////////////////
    show_strength_candle = input(title="-------------------- STRENGTH CANDLE PARAM ---------------", type=input.bool, defval=false)
    candleStrength(_strengthPerc) =>
        strengthSide = 0
        isVolume = volume > (sum(volume, 4)/4)*_strengthPerc
        if(isVolume and close > midPoint)
            strengthSide := 1
        if(isVolume and close < midPoint)
            strengthSide := -1
        strengthSide

    strength = candleStrength(1.7)
    plotarrow(iff(show_strength_candle, strength, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________

## Pattern - 3 candles pattern
### Pattern signal every time the has 3 consecutives bars in 1 direction

    ////////////////// PATTERN 3 BACK CANDLES ///////////////////////////
    show_three_back = input(title="-------------------- TREE BACK PARAM ---------------", type=input.bool, defval=false)

    patternThreeBack() =>

        patternSide = 0

        if((open[0]>close[0]) and (open[1]>close[1]) and (open[2]>close[2]))
            patternSide := 1
        if((open[0]<close[0]) and (open[1]<close[1]) and (open[2]<close[2]))
            patternSide := -1
            
        patternSide
        
    threeBack = patternThreeBack()
    plotarrow(iff(show_three_back, threeBack, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________


## Pattern - Reverse based 2 strong candles
### Reverse pattern using exastion of 2 candles with volume

    //////////////////// PATTERN STOP GOING 2 CANDLES ///////////////////////////
    show_stopGoing2_candles = input(title="-------------------- STOP GOING 2 CANDLES PARAM ---------------", type=input.bool, defval=false)
    patternStopGoing(_volumePerc) =>

        patternSide = 0
        isVolume = (volume + volume[1]) > (sum(volume[2], 2))*_volumePerc
        if(isVolume and (candleArrow == -1) and (candleArrow[1] == -1))
            patternSide := 1
        if(isVolume and (candleArrow == 1) and (candleArrow[1] == 1))
            patternSide := -1
        patternSide
        
    stopGoing2Side = patternStopGoing(2)
    plotarrow(iff(show_stopGoing2_candles, stopGoing2Side, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________

## Pattern - Reverse based in HIGH/LOW
### Reverse pattern using HIGH breakout and LOW breakout

    //////////////////// REVERSE CANDLE ///////////////////////////
    show_reverse = input(title="-------------------- REVERSE PATTERN PARAM ---------------", type=input.bool, defval=false)
    reverseCandle() =>
        reverseSide = 0
        
        if((high[3] > high[2])  and (high[2] > high[1]) and (high[0] > high[1]))
            reverseSide := 1
            
        if((low[3] < low[2]) and(low[2] < low[1]) and (low[0] < low[1]))
            reverseSide := -1
        
        reverseSide

    reverse = reverseCandle()
    plotarrow(iff(show_reverse, reverse, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________


## Region - Reverse MA and RSI
### Potencial reverse region using MA and RSI

    //////////////////// REVERSE REGION ///////////////////////////
    showReverseRegion = input(title="-------------------- REVERSE REGION PARAM ---------------", type=input.bool, defval=false)
    maReverseLength = input(title="MA Length", defval=10, type = input.integer )
    rsiReverseLength = input(title="RSI Length", defval=6, type = input.integer )
    reverseThreshold = input(title="Treshhold", defval=30, type = input.integer )


    calcReverseRegion(hma_length, rsi_length, threshold) =>
        reverseSide = 0
        
        maRegion = hma(close, hma_length)
        rsiRegion = rsi(maRegion, rsi_length)
        
        if(rsiRegion > (100 - threshold))
            reverseSide := -1
        else if(rsiRegion < (threshold))
            reverseSide := 1

    reverseRegion = calcReverseRegion(maReverseLength, rsiReverseLength, reverseThreshold)

    regionColor = iff(reverseRegion == -1, color.red, iff(reverseRegion == 1, color.green, color.white))
    bgcolor(regionColor, 70)
    //plotarrow(iff(showReverseRegion, reverseSide, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)

    //_____________________________________________________________

## Region - Trend TRIX
### Potencial trend region based in MAs

    ////////////////// TRIX ///////////////////////////
    show_trix_ma = input(title="-------------------- TRIX MA PARAM ---------------", type=input.bool, defval=false)
    trixMa_length = input(title="Trix MA Length", defval=9, type = input.integer )

    trixCalc(_length) =>
        trixSide = 0
        trixValue = 10000 * change(ema(ema(ema(log(close), _length), _length), _length))
        if((trixValue[0] > trixValue[1]))
            trixSide := 1
        if((trixValue[0] < trixValue[1]))
            trixSide := -1
        trixSide
        
    trixMa = trixCalc(trixMa_length)
    trixColor = iff((trixMa == -1), color.red, iff((trixMa == 1), color.green, color.white))
    //bgcolor(trixColor, 70)
    //plotarrow(iff(show_trix_ma, trixMa, 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________


## Simple MA Filter
### Function to filter BUY or SELL orders 

    //********************************************************* SIMPLE MA FILTER ************************************************************
    // INPUTS
    enable_simple_ma_filter = input(title="--------------- Enable MA Filter ---------------", defval=false, type = input.bool )
    simple_ma_filter_lenght = input(title="Time", defval=20, type = input.integer )
    // VARIABLES

    // FUNCTIONS

    // APPLICATION
    if(enable_simple_ma_filter)
        buy := buy and (close > sma(close, simple_ma_filter_lenght))
        sell := sell and (close < sma(close, simple_ma_filter_lenght))
    //_______________________________________________________________________________________________________________________________________

***

## Asset Compare
### Function to compare current asset with other asset

    //********************************************************** COMPARE FILTER *************************************************************
    // INPUTS
    enable_market_compare = input(title="--------------- Enable Market Compare ---------------", defval=false, type = input.bool )
    //simple_ma_filter_lenght = input(title="Time", defval=20, type = input.integer)
    // VARIABLES
    ex_sma20 = sma(close, 20)
    ex_sma8 = sma(close, 8)
    sma20 = security("WDO1!", "15", ex_sma20, lookahead=barmerge.lookahead_off)
    sma8 = security("WDO1!", "15", ex_sma8, lookahead=barmerge.lookahead_off)
    // FUNCTIONS

    // APPLICATION
    if(enable_market_compare)
        buy := buy and (sma8[0] > sma8[1]) and (sma20[0] > sma20[1])
        sell := sell and (sma8[0] < sma8[1]) and (sma20[0] < sma20[1])
    //_______________________________________________________________________________________________________________________________________

***

## Filter - Date Filter
### Function to filter BUY or SELL in a date window

    //********************************************************** DATE FILTER ****************************************************************
    // INPUTS
    enable_date_filter = input(title="--------------- Enable Date Filter ---------------", type=input.bool, defval=false)
    fromMonth = input(defval = 1,    title = "From Month",      type = input.integer, minval = 1, maxval = 12)
    fromDay   = input(defval = 1,    title = "From Day",        type = input.integer, minval = 1, maxval = 31)
    fromYear  = input(defval = 2020, title = "From Year",       type = input.integer, minval = 2015)
    thruMonth = input(defval = 4,    title = "Thru Month",      type = input.integer, minval = 1, maxval = 12)
    thruDay   = input(defval = 1,    title = "Thru Day",        type = input.integer, minval = 1, maxval = 31)
    thruYear  = input(defval = 2020, title = "Thru Year",       type = input.integer, minval = 2100)
    showDate  = input(defval = true, title = "Show Date Range", type = input.bool)

    // VARIABLES
    start     = timestamp(fromYear, fromMonth, fromDay, 00, 00)        // backtest start window
    finish    = timestamp(thruYear, thruMonth, thruDay, 23, 59)        // backtest finish window

    // FUNCTIONS
    inDate()  => time >= start and time <= finish ? true : false       // create function "within window of time"

    // APPLICATION
    if(enable_date_filter)
        buy := buy and inDate()            // Just buy if is in the day.
        sell := sell and inDate()          // Just sell if is in the day.
    //______________________________________________________________________________________________________________________________________

***

## Filter - Time
### Function to filter BUY or SELL in a time window

    //********************************************************** TIME FILTER ****************************************************************
    // INPUTS
    enable_time_filter = input(title="--------------- Enable time Filter ---------------", type=input.bool, defval=false)
    window = input(title="Time", defval="0900-1700:23456", options=["0900-1700:23456","0900-1000", "1000-1200", "1200-1300", "1300-1700"])

    // VARIABLES
    t = time(timeframe.period, window)
    // FUNCTIONS
    inTime()  => not na(t)

    // APPLICATION
    if(enable_time_filter)
        buy := buy and inTime()             // Just buy if is in the day.
        sell := sell and inTime()           // Just sell if is in the day.

    paintColor = inTime()

    bgcolor(inTime() ? color.blue : color.white, transp=70)
    //_______________________________________________________________________________________________________________________________________

***

## Strategy Entry
### Function entry in a new trade

    //********************************************************** STRATEGY ENTRY *************************************************************
    // INPUTS
    enable_offset = input(title="Enable Offset", defval=false, type = input.bool)
    //enable_pyramiding = input(title="Enable Offset", defval=false, type = input.bool)
    offset_value= input(title="Enable Offset", defval=5.0, type = input.float)
    enable_buy = input(title="Enable Buy", defval=true, type=input.bool)
    enable_sell = input(title="Enable Sell", defval=true, type=input.bool)
    invert = input(title="Invert", type=input.bool, defval=false)
    // APPLICATION
    buy := buy and enable_buy
    sell := sell and enable_sell

    if(invert)              // Invert singnal if checked
        e = buy
        buy := sell
        sell := e

    buy := buy and not (strategy.position_size > 0) //and not (strategy.position_size < 0)
    sell := sell and not (strategy.position_size < 0) //and not (strategy.position_size > 0) 
    // EXECUTION
    if (buy and not enable_offset)
        strategy.entry("buy", strategy.long) // enter long by market
    if (sell and not enable_offset)
        strategy.entry("sell", strategy.short) // enter short by market
    if (buy and enable_offset)
        strategy.entry("buy", strategy.long, stop = close - offset_value) // enter buy limit
    if (sell and enable_offset)
        strategy.entry("sell", strategy.short, stop = close + offset_value) // enter sell limit
    //_______________________________________________________________________________________________________________________________________

***

## Strategy Exit
### Function exit from a trade if it exists

    //************************************************************** EXIT *******************************************************************
    // INPUTS
    enable_exit = input(title="--------------- Enable Exit ---------------", defval=false, type = input.bool)
    exit_type = input(title="Type of close", defval="ticks", options=["ticks", "bars"])
    qty_entry = input(title="N Contracts Entry", defval=1, type=input.float, minval=0, maxval=90000)
    tp = input(title="Take Profit", defval=2800, type=input.float, minval=0, maxval=90000)
    sl = input(title="Stop Loss", defval=2500, type=input.float, minval=0, maxval=90000)
    trail_stop = input(title="Trailing Stop", defval=true, type=input.bool)
    trail_trigger = input(title="Trail Trigger (ticks)", defval=2000, type=input.float, minval=1, maxval=90000)
    trail_offset = input(title="Trail Offset (ticks)", defval=1400, type=input.float, minval=0.0, maxval=90000)

    if(buy and enable_exit)

        if(exit_type=="ticks")
            t_points = iff(trail_stop, trail_trigger, na)
            t_offset = iff(trail_stop, trail_offset, na)
            strategy.exit("exit", "buy", qty=qty_entry, profit = tp, loss = sl, trail_points = t_points, trail_offset = t_offset)
        
        if(exit_type=="%")
            a = 2
        
    if(sell and enable_exit)

        if(exit_type=="ticks")
            t_points = iff(trail_stop, trail_trigger,na)
            t_offset = iff(trail_stop, trail_offset, na)
            strategy.exit("exit", "sell", qty=qty_entry, profit = tp, loss = sl,trail_points = t_points, trail_offset = t_offset)
        
        if(exit_type=="%")
            b = 2
    //_______________________________________________________________________________________________________________________________________

***

## Create Alert
### Function to create alert for strategy entry

    //************************************************************* ALERT *******************************************************************
    // INPUTS
    enable_alert = input(title="Enable Alert", defval=false, type = input.bool)
    // APPLICATION
    alertcondition(enable_alert and buy, title='RECOMENDAÇÃO', message='COMPRA')
    alertcondition(enable_alert and sell, title='RECOMENDAÇÃO', message='VENDA')
    //_______________________________________________________________________________________________________________________________________



## Create Alert
### Function to create alert for strategy entry

    //************************************************************* ALERT *******************************************************************
    // INPUTS
    enable_alert = input(title="Enable Alert", defval=false, type = input.bool)
    // APPLICATION
    alertcondition(enable_alert and buy, title='RECOMENDAÇÃO', message='COMPRA')
    alertcondition(enable_alert and sell, title='RECOMENDAÇÃO', message='VENDA')
    //_______________________________________________________________________________________________________________________________________


## RSI Filter Block

### 2 Filter based in RSI indicator

    //********************************************************** SIMPLE RSI FILTER ****************************************************************
    // INPUTS
    enable_rs1 = input(title="-------------------- ENABLE RSI 1 FILTER ---------------", type=input.bool, defval=false)
    rs1_source = input(title="RSI 1 Source", type=input.source, defval=close)
    rs1_length = input(title="RSI 1 Length", defval=50, type = input.integer )
    rs1_threshold  = input(title="RSI 1 Border Distance", defval=40, type = input.integer )
    rs1_method = input(title="RSI 1 Method", defval="Above/Below", options=["Above/Below", "MA Rising/Falling"])

    enable_rs2 = input(title="-------------------- ENABLE RSI 2 FILTER ---------------", type=input.bool, defval=false)
    rs2_source = input(title="RSI 2 Source", type=input.source, defval=close)
    rs2_length = input(title="RSI 2 Length", defval=90, type = input.integer )
    rs2_threshold  = input(title="RSI 1 Border Distance", defval=40, type = input.integer )
    rs2_method = input(title="RSI 2 Method", defval="Above/Below", options=["Above/Below", "MA Rising/Falling"])

    // VARIABLES
    rs1_filter = 0.0
    rs2_filter = 0.0
    // FUNCTIONS

    // // APPLICATION
    rs1_filter := rsi(rs1_source, rs1_length)
    rs2_filter := rsi(rs2_source, rs2_length)

    rsiMa1 = hma(rs1_filter, 3)
    rsiMa2 = hma(rs2_filter, 3)

    if(enable_rs1)
        if(rs1_method == "Above/Below")
            buy := buy and (rs1_filter < rs1_threshold)
            sell := sell and (rs1_filter > (100-rs1_threshold))
        if(rs1_method == "MA Rising/Falling")
            buy := buy and (rsiMa1 > rsiMa1[1] )
            sell := sell and (rsiMa1 < rsiMa1[1] )
            
    if(enable_rs2)
        if(rs2_method == "Above/Below")
            buy := buy and (rs2_filter < rs2_threshold)
            sell := sell and (rs2_filter > (100-rs2_threshold))
        if(rs2_method == "MA Rising/Falling")
            buy := buy and (rsiMa2 > rsiMa2[1])
            sell := sell and (rsiMa2 < rsiMa2[1])

    //_______________________________________________________________________________________________________________________________________

## Filter - Bollinger Bands Filter

### 2 Filter based in Bollinger Bands

    //******************************************** BOLLINGER BANDS FILTER (Just for Cryptos) *************************************************
    // INPUTS
    // BB Filter 1 Parameters
    bb_enable_f1 = input(title=" Enable BB Filter 1", defval=false, type = input.bool )
    bb_symbol_f1 = input(title="BB Filter 1 Symbol ", defval="BTCUSDT", type = input.symbol, group = "Bollinger Bands Filter 1" )
    bb_tf_f1 = input(title="BB Filter 1 Time Frame", defval="15", options=["15", "60", "240", "D"] , group = "Bollinger Bands Filter 1" )
    bb_type_f1 = input(title="BB Filter 1 Type", defval="sma", options=["ema", "sma", "wma", "rma", "hma"], group = "Bollinger Bands Filter 1" )
    bb_source_f1 = input(title="BB Filter 1 Source", type=input.source, defval=close, group = "Bollinger Bands Filter 1" )
    bb_length_f1 = input(title="BB Filter 1 Length", defval=50, type = input.integer, group = "Bollinger Bands Filter 1"  )
    bb_mult_f1 = input(title="BB Filter 1 Dev", defval=1.8, type = input.float, group = "Bollinger Bands Filter 1"  )
    show_bb_f1 = input(title="Show BB Filter 1", defval=false, type = input.bool, group = "Bollinger Bands Filter 1"  )

    // BB Filter 2 Parameters
    bb_enable_f2 = input(title=" Enable BB Filter 2", defval=false, type = input.bool )
    bb_symbol_f2 = input(title="BB Filter 1 Symbol ", defval="BTCUSDT", type = input.symbol, group = "Bollinger Bands Filter 2"  )
    bb_tf_f2 = input(title="BB Filter 1 Time Frame", defval="15", options=["15", "60", "240", "D"] , group = "Bollinger Bands Filter 2")
    bb_type_f2 = input(title="BB Filter 2 Type", defval="sma", options=["ema", "sma", "wma", "rma", "hma"], group = "Bollinger Bands Filter 2")
    bb_source_f2 = input(title="BB Filter 2 Source", type=input.source, defval=close, group = "Bollinger Bands Filter 2")
    bb_length_f2 = input(title="BB Filter 2 Length", defval=80, type = input.integer, group = "Bollinger Bands Filter 2" )
    bb_mult_f2 = input(title="BB Filter 2 Dev", defval=1.8, type = input.float , group = "Bollinger Bands Filter 2")
    show_bb_f2 = input(title="Show BB Filter 2", defval=false, type = input.bool, group = "Bollinger Bands Filter 2" )

    // Calc BB Filter 1
    bb_source_symbol_f1 = security(bb_symbol_f1, bb_tf_f1, bb_source_f1)
    expr_f1 = calcMa("sma", close, bb_length_f1)
    basis_f1 = security(bb_symbol_f1, bb_tf_f1, expr_f1, lookahead = barmerge.lookahead_on)
    stdev_f1 = security(bb_symbol_f1, bb_tf_f1, stdev(close, bb_length_f1), lookahead = barmerge.lookahead_on)
    dev_f1 = bb_mult_f1 * stdev_f1
    upper_f1 = basis_f1 + dev_f1
    lower_f1 = basis_f1 - dev_f1

    plot(basis_f1, title="BB Filter 1 - MA", display = display.none)
    plot(upper_f1, title="BB Filter 1 - UPPER", display = display.none)
    plot(lower_f1, title="BB Filter 1 - LOWER", display = display.none)

    // Calc BB Filter 2
    bb_source_symbol_f2 = security(bb_symbol_f2, bb_tf_f2, bb_source_f2)
    expr_f2 = calcMa("sma", close, bb_length_f2)
    basis_f2 = security(bb_symbol_f2, bb_tf_f2, expr_f2, lookahead = barmerge.lookahead_on)
    stdev_f2 = security(bb_symbol_f2, bb_tf_f2, stdev(close, bb_length_f2), lookahead = barmerge.lookahead_on)
    dev_f2 = bb_mult_f2 * stdev_f2
    upper_f2 = basis_f2 + dev_f2
    lower_f2 = basis_f2 - dev_f2

    plot(basis_f1, title="BB Filter 2 - MA", display = display.none)
    plot(upper_f1, title="BB Filter 2 - UPPER", display = display.none)
    plot(lower_f1, title="BB Filter 2 - LOWER", display = display.none)

    // Filter 1 Direction
    bb_filter1_direction = 0
    bb_filter1_direction := nz(bb_filter1_direction[1])
    if(crossover(bb_source_symbol_f1, lower_f1))
        bb_filter1_direction := 1
    if(crossunder(bb_source_symbol_f1, upper_f1))
        bb_filter1_direction := -1  
        
    // Filter 1 Direction
    bb_filter2_direction = 0
    bb_filter2_direction := nz(bb_filter2_direction[1])
    if(crossover(bb_source_symbol_f2, lower_f2))
        bb_filter2_direction := 1
    if(crossunder(bb_source_symbol_f2, upper_f2))
        bb_filter2_direction := -1

    if(bb_enable_f1)
        buy := buy and (bb_filter1_direction == 1)
        sell := sell and (bb_filter1_direction == -1)
            
    if(bb_enable_f2)
        buy := buy and (bb_filter2_direction == 1)
        sell := sell and (bb_filter2_direction == -1)

    bgcolor(((bb_filter1_direction == 1) ? color.green : color.red), transp = 70, title='Bollinger Bands Filter 1')
    bgcolor(((bb_filter2_direction == 1) ? color.green : color.red), transp = 70, title='Bollinger Bands Filter 2')

    //_______________________________________________________________________________________________________________________________________


## Filter - MA

### 3 Filter based in MAs

    //********************************************************** SIMPLE MA FILTER ****************************************************************
    // INPUTS
    enable_ma1 = input(title="-------------------- ENABLE MA 1 FILTER ---------------", type=input.bool, defval=false)
    ma1_type = input(title="MA 1 Type", defval="hma", options=["ema", "sma", "wma", "rma", "hma"])
    ma1_source = input(title="MA 1 Source", type=input.source, defval=close)
    ma1_length = input(title="MA 1 Length", defval=115, type = input.integer )
    ma1_method = input(title="MA 1 Method", defval="BuyAbove/SellBelow", options=["BuyAbove/SellBelow", "SellAbove/BuyBelow", "Rising/Falling"])
    show_ma1 = input(title=" Show MA 1 ", defval=false, type = input.bool )


    enable_ma2 = input(title="-------------------- ENABLE MA 2 FILTER ---------------", type=input.bool, defval=false)
    ma2_type = input(title="MA 2 Type", defval="ema", options=["ema", "sma", "wma", "rma", "hma"])
    ma2_source = input(title="MA 2 Source", type=input.source, defval=close)
    ma2_length = input(title="MA 2 Length", defval=90, type = input.integer )
    ma2_method = input(title="MA 2 Method", defval="BuyAbove/SellBelow", options=["BuyAbove/SellBelow", "SellAbove/BuyBelow", "Rising/Falling"])
    show_ma2 = input(title=" Show MA 2 ", defval=false, type = input.bool )

    enable_ma3 = input(title="-------------------- ENABLE MA 3 FILTER ---------------", type=input.bool, defval=false)
    ma3_type = input(title="MA 3 Type", defval="ema", options=["ema", "sma", "wma", "rma", "hma"])
    ma3_source = input(title="MA 3 Source", type=input.source, defval=close)
    ma3_length = input(title="MA 3 Length", defval=160, type = input.integer )
    ma3_method = input(title="MA 3 Method", defval="BuyAbove/SellBelow", options=["BuyAbove/SellBelow", "SellAbove/BuyBelow", "Rising/Falling"])
    show_ma3 = input(title=" Show MA 3 ", defval=false, type = input.bool )

    // VARIABLES
    ma1_filter = 0.0
    ma2_filter = 0.0
    ma3_filter = 0.0
    // FUNCTIONS


    // // APPLICATION
    ma1_filter := calcMa(ma1_type, ma1_source, ma1_length)
    ma2_filter := calcMa(ma2_type, ma2_source, ma2_length)
    ma3_filter := calcMa(ma3_type, ma3_source, ma3_length)

    if(enable_ma1)
        buy := buy and (ApplyFilterMethod(ma1_filter, close, "buy", ma1_method))
        sell := sell and (ApplyFilterMethod(ma1_filter, close, "sell", ma1_method))
        
    if(enable_ma2)
        buy := buy and (ApplyFilterMethod(ma2_filter, close, "buy", ma2_method))
        sell := sell and (ApplyFilterMethod(ma2_filter, close, "sell", ma2_method))
        
    if(enable_ma3)
        buy := buy and (ApplyFilterMethod(ma3_filter, close, "buy", ma3_method))
        sell := sell and (ApplyFilterMethod(ma3_filter, close, "sell", ma3_method))

    // plot(editable = enable_ma1, )
    //_______________________________________________________________________________________________________________________________________


## Indicator - CANDLE MASS CENTER

### CALCULATE THE CANDLE MASS CENTER


    ////////////////// MASS CENTER ///////////////////////////
    show_mass_center_cross = input(title="-------------------- MASS CANDLE PARAM ---------------", type=input.bool, defval=false)
    mass_center_length = input(title="Mass Center Length", defval=9, type = input.integer )
    mc_ma_type = input(title="Fast MA Type", defval="ema", options=["ema", "sma", "wma", "rma", "hma"])
    mc_ma_length = input(title="Ma Length", defval=15, type = input.integer )

    ema1 = calcMa(mc_ma_type,close, mc_ma_length)


    massCenter1() =>

        massCenter = (open + close)/2


    massCenter2() =>

        highHighDiff =  (high - high[1])
        lowLowDiff = (low - low[1])
        candleBodyDiff = ((close-open))/2
        closeEmaDiff = close - ema1
        
        priceCenter = (((high+low)/2) + (2*(open+close)/2))/3

        center = priceCenter + (highHighDiff + lowLowDiff + candleBodyDiff + closeEmaDiff)/4

        massCenterMa = (hma(center, mc_ma_length)*2 + hma(center, mc_ma_length*2)*2)/4

    mass1 = massCenter1()
    mass2 = massCenter2()

    //massObv = sum((change(massCenter) * volumeCenter), 200)

    // plot(mass1, color = color.black)
    // plot(mass2, color = color.red)
    //plot(massObv, color = color.black)

    mc_crossUp = crossover(mass1, mass2)
    mc_crossDown = crossunder(mass1, mass2)
        
    // trixMa = trixCalc(mass_center_length)
    // trixColor = iff((trixMa == -1), color.red, iff((trixMa == 1), color.green, color.white))
    // bgcolor(trixColor, 70)
    
    plotarrow(iff(show_mass_center_cross, iff(mc_crossUp, 1,iff(mc_crossDown, -1, 0) ), 0), colorup=color.green, colordown=color.red, transp=20, offset=0)
    //_____________________________________________________________


## Strategy - Candle Cross MA

### Price Crossing MA generates signals of BUY or SELL

    //********************************************************** Candle Cross MA ************************************************************
    candleMa_enable = input(title="-------------------- CANDLE CROSS MA STRATEGY PARAM ---------", type=input.bool, defval=true)
    candleMa_type = input(title="MA Type", defval="ema", options=["ema", "sma", "wma", "rma", "hma"])
    candleMa_source = input(title="MA Source", type=input.source, defval=close)
    candleMa_length = input(title="MA Length", defval=10, type = input.integer )

    candleMa = calcMa(candleMa_type, candleMa_source, candleMa_length)

    //_______________________________________________________________________________________________________________________________________


## Strategy - 2 MA Strategy

### MA1 Crossing MA2 generates signals of BUY or SELL

    //********************************************************** 2 MA Strategy ****************************************************************
    enable_ma_entry = input(title="-------------------- MA STRATEGY PARAM ---------------", type=input.bool, defval=false)
    ma_trend_method = input(title="MA Trend Method", defval="3points", options=["2points", "3points", "3pointsRising"])
    ma_entry_type = input(title="MA Entry Type", defval="Cross", options=["Cross", "CrossAndTrend"])

    fastMa_type = input(title="Fast MA Type", defval="ema", options=["ema", "sma", "wma", "rma", "hma"])
    fastMa_source = input(title="Fast MA Source", type=input.source, defval=close)
    fastMa_length = input(title="Fast MA Length", defval=10, type = input.integer )
    show_mfastMa = input(title=" Show Fast MA ", defval=false, type = input.bool )

    slowMa_type = input(title="Slow MA Type", defval="ema", options=["ema", "sma", "wma", "rma", "hma"])
    slowMa_source = input(title="Slow MA Source", type=input.source, defval=close)
    slowMa_length = input(title="Slow MA Length", defval=20, type = input.integer )
    show_slowMa = input(title=" Show Slow MA ", defval=false, type = input.bool )

    fastMa = calcMa(fastMa_type, fastMa_source, fastMa_length)
    slowMa = calcMa(slowMa_type, slowMa_source, slowMa_length)

    fastInUpTrend = false
    fastInDownTrend = false
    slowInUpTrend = false
    slowInDownTrend = false

    if(ma_trend_method == "2points")
        fastInUpTrend := (fastMa[0] > fastMa[1]) and (fastMa[1] > fastMa[2])
        fastInDownTrend := (fastMa[0] < fastMa[1]) and (fastMa[1] < fastMa[2])
        slowInUpTrend := (slowMa[0] > slowMa[1]) and (slowMa[1] > slowMa[2])
        slowInDownTrend := (slowMa[0] < slowMa[1]) and (slowMa[1] < slowMa[2])
    else if(ma_trend_method == "3points")
        fastInUpTrend := (fastMa[0] > fastMa[1]) and (fastMa[1] > fastMa[2]) and (fastMa[2] > fastMa[3])
        fastInDownTrend := (fastMa[0] < fastMa[1]) and (fastMa[1] < fastMa[2]) and (fastMa[2] < fastMa[3])
        slowInUpTrend := (slowMa[0] > slowMa[1]) and (slowMa[1] > slowMa[2]) and (slowMa[2] > slowMa[3])
        slowInDownTrend := (slowMa[0] < slowMa[1]) and (slowMa[1] < slowMa[2]) and (slowMa[2] < slowMa[3])
    else if(ma_trend_method == "3pointsRising")
        fastInUpTrend := (fastMa[0] > fastMa[1]) and (fastMa[1] > fastMa[2]) and (fastMa[2] > fastMa[3]) and (abs(fastMa[0] - fastMa[1]) > abs(fastMa[1] - fastMa[2]))
        fastInDownTrend := (fastMa[0] < fastMa[1]) and (fastMa[1] < fastMa[2]) and (fastMa[2] < fastMa[3]) and (abs(fastMa[0] - fastMa[1]) > abs(fastMa[1] - fastMa[2]))
        slowInUpTrend := (slowMa[0] > slowMa[1]) and (slowMa[1] > slowMa[2]) and (slowMa[2] > slowMa[3]) and (abs(slowMa[0] - slowMa[1]) > abs(slowMa[1] - slowMa[2]))
        slowInDownTrend := (slowMa[0] < slowMa[1]) and (slowMa[1] < slowMa[2]) and (slowMa[2] < slowMa[3]) and (abs(slowMa[0] - slowMa[1]) > abs(slowMa[1] - slowMa[2]))

    upTrend = fastInUpTrend and slowInUpTrend
    downTrend = fastInDownTrend and slowInDownTrend

    trendColor = iff(downTrend, color.red, iff(upTrend, color.green, color.white))
    //backColor = iff(volumeVeryWeak, color.blue, iff(volumeWeak, color.green, color.white))



    //_______________________________________________________________________________________________________________________________________


## Strategy - Bollinger Bands
### Reentry in BB generates signals of BUY or SELL

    //******************************************** STRATEGY BOLLINGER BANDS *************************************************
    bb_type_stg = input(title="BB Strategy MA", defval="sma", options=["ema", "sma", "wma", "rma", "hma"], group = "Bollinger Band Strategy Setup")
    bb_source_stg = input(title="BB Strategy Source", type=input.source, defval=close, group = "Bollinger Band Strategy Setup")
    bb_length_stg = input(title="BB Strategy Length", defval=50, type = input.integer, group = "Bollinger Band Strategy Setup")
    bb_mult_stg = input(title="BB Strategy Dev", defval=1.8, type = input.float, group = "Bollinger Band Strategy Setup")

    bbCalc(__bbType, _bbSource, _bblength, _mult) =>
    _basis = calcMa(__bbType, _bbSource, _bblength)
    _dev = _mult * stdev(_bbSource, _bblength)
    _upper = _basis + _dev
    _lower = _basis - _dev
    [_basis, _upper, _lower]

    [bb_basis_stg, bb_upper_stg, bb_lower_stg] = bbCalc(bb_type_stg, bb_source_stg, bb_length_stg, bb_mult_stg)


    strategy_buy_bb := crossover(close, bb_lower_stg)
    strategy_sell_bb := crossunder(close, bb_upper_stg)

    plot(bb_basis_stg, title="BB Strategy - MA", display = display.none)
    plot(bb_upper_stg, title="BB Strategy - UPPER", display = display.none)
    plot(bb_lower_stg, title="BB Strategy - LOWER", display = display.none)

    //___________________________________________________________________________________________________________________________