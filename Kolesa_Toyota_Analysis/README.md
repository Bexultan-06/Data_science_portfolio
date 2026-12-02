# What sets the price of a Toyota on Kolesa.kz?

Team project. Team members: Khamidulla Bexultan (author of this portfolio), Serikov Nurbolat, Ayazhan Aitzhanova, Akslu Myrzagali.

**My role:** Data Parsing

## Question

Toyota is the most common car brand on the Kazakhstan used-car market. We wanted to know what sets the asking price of a Toyota: its age, mileage, body type, or whether it is new. We also tested whether a model can predict the price from the details in a listing.

## Data

- Source: the Toyota section of Kolesa.kz, one of the largest car sale sites in Kazakhstan. We collected the listings with a scraper written in Python (`requests` and `BeautifulSoup`), page by page, with a one-second pause between requests.
- One row: one car listing. The price is the asking price of the seller, not the price the car was finally sold for.
- Size: about 10,000 listings were collected. After removing 492 duplicates and 10 incomplete rows, 9,517 rows remain, with 10 variables: title, price (Kazakhstani tenge, KZT), production year, body type, engine volume (litres), fuel, gearbox, mileage (km), colour, and condition (new or used).
- Prices go up to 76.7 million KZT. The median price is 7.6 million KZT.
- Cleaning: prices were text like "10 100 000 ₸", so we turned them into numbers. Mileage was missing for 2,347 listings. For new cars we set it to 0, and for the rest we used the median mileage of cars from the same year. Missing colours were marked "unknown".
- New columns: car age, age group, log of mileage, mileage per year, how often the model appears in the data, and a comparison of each car's mileage with similar cars.
- The data file is `Scraped_Data.csv`.

## Method

First we explored the data with charts and a correlation table. We tested whether new and used cars differ in price with Welch's t-test, which compares the averages of two groups. We ran it on the log of the price, because prices are skewed and the log makes them more even.

Then we trained two models to predict the log of the price: Random Forest and XGBoost. Both are tree-based models that handle price drops that are not a straight line, such as the steep loss in the first years, and they work with many categories. We trained on 80% of the listings and measured the error on the other 20%. We report R² (the share of price differences the model explains, where 1 is perfect) and the mean absolute error in tenge.

## Main result

Age is the clearest price driver: the median asking price falls from 23.7 million KZT for cars up to 2 years old to 3.4 million KZT for cars over 20 years old, and new cars have a median of 25.2 million KZT against 7.5 million for used ones (the test gives a p-value far below 0.05). Higher mileage goes with a lower price (correlation of -0.54), and SUVs cost far more than sedans on average (20.6 million against 7.5 million KZT), while sedans are the most common body type, with 4,867 of the 9,517 listings. Both models predict the price with an R² of about 0.91 and a typical error of about 1.5 million KZT, compared with about 6.4 million KZT if we always guessed the median price.

![Median price by car age group, in million KZT](key_plot.png)

## What I learned

Our first models scored an R² of 0.99, which looked too good. It came from columns calculated from the price itself, such as the median price of similar cars, so the model was partly reading the answer. After we removed them, the score fell to a realistic 0.91. A result that looks too good is worth checking before it goes into a report.

## Files

- `Toyota_analysis.ipynb`: the full analysis, from scraping to models.
- `Scraped_Data.csv`: the cleaned data.
- Needs Python with `requests`, `beautifulsoup4`, `lxml`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn` and `xgboost`.
