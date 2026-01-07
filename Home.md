Welcome to the tasty-transact-csv wiki!


## Tasty Trade csv file

We exported the transactions csv file, now let's analyse the contents.

### Data issues
#### 1. Coma separator
Amounts include curency thousands separator, messing-up with the csv format. However the amounts are at least between quotes:
```
2025-01-06T16:34:02+0200,Trade,Buy to Open,BUY_TO_OPEN,XSP   250516P00590000,Equity Option,Bought 1 XSP 05/16/25 Put 590.00 @ 13.75,"-1,375.00",1,"-1,375.00",-1.00,-0.12,100,XSP,XSP,5/16/25,590.0,PUT,359515369,"-1,376.12",USD
2025-01-06T16:33:15+0200,Trade,Buy to Close,BUY_TO_CLOSE,U     250221C00035000,Equity Option,Bought 1 U 02/21/25 Call 35.00 @ 1.04,-104.00,1,-104.00,0.00,-0.12,100,U,U,2/21/25,35.0,CALL,359505318,-104.12,USD
2025-01-06T16:33:15+0200,Trade,Sell to Close,SELL_TO_CLOSE,U     250221C00025000,Equity Option,Sold 1 U 02/21/25 Call 25.00 @ 3.14,314.00,1,314.00,0.00,-0.13,100,U,U,2/21/25,25.0,CALL,359505318,313.87,USD
2025-01-04T22:29:07+0200,Money Movement,Balance Adjustment,,,,Regulatory fee adjustment,-0.05,0,,--,0.00,,,,,,,,-0.05,USD
2025-01-03T23:00:00+0200,Receive Deliver,Expiration,SELL_TO_CLOSE,TLRY  250103C00001500,Equity Option,Removal of 1.0 TLRY 01/03/25 Call 1.50 due to expiration.,0.00,1,0.00,--,0.00,100,TLRY,TLRY,1/03/25,1.5,CALL,,0.00,USD
2025-01-03T23:00:00+0200,Receive Deliver,Expiration,SELL_TO_CLOSE,NVAX  250103C00009000,Equity Option,Removal of 1.0 NVAX 01/03/25 Call 9.00 due to expiration.,0.00,1,0.00,--,0.00,100,NVAX,NVAX,1/03/25,9.0,CALL,,0.00,USD
2025-01-03T21:34:37+0200,Trade,Sell to Close,SELL_TO_CLOSE,MCHP  250110C00057000,Equity Option,Sold 1 MCHP 01/10/25 Call 57.00 @ 1.84,184.00,1,184.00,0.00,-0.13,100,MCHP,MCHP,1/10/25,57.0,CALL,359425546,183.87,USD
2025-01-03T21:34:37+0200,Trade,Buy to Close,BUY_TO_CLOSE,MCHP  250110C00059500,Equity Option,Bought 1 MCHP 01/10/25 Call 59.50 @ 0.65,-65.00,1,-65.00,0.00,-0.12,100,MCHP,MCHP,1/10/25,59.5,CALL,359425546,-65.12,USD

```
#### 2. Money movement

```
2025-04-05T00:00:00+0300,Money Movement,Transfer,,,,Journal to account 5WZ05866,-500.00,0,,--,0.00,,,,,,,,-500.00,USD
2025-04-05T00:00:00+0300,Money Movement,Dividend,,SGOV,Equity,ISHARES TRUST,-0.35,0,,--,0.00,,,,,,,,-0.35,USD
2025-04-05T00:00:00+0300,Money Movement,Dividend,,SGOV,Equity,ISHARES TRUST,3.46,0,,--,0.00,,,,,,,,3.46,USD
2025-03-29T20:02:51+0200,Money Movement,Balance Adjustment,,,,Regulatory fee adjustment,-0.06,0,,--,0.00,,,,,,,,-0.06,USD
2025-03-22T20:43:58+0200,Money Movement,Balance Adjustment,,,,Regulatory fee adjustment,0.00,0,,--,0.00,,,,,,,,0.00,USD
2025-03-21T23:00:00+0200,Money Movement,Dividend,,IWM,Equity,ISHARES RUSSELL 2000 ETF,-0.05,0,,--,0.00,,,,,,,,-0.05,USD
2025-03-21T23:00:00+0200,Money Movement,Dividend,,IWM,Equity,ISHARES RUSSELL 2000 ETF,0.46,0,,--,0.00,,,,,,,,0.46,USD
2025-03-17T23:00:00+0200,Money Movement,Credit Interest,,,,INTEREST ON CREDIT BALANCE,0.01,0,,--,0.00,,,,,,,,0.01,USD```

### Fields

```bash
head -1 tastytrade_transactions_history_x5WY77777_250101_to_251125.csv
Date,Type,Sub Type,Action,Symbol,Instrument Type,Description,Value,Quantity,Average Price,Commissions,Fees,Multiplier,Root Symbol,Underlying Symbol,Expiration Date,Strike Price,Call or Put,Order #,Total,Currency

cat  tastytrade_transactions_history_x5WY77777_250101_to_251125.csv | wc -l
     863

head -1  tastytrade_transactions_history_x5WY77777_250101_to_251125.csv | tr , "\n"
Date
Type
Sub Type
Action
Symbol
Instrument Type
Description
Value
Quantity
Average Price
Commissions
Fees
Multiplier
Root Symbol
Underlying Symbol
Expiration Date
Strike Price
Call or Put
Order #
Total
Currency

head -1  tastytrade_transactions_history_x5WY77777_250101_to_251125.csv | tr , "\n" | wc -l
      21

head -1  tastytrade_transactions_history_x5WY77777_250101_to_251125.csv | cut -f19 -d","
Order #

cat  tastytrade_transactions_history_x5WY77777_250101_to_251125.csv | cut -f19 -d","
Order #

422297191
422297191
421122704
421122704
421933117
422144687
422144687
421667920
396047463


359532215
55.0
359525814
585.0
590.0
359505318
359505318

#...

359425546
359425546
359346999
359346999
359346999
359346999
359331293
359331293
359329046
359325494
359243736
```