# Odyn — Claude MCP Server for Personal Finance, Net Worth & Portfolio Tracking

[Odyn](https://odyn.app) is the operating system for your wealth: an AI-native platform that brings everything you own, owe, earn, and spend into one private place. It shows where you stand, how it moves, and how far it can carry you.

This plugin connects **Claude** (and any Model Context Protocol client) to your Odyn account over Odyn's hosted, read-only MCP server (`https://my.odyn.app/mcp`), so you can ask about your multi-currency Net Worth, investment portfolios, Cash Flow, PnL, and IRR in plain language — backed by deterministic financial calculations rather than chat estimates.

- **Claude Directory:** [claude.ai/directory/odyn](https://claude.ai/directory/odyn)
- **MCP Server Endpoint:** `https://my.odyn.app/mcp` (Streamable HTTP + OAuth 2.0, read-only)
- **Documentation:** [odyn.app/claude](https://odyn.app/claude) · [odyn.app/chatgpt](https://odyn.app/chatgpt)
- **Platform & 30-Day Free Trial:** [odyn.app](https://odyn.app) (no credit card required)

---

## Why Use an MCP Server for Personal Finance & Portfolio Tracking?

When you paste spreadsheets into a chat window, AI assistants have to parse messy rows and compute returns in-context. With Odyn's MCP server:

1. **Multi-currency & multi-asset native:** Equities, Crypto, Real Estate, Cash, Private Equity, Vehicles, Bonds, Metals, Other Assets, and Debts each stay in their native currency (USD, EUR, GBP, CHF, AED, SGD, CAD, and more) and roll up into any Display Currency you request.
2. **Deterministic math:** PnL, Unrealized PnL, annualized IRR, time-weighted return (TWR), Net Cash Flow, and historical risk/return are computed by Odyn's portfolio engine and returned as structured tool output.
3. **Read-only security boundary:** AI assistants can read your portfolio, but never add, change, or delete anything. You approve access via OAuth and can disconnect anytime with immediate effect.

---

## What Claude Can Do

| Capability | What Odyn's MCP Tools Return |
| --- | --- |
| **Portfolios & Balance Sheet** | List your portfolios, identify your Default Portfolio, and report total Assets, Debts, and [Net Worth](https://odyn.app/multi-currency-net-worth-tracker) in the currency you choose. |
| **Holdings & Valuation** | Show the assets in a portfolio on any date, with Quantity, Current Price, and PnL for each asset and each Account. |
| **Cash Flow Analysis** | Show your [Cash Flow](https://odyn.app/cash-flow) for any period: Income, Expenses, and Net Cash Flow by category, plus upcoming scheduled payments. |
| **Performance (PnL, IRR, TWR)** | Calculate PnL, Unrealized PnL, IRR, and time-weighted return for any date range — across a portfolio, an asset class, or a single asset. |
| **Risk & Market Data** | Measure long-term historical risk and return, read transaction history, and look up closing prices for tickers (including ones you do not hold). |
| **Methodology & Docs** | Explain how Odyn works and how each financial metric is calculated using Odyn's documentation. |

Clarity, not advice. Claude cannot record transactions, change your settings, place trades, or move money through Odyn, and its answers are information, not investment advice.

---

## Quick Start

Before you start, you need an Odyn account with at least one portfolio (or the built-in Demo Portfolio). Create one at [odyn.app](https://odyn.app).

### Option 1: Claude Web, Desktop & Mobile (Claude Directory)

1. Open [claude.ai/directory/odyn](https://claude.ai/directory/odyn).
2. Click **Add** and sign in with your Odyn account when prompted.
3. *(Optional)* In Claude, open **Plugins → Odyn → Permissions** and set **Read-only tools** to **Always allow**.

### Option 2: Claude Code (MCP CLI or Plugin Marketplace)

Register the remote HTTP MCP server directly:

```bash
claude mcp add --transport http odyn https://my.odyn.app/mcp
```

Or install this plugin (includes `.mcp.json` + the `skills/odyn` routing skill):

```text
/plugin install odyn --marketplace odyn-app/odyn-claude-plugin
```

Then run `/mcp`, select `odyn`, and choose **Authenticate** to sign in with your Odyn account.

### Option 3: Cursor, Perplexity & ChatGPT

- **ChatGPT:** Install from the ChatGPT catalog or add `https://my.odyn.app/mcp` under **Settings → Connectors → Add MCP server** — see [odyn.app/chatgpt](https://odyn.app/chatgpt).
- **Cursor / Perplexity:** Add `https://my.odyn.app/mcp` in MCP / Connectors settings and sign in with your Odyn account.

---

## Questions to Try

- *"Which portfolios do I have in Odyn, and which one is my default?"*
- *"What are my total Assets, Debts and Net Worth in euros?"*
- *"What did I earn and spend last month, by category?"*
- *"Compare my IRR and time-weighted return since 01.01.2024."*
- *"How does Odyn calculate IRR, and when does it make sense?"*

---

## What Is Inside This Repository

- `.mcp.json` — connects Odyn's hosted MCP server (`https://my.odyn.app/mcp`).
- `skills/odyn` — teaches Claude which Odyn tool answers which question, and how to read Odyn's figures without changing their meaning.

## Privacy and Disconnecting

Claude only gets the access you approve, and only for the Odyn account you sign in with. Disconnect any AI assistant anytime in Odyn's **Security Center**, under **AI Connections**. Access ends immediately. Read more in the [Privacy Statement](https://odyn.app/privacy#external-ai-assistants).

## Related Resources

- [Why Odyn](https://odyn.app/why-odyn) — philosophy: wealth is more than a balance, clarity is not advice, and your data belongs to you
- [Best Multi-Currency Net Worth Trackers Compared (2026)](https://odyn.app/best-multi-currency-net-worth-trackers)
- [How to Calculate Net Worth in Multiple Currencies](https://odyn.app/how-to-calculate-net-worth-multiple-currencies)
- [Free Browser Net Worth Calculator](https://odyn.app/net-worth-calculator) · [How Long Will My Money Last? Calculator](https://odyn.app/how-long-will-my-money-last) · [Free Google Sheets & Excel Net Worth Template](https://odyn.app/net-worth-spreadsheet)

## Support

Documentation: [odyn.app/claude](https://odyn.app/claude). Questions or problems: [support@odyn.app](mailto:support@odyn.app).
