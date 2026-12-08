# AI Testing Notes

How I test and evaluate software built with AI agents. I act as customer, tester and evaluator; the AI agent is the developer.

## My process

1. Define requirements and acceptance criteria.
2. Give the agent a precise prompt.
3. Test as a real user and compare expected vs. actual behavior.
4. Document the failure (steps, screenshots, logs) and find the root cause.
5. Correct the prompt, retest, and run a regression test.

## Examples

- **Trading robots (MT5/MQL5):** backtests with profit factor and drawdown criteria. I marked the worst-loss zones, found the common cause (high ATR in a flat market), corrected the task and retested.
- **Mobile language app:** user-experience testing. I found one-direction card scrolling, documented it with screenshots, and verified the fixed version on a phone.
- **Notifications:** logs showed that alerts came from the terminal instead of the robot. I fixed the source and retested.

## Tools

MetaTrader 5 Strategy Tester, journal and log files, screenshots, ChatGPT, Claude, Codex, OpenRouter.
