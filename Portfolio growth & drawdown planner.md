# Portfolio growth & drawdown planner

Enter your household, accounts, contributions and life events. The plan projects balances, income and federal income taxes year by year, in today’s dollars.

## Portfolio value by account

Stacked by account; the top edge is the total.

## Monte Carlo: range of portfolio outcomes

Running simulations…

## Portfolio returns over time

## Income over time

Gross income by source. Capital gains are the gains realized when you sell investments to cover spending.

## Federal income taxes paid

Ordinary income tax (including taxable Social Security) and capital gains tax.

## Tax rates: marginal and effective

Solid lines are marginal rates: the statutory federal bracket (10% to 37% ordinary, 0%, 15% or 20% capital gains) that applies to your last dollar of income. Dashed lines are total (effective) rates: ordinary income tax as a share of ordinary income (wages, other income, Social Security and retirement account withdrawals), and capital gains tax as a share of realized gains, shown as 0% in years with no gains. Social Security taxability changes how much of your income is taxed, not the bracket rate, so it shows up in the dashed total rates instead.

Year-by-year table

| Year | Age | Portfolio | Income | Expenses | Taxes | RMD | Optimizer withdrawals | Moved to Roth | Moved to taxable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Assumptions and caveats

Estimates only, not tax or financial advice. Simulated returns and inflation follow independent normal distributions, so real markets can have fatter tails and returns and inflation can move together. Model uses 2026 federal brackets, standard deductions and capital gains thresholds held constant in today’s dollars; no state tax, FICA, contribution limits or Social Security spousal and survivor benefits. Full retirement age is assumed to be 67. Required minimum distributions use the IRS Uniform Lifetime Table and begin at age 73 (born 1951 to 1959) or 75 (born 1960 or later), with birth year estimated from your current age. They are taken before other withdrawals, and any amount left after spending and tax is reinvested in your first investment account. Inherited IRAs show a zero balance, with no withdrawals, until the year of the original owner’s death; until then the balance you enter is held flat, and it appears at exactly that value in the year of death, available from the next year; it compounds with market returns from then on. Inherited IRAs follow the 10-year rule (by default, traditional balances are paid out as level inflation-adjusted amounts over the remaining years, sized using each account\\u2019s expected return, to avoid a large final-year tax spike, while Roth balances stay invested until the deadline): the account is emptied by the end of the tenth year after the original owner’s death, with annual distributions in the years before that only if the owner died on or after their required beginning date (approximated using the single life table). Inherited accounts are drawn before your own retirement accounts, and inherited Roth balances are tax-free. The Optimized order tests several tax-bracket targets on the expected-return path and keeps the one with the highest end-of-plan value, counting pre-tax balances net of an assumed 22% tax. Each year it fills that bracket with pre-tax withdrawals, converts any excess to Roth, then draws taxable accounts, and the Monte Carlo runs reuse the chosen target. Unless you choose another withdrawal order in the Household settings, other withdrawals draw from investment accounts first, then IRA/401(k)/403(b), then Roth. Contributions to IRA, 401(k) and 403(b) are treated as pre-tax.

Import accounts from file