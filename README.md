# Top 20 Chess Players: 2000 to 2021

Exploratory data analysis of the January world top 20 chess ratings, using Python and pandas.

Dataset: https://www.kaggle.com/datasets/medaxone/top-20-chess-ratings-20002021

The data has 440 rows (22 January snapshots times 20 players) with the columns Position, Name, ELO, Date and Age. There are no missing values.

## Questions and findings

**1. Who has the highest rating in the file?**
Magnus Carlsen, with 2872. He reached it twice, in January 2014 and January 2020.

**2. Who appears in the top 20 most often?**
Kramnik and Anand, both in all 22 years. Svidler and Topalov follow with 20. Carlsen appears 14 times because he entered the list later.

**3. Who is ranked number 1 most often?**
Carlsen (12 times, every year from 2010 to 2021), Kasparov (7 times, 2000 to 2006), Topalov (2) and Kramnik (1). The highest ratings and the longest presence belong to different players.

**4. How did Carlsen's rating change over time?**
It climbed from 2733 in 2008 to 2872 in 2014, dipped to 2834 in 2018, then recovered to 2872 in 2020. His range is 139 points.

**5. What was the average age of the top 20 each year?**
It was lowest in 2008 (28.2) and highest in 2020 (32.0). The top 20 has become older since about 2012, though the change is under 4 years.

## Methods

pandas functions used: `read_csv`, `to_datetime`, `rename`, `sort_values`, `describe`, boolean filtering, `value_counts`, `groupby` and `plot`.

## Limitations

The data only covers January of each year, so ratings during the rest of the year are not shown.
