Welcome to the tasty-transact-csv wiki!


## Tasty Trade csv file

We exported the transactions csv file, now let's analyse the contents.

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