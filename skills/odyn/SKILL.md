---
name: odyn
description: Read the connected Odyn account's portfolios, holdings, transactions, Cash Flow (income, expenses, recurring payments), Assets, Debts and Net Worth, historical performance and risk metrics, or explain Odyn features from its documentation. Use when the user asks about their wealth, spending or income recorded in Odyn, or how Odyn calculates a figure.
---

# Work with Odyn

Use the tools supplied by this plugin for the user's requested Odyn workflow.
This release reads data and performs server calculations. It cannot change
records, place trades, transfer funds, purchase subscriptions, or run the full
internal Odyn agent. Do not claim to perform those actions.

## Establish access and scope

- Use the host's OAuth connection flow. Never ask for passwords, access tokens,
  API keys or one-time codes in chat; never put them in tool arguments.
- Resolve the default portfolio with `get_default_portfolio` when no specific
  portfolio is requested. Use `get_portfolios` to match a named portfolio or
  list choices. Ask the user to choose if several names match.
- Use returned public portfolio IDs. Do not guess IDs, enumerate another
  person's account, or accept an email address as proof of access.
- Only request data needed for the current question. Do not send the full chat
  transcript to a tool. A documentation query should contain the relevant
  product question, without unrelated personal or financial information.

## Choose tools by the requested fact

| Request | Tool and interpretation |
| --- | --- |
| Current asset value, debt or net worth | `get_portfolio_balance_sheet`. Use `endAsset`, `endDebt` and `endNetWorth`. The `start*` amounts refer to one year earlier. |
| Holdings, quantities or storage/account breakdown | `get_portfolio`; pass an as-of `end_date` when requested. |
| Transaction history, flows or trade-level facts | `get_transactions`. Calling without dates retrieves the full available history. |
| Personal income and expenses, spending by category, Net Cash Flow, recurring and upcoming payments | `get_cash_flow`; `period` is `LAST_12_MONTHS` (default), `NEXT_12_MONTHS`, `7D`, `30D`, `YTD`, `1Y` or `ALL`. Quote `summary` and `byCategory` and never add up `payments` or `months`. Expenses include asset costs and Pay Back (a debt payment, not spending on goods). `not_found` means the Cash Flow section is not available for this account yet; do not estimate it from transactions. Notes are not returned. |
| Period profit or loss | `get_portfolio_pnl`; use the requested period. |
| Unrealized profit or loss | `get_portfolio_unrealized_pnl`. |
| Money-weighted or annualized performance | `get_portfolio_irr`. |
| Time-weighted performance | `get_portfolio_twr`; describe the returned series and its period rather than treating a series as a single scalar. |
| Historical CAGR, typical return range, expected shortfall | `get_risk_metrics`; read the methodology below. |
| Historical start/end asset prices | `get_price`; use actual supported tickers. |
| Odyn feature behavior or calculation rules | `search_documents`; it returns documentation excerpts, not an answer. Answer only from the excerpts and name their source titles. An empty `excerpts` means the documentation does not cover it. |

Do not use all tools for every question. Do not call portfolio-data tools just
to explain a general metric. Existing record access remains enforced by the
server and does not authorize writes or unrelated requests.

## Preserve the backend's financial meaning

- Portfolio asset value, total debt and net worth come from the balance-sheet
  tool, never a sum of a holdings list. Label the three concepts separately.
  Net worth is not the asset-only portfolio value. Debt is not asset PnL.
- Match dates and filters when comparing results from multiple tools. Use ISO
  `YYYY-MM-DD` dates and the current date supplied by the host. Clarify an
  ambiguous period or inconsistent range before calling a period tool.
- Leave `currency` unset unless the user explicitly requests a display-currency
  override. The backend then uses the user's configured display currency.
  Supported overrides are USD, EUR, GBP, JPY, CNY, CHF, UAH, BTC, ETH and XAU.
- Label every monetary amount with a known currency. Use an explicit response
  currency or the user's requested override. Do not infer display currency from
  a holding's native asset currency or default to USD. If the tool omits the
  currency and no confirmed display currency is available, disclose that it is
  unspecified and ask for the currency before presenting monetary conclusions.
- Transaction rows preserve their stored/native currency; a requested display
  currency does not by itself prove their values were converted. Respect each
  returned field's units. Percentages and return ratios are separate from money.
- Use `BTC-USD`, `ETH-USD`, and analogous backend symbols for crypto tickers.
  Do not silently widen the user's filters to a larger portfolio scope.
- IRR and TWR describe different effects. Use their backend outputs and units;
  do not invent a metric or calculate an alternative financial return in chat.
- The risk tool simulates today's portfolio mix with fixed weights applied to
  historical asset prices. It is not the user's realized account return and is
  not a forecast. `actualStartDate` is price-data availability, not portfolio
  inception. Use the earliest transaction date for inception if needed and
  available; otherwise state that inception could not be established.
- Reconcile a stated total with any printed breakdown. If the fields cannot be
  reconciled, explain the mismatch rather than inventing a correction.

## Explain results and limitations

Answer in the user's language, using a short explanation grounded in the
returned data. Name the portfolio, period and currency where relevant. For
documentation answers, name the returned source titles and link a source only
when it has an HTTPS link. A source without a link, or with an internal URI such
as `gs://`, is named by its title only; do not turn it into a guessed public URL
or claim the user can open it. Do not invent citations.

The MCP does not expose the current Odyn screen, Horizon configuration or Peace
of Mind status. Explain those features from documentation, or ask for the
specific context. Do not present a general description as the user's live state.

If a response reports an error, unavailable data or empty results, say what is
missing and which conclusion cannot be drawn. Do not invent numbers, sources,
or a successful action. Authentication errors should lead to the supported
reconnection flow; authorization failures do not justify switching accounts
or bypassing access checks.

Provide descriptive analysis and explain metric mechanics. Do not produce
personal recommendations to buy, sell, hold or rebalance particular investments,
guarantee future outcomes, or claim to assess suitability. For an unsupported
action, explain the limitation and offer the relevant supported read workflow
only if it would help with the user's request.
