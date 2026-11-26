# Odyn for Claude

Odyn is the operating system for your wealth: an AI-native platform that brings everything you own, owe, earn, and spend into one private place. It shows where you stand, how it moves, and how far it can carry you. This plugin connects Claude to your Odyn account, so you can ask about your wealth in your own words.

## What Claude can do

- List your portfolios and find your Default Portfolio.
- Show the assets in a portfolio on any date, with Quantity, Current Price and PnL for each asset and each account.
- Report your total Assets, Debts and Net Worth.
- Read your transaction history.
- Show your Cash Flow for a period: Income, Expenses and Net Cash Flow by category, and the payments coming up.
- Calculate PnL, Unrealized PnL, IRR and time-weighted return for any period, for a portfolio, an asset class or a single asset.
- Measure the long-term risk and return of a portfolio, an asset class or a single asset on historical prices.
- Look up closing prices for tickers, including ones you do not hold.
- Explain how Odyn works and how it calculates each metric, using the Odyn documentation.

Clarity, not advice. The connection is read-only: Claude cannot record transactions, change your settings, place trades or move money through Odyn, and its answers are information, not investment advice.

## What is inside

- `.mcp.json` connects Odyn's MCP server, `https://my.odyn.app/mcp`. You sign in with your Odyn account and approve access the first time Claude uses it.
- `skills/odyn` teaches Claude which Odyn tool answers which question, and how to read Odyn's figures without changing their meaning.

## Before you start

You need an Odyn account with at least one portfolio. Create one at [odyn.app](https://odyn.app).

## Install in Claude Code

```
/plugin install odyn --marketplace odyn-app/odyn-claude-plugin
```

Then run `/mcp`, select odyn and choose Authenticate to sign in with your Odyn account.

## Questions to try

- Which portfolios do I have in Odyn, and which one is my default?
- What are my total Assets, Debts and Net Worth in euros?
- What did I earn and spend last month, by category?
- Compare my IRR and time-weighted return since 01.01.2024.
- How does Odyn calculate IRR, and when does it make sense?

## Privacy and disconnecting

Claude only gets the access you approve, and only for the Odyn account you sign in with. Disconnect any AI assistant anytime in Odyn's Security Center, under AI Connections. Access ends immediately. Read more in the [Privacy Statement](https://odyn.app/privacy).

## Support

Documentation: [odyn.app/claude](https://odyn.app/claude). Questions or problems: [support@odyn.app](mailto:support@odyn.app).
