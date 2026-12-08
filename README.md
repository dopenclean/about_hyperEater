# HyperEater: How It Trades

## The idea in one line

Make many small, careful bets that a coin is starting a big move. Most of them fail and lose a little. A few become huge runs, and **those few pay for everything**.

---

## One word you need: **R**

**R = the amount the bot is willing to lose on a trade.**

If it plans to lose at most $3, then 1R = $3.
Making $6 is **+2R**. Losing $3 is **−1R**.

---

## 1. When it opens a trade

Every 4 hours the bot checks **21 coins**. It opens a trade only when all three are true:

1. **The coin is already trending.** In an uptrend it only buys. In a downtrend it only sells short. If the direction is unclear, it does nothing.
2. **The price breaks out.** It goes higher (or lower) than at any time in the last **~9 days**.
3. **It's not too late.** If the price has already run too far past the breakout, the bot skips it. No chasing.

---

## 2. How much it bets

- Each trade is planned to risk **3% of the account**.
- **It starts with half.** The bot opens half the trade first, so only **1.5%** is at risk at the start.
- **It adds the other half only when the trade is working.** When the trade reaches **+1.5R**, the bot adds the second half and moves the stop up to protect the trade.
- If the price jumps too fast (past +2R) to add safely, the bot keeps the half and lets it run.

> **Why:** most breakouts fail. Now a failed trade costs **half as much**, and a real winner still ends up full size.

Other limits:
- Bets shrink automatically after losses, because 3% of a smaller account is a smaller amount.
- At most **3 trades open at once**, and never two on the same coin.
- A single trade can never be bigger than the whole account.
- On coins with few buyers and sellers, the bot makes the trade smaller so it can always get out.

---

## 3. The safety stop

- **Every trade gets a stop-loss the moment it opens.** The stop sits on the exchange itself, so it still works if the bot or the server goes down.
- The stop is placed about **two normal 4-hour moves** away, so everyday wobbles don't hit it.
- Every **10 minutes** the bot checks that the stop is still there. If it can't put one back, it closes the trade. It never holds a trade without a stop.

---

## 4. When it closes a trade

**There is no take-profit.** Winners are allowed to run as far as they go. A trade ends in one of four ways:

**1. The stop is hit.** The idea didn't work. A small, planned loss. This is the most common ending, and it's normal.

**2. The rising stop.** As the trade makes money, the stop climbs behind it and **never moves back down**:

| Trade reaches | Stop moves to |
|---|---|
| +1.5R | +0.5R (second half added here) |
| +2.5R | +1R |
| +3.5R | +2R |
| +4.5R | +3R |
| +5.5R | +4R |
| +6.5R | +5R |
| +7.5R | +6R |

If price falls back to the first step, the whole trade ends with only a small loss, about a quarter of a normal loss.

**3. The trend flips.** If the coin's trend turns fully the other way, the reason for the trade is gone, so it closes.

**4. It's too slow.** A slow trade blocks a slot that could hold the next big run, so the bot closes it if:
- it isn't up at least **+0.8R after ~3 days**, or
- it isn't up at least **+1.8R after ~8 days**, or
- it reached **+1.25R or more** and then gave back most of that profit.

A trade is never closed just for being old. The best trade ever tested ran for **132 days**.

---

## 5. Emergency brakes

| If... | Then... |
|---|---|
| One coin keeps losing (about 6 losses in a row in the same direction) | That coin is benched for **24 hours** |
| The whole account has a very bad streak (**−14R** over the last 15 trades) | All new trades pause for **48 hours** |

These are set wide on purpose. They catch something going wrong, not a normal bad week.

---

## The whole strategy in five sentences

1. Only trade **with** the direction the coin is already moving.
2. Enter when a coin does something it **couldn't do for 9 days**.
3. **Start small** and add only when the trade proves itself.
4. **Cut failures fast**: by the stop, by a trend flip, or for being too slow.
5. **Never cut winners early**: just keep raising the stop beneath them.

> Most trades lose a little. A few win big. **The big ones pay for everything.**

---

*Trading crypto with leverage is risky. Past results do not guarantee future results, and money can be lost.*

<img src="./timeline.webp" alt="Timeline" style="width: 70%;">
