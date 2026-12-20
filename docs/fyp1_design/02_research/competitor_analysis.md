# Product patterns worth testing

The FYP report compares MAE, myPTPTN, Money Manager, Spendee and Expensify. The table below also considers Apple Wallet, Revolut and YNAB as interaction references. The observations come from the linked product guides. The right column proposes tests for PocketLedger. Report comparison (`docs/current_progress/FYP 1.pdf`, p. 16)

| Reference | Documented interaction | Design question for FYP1 |
| --- | --- | --- |
| MAE | Users can categorize cash purchases and filter their expense history. [Maybank Expenses guide](https://www.maybank2u.com.my/iwov-resources/pdf/upload/maeapp/MAEApp_FAQ_202009.pdf#page=25) | Can students find a manually entered campus meal alongside a scanned purchase? |
| myPTPTN | The report describes a student loan portal with disbursement and statement information. Report p. 16 (`docs/current_progress/FYP 1.pdf`, p. 16) | Can students distinguish an expected payment date from a confirmed receipt date without connecting a bank account? |
| Apple Wallet | A recent transaction opens into its details. [Apple support](https://support.apple.com/en-us/104954) | Can a short expense row lead naturally to the receipt image and corrected details? |
| Revolut | Spending analysis can be grouped by category or merchant. [Revolut spending analytics](https://help.revolut.com/en-PL/help/accounts/budget-and-analytics/how-can-i-see-my-spending-and-income-analytics/) | Will students find the purchases behind a week and category when both filters stay visible? |
| Money Manager | The entry form requires account, category and amount. [Realbyte entry guide](https://help.realbyteapps.com/hc/en-us/articles/360043325233-How-to-add-an-income-expense) | How quickly can a student save using the active semester, today's date, a merchant, amount and category? |
| Spendee | Users set limits for category spending. [Spendee budgets](https://help.spendee.com/article/131-budget-my-money) | Does showing actual and planned RM beside each bar make the remaining limit clear? |
| Expensify | SmartScan fills merchant, date and amount. Unclear images and missing details can interrupt recognition. [SmartScan troubleshooting](https://help.expensify.com/articles/new-expensify/reports-and-expenses/Troubleshoot-SmartScan-Issues) | Can students recover from a missing total without retyping the other fields? |
| YNAB | Users allocate money to categories and track what remains in each. [YNAB terminology](https://support.ynab.com/en_us/getting-started-ynab-basics-and-key-terms-BJCaIHaTZe) | Can students distinguish their semester allocation from the cash already received? |

Prioritize two comparisons in the first usability session. Test whether separating pending aid visually prevents a wrong balance estimate, then test whether the original receipt remains readable during edits. Record the exact labels and layout used in each trial.
