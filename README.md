=> Algorithmic Trading Strategies (Pine Script v5)

A collection of fully working algorithmic trading strategies & indicators built using Pine Script v5 on TradingView.
These scripts were developed as part of my independent study during a 2-year career break, focused on algorithmic trading, backtesting, and system-based investing.

This repository contains both strategies (backtestable) and indicators (analytical tools) — each one is clean, parameterized, and beginner-friendly.

=> Strategies
File	Description

ma_crossover_strategy.pine	           
--Classic SMA/EMA crossover strategy with SL/TP.

rsi_mean_reversion_strategy.pine	      
--RSI oversold/overbought mean reversion entries.

donchian_breakout_strategy.pine	        
--Turtle-style Donchian channel breakout system.

open_range_breakout_strategy.pine	      
--ORB strategy based on 9:30–10:00 range breakout.

ema_pullback_strategy.pine	            
--Trend-following with pullback entries using EMA.

heikin_ashi_trend_follow_strategy.pine	
--Heikin Ashi candle-based trend strategy.

=> Indicators
File	Description

volatility_trailing_stop_indicator.pine    
--ATR trailing stop for volatility-based exits.

mtf_trend_dashboard_indicator.pine	      
--Multi-timeframe trend dashboard using EMAs.

bollinger_squeeze_indicator.pine	        
--Squeeze detection using BB & KC channels.

volume_spike_detector_indicator.pine	    
--Detects unusual volume spikes.

position_sizing_tool_indicator.pine	      
--Position size calculator based on risk ratio.

=> How to Use These Scripts
Open any file in this repo

Copy the Pine Script code

Go to TradingView → Pine Editor

Paste the code

Click Add to Chart

For strategy files → enable Backtest panel

All scripts use Pine Script v5 and are compatible with TradingView’s latest engine.


=> Goals of This Project
This repo demonstrates my work in:

Algorithmic trading

Backtesting & performance evaluation

Pine Script v5 development

Building system-driven strategies

Risk management (SL/TP, ATR stops, position sizing)

Multi-timeframe and multi-indicator confirmation logic

Clean code & parameterized strategy building

It also documents the trading-related work I did during a conscious career break focused on skill-building (trading + competitive programming).


=> Future Additions
VWAP-based strategies

Weekly breakout system

Multi-indicator confluence strategy

Automated backtest reporting

Python integration for CSV downloads (optional)

I’ll keep improving this repo as I build more strategies and refine my trading logic.


=> Contact
If you’d like to discuss trading systems, algorithmic strategy design, or Pine Script development — feel free to reach out!
