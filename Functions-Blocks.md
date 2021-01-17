## Date Filter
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

## Time Filter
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

## Entry Block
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

## Exit Block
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