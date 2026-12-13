# Gold Price Analysis (Power BI)

Daily gold futures prices from 2 January 2020 to 16 February 2026 (1,358 trading days), analysed in Power BI with DAX measures for yearly highs and lows.

## Questions it answers

- How has the gold price moved across years and months?
- What was the highest and lowest price in each year?
- What are the overall maximum, minimum and average prices in the period?
- Which months are stronger or weaker?

## What is in the report

One page:

- line chart: price by year
- combo chart (line and column): maximum and minimum price per year
- matrix: price by year and month
- four KPI cards: `Max_Price`, `Max_Price_Per_Year`, `Min_Price_Per_Year`, `Average_Price`
- Year and Month slicers

## DAX measures

```dax
Max_Price = MAX('Gold Futures Historical Data'[Price])

Average_Price = AVERAGE('Gold Futures Historical Data'[Price])

Max_Price_Per_Year =
CALCULATE(
    MAXX(
        FILTER(
            'Gold Futures Historical Data',
            NOT(ISBLANK('Gold Futures Historical Data'[Price])) &&
            NOT(ISBLANK('Gold Futures Historical Data'[Year]))
        ),
        'Gold Futures Historical Data'[Price]
    ),
    ALLEXCEPT('Gold Futures Historical Data', 'Gold Futures Historical Data'[Year])
)

Min_Price_Per_Year =
CALCULATE(
    MINX(
        FILTER(
            'Gold Futures Historical Data',
            NOT(ISBLANK('Gold Futures Historical Data'[Price]))
        ),
        'Gold Futures Historical Data'[Price]
    ),
    ALLEXCEPT('Gold Futures Historical Data', 'Gold Futures Historical Data'[Year])
)
```

`ALLEXCEPT` removes the filter from every column except `Year`, so each row of the visual is evaluated against its own year while the month and other filters still apply. `MAXX` and `MINX` then pick the extreme price in that filtered table.

## Data

One table, `Gold Futures Historical Data`, with four columns: `Date`, `Price`, `Year`, `Month`. 1,358 rows covering 2020 to 2026.

Power Query promoted the headers, set the types (date, number, whole number, text), and filtered out rows with blank values in `Date`, `Price`, `Year` and `Month`.

This is public gold futures price data, not company or personal data.

## How to open it

Open `gold-price-analysis.pbix` in Power BI Desktop (free). The data is stored inside the file, so the report opens without the CSV.

The Power Query source points at a CSV file on the machine where the report was built. To refresh it with your own copy of the data, open **Transform data > Data source settings** and change the file path.

## Notes

- The report title text says 2019-2026; the data in the file starts in January 2020.
- The yearly line chart and the year-by-month matrix use `Sum of Price`, which adds the daily prices in each period rather than averaging them. The cards and the max/min combo chart use the DAX measures. Switch those two visuals to `Average` if you want a price level rather than a sum.
