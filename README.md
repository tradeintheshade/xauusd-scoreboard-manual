# XAUUSD Scoreboard Trading System -Manual

Dec 8, 2026 · TradeInTheShade

## Disclaimer

The XAUUSD Scoreboard Trading System (S&D Live Chart / Check Levels) combines many tested rules into one trading system. They act as a decision aid, not a prediction tool, and they cannot replace years of professional trading experience and judgement.

- **Gold can swing hard at any moment.** News, liquidity sweeps and session opens can move price $10–30 in minutes. No indicator can see those moves coming, and any setup can still lose.
- **What the panels try to do: Find areas of higher probability, create better trading habits.** They point to entries, exits and trade management using only rules that tested better on 10 years of gold data (checked again on the last 2 years and on recent recorded live data). When nothing has an edge, the panels indicate (“no trade”, “wait”).
- **Past results do not guarantee future results.** Use your own risk rules, practice on a demo account first, and every trade decision stays yours.
- **Works primary with settings from your preferred AI.** (We built it on Claude) but can also work with your own analyzed custom zones and inputs.
- **Requires a degree of trading education.** The panels use trading terms (supply and demand zones, liquidity sweeps, CHoCH/BOS, risk-to-reward) and assume you can read candles and structure on your own. Learn the basics of charting and position sizing before trading real money; the system adds to a trader's skill, it does not replace it. If you are thinking about trading or in the process of, open a demo account with your preferred broker and gain knowledge through practice. \
\
Watch and read free content available online, educate yourself before risking real money and when you do, never over leverage. Always trade only 1% of your account balance. You should know that 95% of all new traders fail. Acquiring proper discipline, while overcoming phycology challenges takes time and nobody can become a successful trader overnight.

## Overview

This XAUUSD Scoreboard Trading System is a planning and execution framework for XAUUSD built on AMD (accumulation, manipulation, distribution) and supply-and-demand principles. It turns planned analysis into advanced charting with current buy and sell zones, with live panels containing, entry / exit, take profit and break out plot points, to help you judge price action and execution before the market reaches the planned level.

The system has six parts, used in this order each session:

1. **Plan:** A weekly plan and a session plan before each session. It defines and maps the edges: where to sell, where to buy, the stop, the target and the cancel rule.
2. **S&D Live Chart:** the system’s chart indicator. It draws higher and lower timeframe supply and demand zones, fair value gaps, liquidity pools, structure breaks (BOS / CHoCH), the Fib pocket, EMAs and VWAP, session highs and lows, trendlines, watch areas and a planned 4H range. It gives no score and no entries. Six of its levels feed Check Levels through the S&D Live Chart links.
3. **Check Levels:** draws the plan on the chart from two paste boxes (WEEKLY and SESSION) using the settings feature of the indicator. It adds the market's own reference levels: previous day high and low, session highs and lows, yesterday's close and breakout lines. You can also type your own zones and plot points straight into the paste boxes.
4. **Levels** **Panel:** shows the nearest weekly and daily edge, distance, approach speed, the limit order and live calls (edge triggers, reversal candles, switch lines). It will give you momentum and sweep warnings, so you can stay focused on price action and be prepared before price reaches your observed planned level . It also shows the 4H Map (trend, strong level, targets and switch line), the timeframe arrows, the session with a news countdown.
5. **Scoreboard:** keeps score of what leans more, buys or sells, and when there is no trade at all. It turns what the system sees into plain reasons FOR sells, FOR buys and AGAINST any trade, shows your PLAN A / PLAN B status, then ends with a NEXT line that says what could trigger an entry.
6. **AI Assisted Scripts:** The weekly and session paste blocks can come from AI analysis, your own zones, or both. We provide the AI instructions that produce them in the Check Levels format.

**The two indicators are linked:** **Check Levels** reads the six **S&D Live Chart** levels (supply zone, demand zone, next liquidity, Fib 0.5 / 0.618, watch areas, trendlines) and strategically uses them in the Levels panel and the Scoreboard. Entries always come from a plan edge plus a 5m close trigger.

**Setup The Indicators:**

1. Add both indicators where developed and tested on OANDA:XAUUSD chart. If there are any posted updates you will need to open: Pine Editor → open the script → **Update on chart**. Check for updates daily.
2. **Check Levels - Paste boxes:** copy and paste your levels data using the WEEKLY and SESSION blocks given to you buy your preprogramed AI with any custom plot points. (We will supply the AI pre-programming based on our analysis so don't worry if you are new to charting, but you use at your own risk)
3. **Levels Panel:** Levels will load based on your Check Level session and weekly inputs. Feel free to move the panels location where you feel necessary. You can remove the panels from the chart all together but you will not benefit from the full assistance which this system provides.

## S&D Live Chart

The S&D Live Chart indicator (listed in My scripts Or Favorites as “S&D Score Board”) draws the zones and reference levels that your plan and Check Levels work from. It has no panel, no score and no entries.

**What it draws**

- 15m and daily supply and demand zones, labelled fresh, tested or used
- Fair value gaps, liquidity pools above highs and below lows, and the next liquidity
- Structure breaks (BOS / CHoCH), sweep and retest marks, inducement lines
- The swing range with its 50% line, the Fib 0.5–0.618 pocket, EMAs and VWAP
- Session high and low lines, trendlines and watch areas (with alerts)
- 4H range high and low lines (settings group “From Check Levels”)

## Check Levels

**WEEKLY** shows the plot points for the weekly plan starting from Sunday. **Weekly zones** are long boxes. They start about **300 candles back** and reach about **60 candles forward**, so they cover most of the week on a 5m chart.\
\
&#32;**SESSION** shows your plot points for the session plan. **Session zones** are short boxes. They start about **12 candles back** and reach about **25 candles forward**, so they cover only the current session.\
\
Each S/B line should say **5m red close** or **5m green close**: that is the trigger. You can change both lengths over the indicators suggestions in **Check Levels Settings → Drawing** ("start N bars back" and "extend N bars forward").

Inputs: One item per line input into paste box

| Line | Meaning | Drawn as |
| --- | --- | --- |
| `S 3786-3791 text` | Sell zone | Red box + label |
| `B 3757-3762 text` | Buy zone | Green box + label |
| `SL 3795 text` | Stop | Purple line (left label) |
| `T 3775 text` | Take profit | Blue line (left label) |
| `L 3770.6 text` | Key level | Orange dashed line |
| `X 3806 text` | Switch line: a 15m close beyond it = plan off | Grey dotted line |
| `BO 3789 text` | Breakout line you choose | Thick black line |
| `# text` | Note | Note label (session) or the Week rows in the panel (weekly) |

### Automatic drawings

- **Daily levels:** previous day high/low (PDH/PDL), day open, Asia high/low, London high/low (grey).
- **Previous Day close:** yellow line, reference only (tested: not a magnet).
- **Auto breakout lines:** black lines where price touched the same level 2+ times in the last 48 bars ("BO floor / ceiling / broken ceiling · n touches"). On by default.
- **Colored zones (optional, off by default):** fills every S/B zone in your own colors out to the right edge.

## Levels Panel

The **Levels panel** is the Check Levels table in the top left corner of your chart. It works like a trading coach. It reads your pasted plan and the live price action, then tells you **where your edges are, how price is approaching them, what order to use, and what just happened**. Its job is to stop the two bad trading habits: hesitating at the right level, and trading the middle.\
\
**What it shows, top to bottom:**

1. **Header:** the session (Asia, London or New York) and the current price.
2. **Timeframe arrows (D · 4H · 1H · 15m · 5m):** green ▲ up, red ▼ down, – unclear. Trade with the 4H; the lower timeframes are for timing.
3. **4H Map:** the 4H trend and its strong level, e.g. “▼ Down · Strong High 3690.3”. Plan A goes with this direction.
4. **4H Targets:** T1 is the 4H weak level price is heading for; T2 is the next pasted zone beyond it.
5. **4H Switch:** the 4H close that would flip the trend. After that close the plan is off.
6. **Session · News:** the session and the next news from your N lines (news times you paste, e.g. N Fri 09:30 NFP; N lines and the panel use Atlantic time, one hour ahead of New York, so NFP at 08:30 New York is pasted as 09:30), with a countdown. Within 30 minutes it turns red: “flat, no entries from …”, then “NOW · no entries until …”.
7. **CALL row (orange, stays up for 30 minutes):** the latest event on a closed 5m candle:
   - your edge trigger fired (5m red or green close at a plan zone),
   - a reversal candle at a level (wait for the 5m close it names), then reversal confirmed with entry, SL and TP,
   - zone failing (2 reversal trades stopped at the same zone; calls there are muted),
   - an X switch line fired (the plan is off).
8. **Warnings (only when they apply):**
   - **⚠ Momentum:** price is pushing fast into an edge. Expect a sweep, so don't trade against the push.
   - **⚠ 4H lower high / higher low:** that edge is more likely than usual to break.
9. **Weekly edges:** the nearest weekly sell zone (red header) and buy zone (green header).
10. **Daily edges:** the nearest sell and buy zones from your session paste, also with red or green headers.
11. **For each edge:**
    - **Zone · $ away:** the zone and how far price is from it. It turns orange **"Zone ⚠"** when price is inside.
    - **Approach:** slow (held about 62% historically), medium, or FAST (about 55%).
    - **If long / If short:** where to take profit on a trade you already hold in the other direction.
    - **If flat** (in no trade)**:** the limit order for that zone, with its stop and TP taken from your SL and T lines.
12. **Previous Day:** where it is and how far away.
13. **Week notes:** the # notes from your weekly paste.

**How to use it:**

- Look for **"Zone ⚠"**, wait for the 5m close in the right colour, then use the **If flat** order
- If a ⚠ warning or a CALL argues against the trade, wait.
- If no zone is close, stay out.

It only coaches. It never places trades, and it's only as good as the levels you paste into it.\
\
**CALL messages** (on 5m closes; information, not trades):

- ▼ SELL EDGE / ▲ BUY EDGE · 5m red/green close — your trigger fired at a plan edge.
- ⇄ X · 15m closed above/below — a switch line fired; that plan is off.
- ⇄ FLIP SELL/BUY · retest — first retest of a broken X line (tested: no edge on its own).
- ▲/▼ REVERSAL CANDLE (hammer, engulfing, doji) at a level → wait for the 5m close it names; ▲/▼ REVERSAL CONFIRMED gives the entry, SL and TP.
- ⚠ ZONE FAILING · 2 reversal buys/sells stopped at x — calls at that zone are muted until it is reclaimed; wait for a sweep and a reclaim.

| Row | What it tells you | What to do |
| --- | --- | --- |
| Levels Panel · Session · Price | Asia / London / New York and the last price | — |
| D · 4H · 1H · 15m · 5m | Direction of each timeframe: green ▲ up, red ▼ down, – unclear | Trade with the 4H; lower timeframes are timing only |
| 4H Map | 4H trend and its strong level, e.g. “▼ Down · Strong High 3690.3” | Plan A goes with this direction |
| 4H Targets | T1 = the 4H weak level price is heading for; T2 = the next pasted zone beyond it | Take profit there |
| 4H Switch | The 4H close that would flip the trend | After that close the plan is off |
| Session · News (📰 red near news) | The session and the next pasted N line with a countdown. Within 30 min it turns red: “in 15 min · flat, no entries from 10:55” (Atlantic time), then “NOW · no entries until …” | Be flat; no new entries until it clears |
| **CALL** (orange, 30 min) | The latest event on a closed candle (list below) | Read it before acting |
| ⚠ MOMENTUM INTO SELL/BUY EDGE | Fast push into an edge = sweep risk | Don't trade against the push; wait for the close |
| ⚠ 4H lower high / higher low → break risk | The edge breaks \~4–8 pts more often after this | Wait for the trigger, don't pre-empt |
| ▲/▼ WEEKLY SELL/BUY EDGE | Nearest weekly zone | Weekly trade |
| ▲/▼ DAILY SELL/BUY EDGE | Nearest session zone | Current session’s trade |
| Zone · $ away ("Zone ⚠" orange = price is in it) | Distance to the zone | In the zone: watch for the 5m close |
| Approach | slow · held \~62% / FAST · \~55% / moving away | Fast = expect a poke through first |
| If long / If short | Where to take profit on an opposite trade | Exit there |
| If flat | If in no trade and choose to place a limit order. The limit order, its SL and TP (from your SL/T lines) | Your choice. The zone could fail once reached. A limit fills before the 5m close confirms the zone. |
| Previous Day | Previous day’s close and distance | Reference |
| Week | Your # notes from the weekly paste | — |

### Settings Menu:

| Setting | Default | Note |
| --- | --- | --- |
| Show the Levels panel | On |  |
| Panel position | Top left | 8 choices; move it if it hides your trade labels |
| Panel text size | Less small | Tiny / Less small / Small / Normal; or an exact point size (0 = use the list) |
| Panel width: label / value column | 13 / 25 characters | Widen if text is cut off |
| Panel rows (fixed length) | 20 | Blank rows keep the panel the same height |
| Wrap CALL / warning lines after N characters | 42 | N = how many letters and spaces fit on one line before a long CALL or warning message drops to the next line. Lower it if the panel is too wide; raise it if messages break too often. |
| Broker spread $ | 0.50 | Added to the SL and TP of every sell (a sell’s stop and target trigger on the Ask) |
| Show the 4H Map rows and lines | On | 4H trend, strong level, targets and switch |
| Show If long / If flat / SL rows within $N of a zone | 0 | 0 = only once price reaches the zone |
| Live calls | On | Edge triggers and X switch lines; panel only unless you create an alert |
| Reversal candle calls | On | At your levels and the auto trendlines |
| Draw the auto trendlines | On | Swing size 5 bars each side |
| Asia clock warnings | On | Warns 30 minutes before the openings that move gold most |
| Lower-high / higher-low warning | On |  |
| Momentum warning distance | 0.5 × ATR(15m) |  |
| Take profit before the next edge | $1.50 | Front-running rule |
| Show weekly levels on the chart | On |  |
| Show TP / SL lines | On |  |
| Auto breakout lines | On | Look back 48 bars, touches within $1.25, min 2 touches |
| Colour my pasted zones | Off | Sell/buy colours and start bars back |
| Show / draw daily levels, Previous Day close | On |  |

### Linking the S&D Live Chart to Check Levels (one time)

In Check Levels settings → Inputs, set each **S&D Live Chart link 1–6** to the matching S&D Live Chart output: supply zone, demand zone, next liquidity, Fib 0.5 / 0.618, watch areas, trendlines. Pick them from the drop-down by hand. Until they are linked they read “close”, and the Levels panel and Scoreboard lose those levels. If you remove and re-add the S&D Live Chart, link them again.

## Scoreboard

The Scoreboard (a panel in Check Levels) keeps score of what leans buys, what leans sells, and when there is no trade at all. It lists, in plain words, what supports a sell, what supports a buy, what argues against any trade, and what has to happen next before an entry. It gives reasons, not a percentage score. The system tries to filter out bad trade advice during chop, tight ranges and the middle of a range. You will see the best quality trade information at your planned levels and areas of interest. The Levels panel shows where those areas are and how far price is from them. It never places trades: the entry still comes from a 5m red close or 5m green close at a planned level.

| Row | What it shows |
| --- | --- |
| Header | Price and the count of reasons, e.g. “Scoreboard · 3637.04 · ▼ 5 for sells · ▲ 5 for buys” |
| HTF line | The higher-timeframe read, e.g. “HTF · 1H Turn ▼ Confirmed · Leans Sells” |
| PLAN A / PLAN B | Your pasted P lines with their targets and state: waiting, ACTIVE (price is in the box) or broken |
| RISK A / RISK B | Shows once a plan is ACTIVE or price is within $1 of its box. ✅ PASS with the $ risk, the stop (spread added on sells) and the R to T1; or ⛔ BLOCK when price is past the stop, the risk is over $10, T1 is under 2R, or news is close. After 10:00 New York it adds “⏰ late: take T1” (You can change the default $10 stop, depending on your level of risk. Change the $10 in Settings → Scoreboard → Largest stop in $) |
| FOR SELLS / FOR BUYS | One reason per line: the HTF lean, a close through a zone or trendline, S&D Live Chart zones, watch areas and trendlines, liquidity above or below, untouched Asia and London highs or lows, a sweep or break reading at a level |
| AGAINST TAKING ANYTHING | Warnings: zone failing, outside the kill zones, a 15m CHoCH against the 1H trend, reward under 1.5R, news, squeeze, a fast push into a zone (sweep risk), a tight range (trade only its edges), a sweep-or-break reading still mixed, CALL and sweep reading disagree |
| NEXT | What would trigger each side, e.g. “Sell: 5m red close in 3624-3630 · SL 3634”; “no trade · disagree” when the readings conflict |

**How to use it**

- Read NEXT first. Act only when it matches a box in your plan and the 5m close has happened.
- Check AGAINST before every entry. A failing zone or news means wait.
- More reasons on one side is context, not a signal. A side that leads against the 4H and 1H trend is a counter-trend scalp at most.
- “No trade · disagree” means wait until the panels agree.

**Settings:** “Always show the Scoreboard” (off = only within $N of a pasted level or during a sweep), “Show when price is within $N of a pasted level” (default 4), “Largest stop in $” (default 10; the RISK row blocks any plan with a bigger stop, so set it to your own risk), and the panel position.

## Daily workflow

Decide before the session where the areas of interest are from planned edges like those outlined on the Levels Panel. You can choose to set a limit order or wait for price to reach those areas.

**Two kinds of trade:**

- **Main plan (Plan A) comes from the 4H.** Read the 4H structure first: bias (up or down), the strong high or low that started the move, the weak one still to be taken, the 4H key zones, and the liquidity or gap below/above as targets. Plan A trades only with the 4H, from a 30m entry box inside a 4H zone, after a sweep and a 5m close back.
- **Lower-timeframe scalps are still allowed** when the panels’ rules give one: a Levels CALL or a counter-trend Plan B. Keep them smaller and quicker, take them only at a planned level with at least 2R to the first target, and treat “no trade · disagree” as a skip.

**Sunday (weekly plan)**

1. Mark the weekly levels: last week's high/low, big swings, 38.2 / 50 / 61.8% of the last big move, unfilled 4H fair value gaps, round $50 numbers.
2. Fill gaps: if two levels are more than $15 apart, find what sits between them.
3. Write scenarios A / B / C and the daily close that confirms each. Note the week's news times.
4. Paste the WEEKLY block. It only changes when the weekly levels change.
5. Ask your AI program to draw a visual map before each session. We will provide AI scripts to assist with this. See AI programming section.

**Before each session (session plan)**

1. Name the liquidity target: the stop pool price is likely to run first (just beyond the previous day's or session's high/low).
2. Write **one planned trade**: limit price $1.50–2 in front of the level, stop beyond the whole zone (≤ $10; if wider, cut size), TP1 $1.50–2 before the next level, TP2, and a cancel rule. Or wait for your planned location if you do not want to assume the risk of a limit order.
3. Paste the SESSION paste data into the check levels session paste block (both a sell side and a buy side). See Check Levels settings. Ask your AI to provide new session data for the paste block about every 15 minutes or after a big volume move. You can say “Session Paste”. We will provide the AI preprogramming for you. See AI preprogramming section of this Manual.
4. Place the limit order with SL and TP in the same ticket if you choose to, and then step away.

**During the session**

- Act only at a marked edge, in the edge's direction, on a 5m close in the right colour. After months of trading and learning to develop your own trading skills you may recognize areas where acting before a 5m close works better but for now stick to 5m closes as better confirmation. There is nothing safe in trading, the idea is to improve upon developed skills and trade areas where probability is better.
- When TP1 fills, move the stop to breakeven. No other changes.
- Between the edges: no trade is better than a series of failed trades. Waiting for edges means higher probability of success.
- Always trade with only 1% of your account balance per trade. Losing 5 trades in a row still leaves you with 95% of your account balance. One good trade that works well can make up for the loss. Lose small always, the wins will make up for the loses. The process is slow but remember 95% of all traders fail and blow accounts because of bad risk management.

**Rules that override everything**

| Rule | Detail |
| --- | --- |
| Direction | Higher timeframes give direction, the 5m/15m gives timing. If weekly and daily disagree, both edges are full trades. "Scalp only" only when weekly, daily and 4H all point against the trade. |
| News | Flat before NFP, CPI, FOMC. No entries 5 min before to 15 min after high-impact US data. |
| Times (New York) | Asia 18:00–02:00 · daily break 17:00–18:00 · 20:00 China/HK open often reacts · London opens 03:00 · Friday flat by 15:30 |
| Cancel times | Asia orders at 02:00, London-session orders at 05:00, NY orders by 11:00 |
| Size | Stop over $10 → smaller size, never a tighter stop |

## What is tested and what is not

Every test has its rules written before it runs. It is checked on OANDA gold data from 2016 to 2026, on the last 2 years, and on your recorded Nov–Dec 2026 levels, and it must hold in each. Only a few things passed. Leads are promising but not yet proven, and are being forward-tested. Everything else on the panels is information, not a proven edge. Updated 25 Dec 2026.

| Feature | Status | Result |
| --- | --- | --- |
| Front-running levels by $1.50–2 | Passed | Price turns about $2 before key levels |
| After-sweep odds by session | Passed | Asia 43% reverse, London 46%, NY 35% with 31% chop. A sweep reverses less than half the time. (Panel row removed: same numbers every day) |
| Approach speed | Lead | Slow approaches held \~62%, fast \~55% |
| Lower high / higher low before an edge | Lead | Breaks 4–8 pts more often, both halves, below the bar |
| Planned-zone sweep + daily 20 EMA trend + entry on the far side of VWAP | Lead, forward test | Positive in both Nov and Dec: +0.42R per trade (20 trades, 5m). On real 1m paths, 13 Nov–24 Dec: +0.86R with the 5m close entry (14 trades; Nov +0.67, Dec +1.00). On automatic levels over 6 months it did not hold (−0.21R and −0.02R), so it depends on your zone choice. Re-score at about 40 trades |
| Aggressive entry at the zone edge inside the sweep candle | Lead | A sell stop at the level once price has pierced it (buy stop for buys), stop at the wick + $0.50. Counting every pierce, including candles that then close beyond: at your zones on 1m, Nov +0.53R and Dec +0.51R (94 trades), lead +0.76R (25); on automatic levels over 6 months +0.29R and +0.37R. Stop about $2.50–3. No slippage modelled |
| Next 5m candle follows through after the sweep | Lead (found after the fact) | Follow-through +0.68R vs none −0.76R (5m); on real 1m paths +0.94R vs −0.66R; on automatic levels over 6 months +0.15/+0.48R vs −0.54/−0.57R. Same sign in every window. Known only after entry, so it is a manage-or-exit signal, not an entry filter. Waiting for it to enter: −0.09R |
| 4H and 1H structure disagree | Watch | −0.22R, negative in both months: skip these |
| Planned-zone sweeps on their own | No edge | +0.03R on 82 trades (Nov −0.13, Dec +0.17). 266 of 360 pushes past a zone’s far edge never closed back inside |
| Entry-candle patterns (strong close, engulfing) | No edge | Strong close −0.22R, engulfing −0.20R vs a plain close back inside +0.36R |
| Wider stop beyond the liquidity (stop buffer) | Failed | Best result +0.05R on 5m |
| BOS after a sweep | Failed | No edge (15 Dec) |
| CRT range breakout | Failed | Positive on 2026 5m/15m only; 2-year and 10-year flat or negative |
| 4H FVG + market structure shift | Failed | Not positive across the windows |
| TPO breakout and the 80% rule | Failed | Breakout \~0R in every window; 80% rule 42%, the same as the base rate |
| 50% line (premium / discount) | Failed | The sign flips between periods on every timeframe |
| 4H pivot levels on their own | Failed | Held \~47%, same as random levels |
| Yesterday's close as a magnet | Failed | Reached no more often than a random level |
| Flip rule (sell the first retest of a broken X line) | Failed | −0.03R on 1,631 trades |
| Exit rule (close after swept high → broke higher low) | Failed | No change in result; smaller losses, smaller wins |

The tracking line is the one that matters most: every planned trade is logged, taken or not, so trust in the plan comes from its own record.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A change I asked for doesn't show | Pine Editor → open the script → **Update on chart**. If the editor shows “switch to the last version”, click it first. The legend name shows the version. |
| After an update, the Levels panel or Scoreboard lose the S&D Live Chart levels | The six S&D Live Chart links reset to “close”. Check Levels settings → Inputs → pick links 1–6 again (see Linking the S&D Live Chart). |
| Candles or S&D Live Chart drawings print over the panels | Check Levels' legend → More (…) → Visual order → **Bring to front**, then save the layout. The legend text always sits on top; that is a TradingView limit. |
| A new default (text size) didn't apply | Defaults only apply to a freshly added indicator; set it once in Settings. |
| Panel covers my trade labels | Levels panel → Panel position → Bottom left / Bottom center, or Chart settings → Canvas → larger right margin. |
| Docked settings switch to the S&D Live Chart | The docked panel follows the selected indicator. Click Check Levels' legend name or its Levels panel. |
| "Daily edge" shows the wrong zone | Check the SESSION paste: the nearest S/B lines are used. Both sides must be pasted. |
| The news countdown fires an hour early or late | N lines use Atlantic time (New York + 1 hour). NFP at 08:30 New York is pasted as 09:30. |
| My MT5 sell stop or target fills before the chart price reaches it | Sell stops and targets trigger on the Ask. Add the spread (about $0.50); the panels already add it when “Broker spread $” is set. |
| The RISK row says BLOCK on a plan I want to take | Read the reason: past the stop, risk over your “Largest stop in $”, T1 under 2R, or news. Change the setting only to match your own risk, not to unblock one trade. |
| Black BO lines are cluttered | Check Levels → Auto breakout lines → untick. A `BO` line you paste still draws. |
