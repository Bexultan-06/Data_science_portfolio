# What do highly rated anime have in common?

Team project. Team members: Khamidulla Bexultan (author of this portfolio), Mustafin Rustem, Aizere Dauletbayeva, Temirulan Sabyraly, Tomiris Yerzatkhan, Akmeiir Amirseit.


**My role:** Data Cleaning: Fixing DataTypes, Hangling Missing vallues, Make Useful new features.


## Question

MyAnimeList is a website where fans rate anime and keep lists of what they watch. We wanted to know what the best-rated titles have in common. Do popular titles score higher? Does the format (TV series, movie, short web series) or the number of episodes make a difference?

## Data

- Source: the "Top Anime" ranking pages of MyAnimeList (myanimelist.net/topanime.php). We built the dataset ourselves with a scraper written in Python (`requests` and `BeautifulSoup`): 200 pages with 50 titles each, with a one-second pause between requests.
- One row: one anime title.
- Size: 10,000 rows and 7 variables: title, score, type (TV, Movie, ONA, OVA, Special, TV Special), number of episodes, start date, end date and members (the number of users who added the title to their list).
- The scores run from 6.05 to 9.29. Titles ranked below 10,000 are not in the data, so low-rated anime are missing.
- Cleaning: the number of members was stored as text ("1,270,262 members"), so we turned it into a number. 48 titles have an unknown number of episodes, and we set them to 12, a typical length of one season. Titles without an end date got today's date. We added two columns: how many months a title was on air, and a score group (Low, Medium, High, Top).
- Outliers: we removed titles with an unusually high number of members (the standard IQR rule). This left 8,703 of the 10,000 rows, with at most about 205,000 members each.
- The file `Anime_top_10000.csv` is created by the first cell of the notebook, which takes a few minutes to run.

## Method

We did not build a prediction model. The goal was to describe the ranking, so we used summary statistics, averages by group, charts, and one correlation. Pearson correlation is a number from -1 to 1 that shows how closely two measurements move together: 0 means no link, 1 means a perfect link.

Steps:

1. Scrape the ranking pages and save a CSV file.
2. Check the data: first rows, data types, missing values and duplicates (there were none).
3. Clean it and add the new columns described above.
4. Draw charts for scores, episodes, types and the link between score and members.
5. Answer eight questions: top 10 by score, top 10 by members, which types are most common, average score by type, correlation between score and members, whether longer-running titles score higher, which titles are strong in both score and members, and how the score groups differ.

## Main result

Titles with more members tend to have higher scores: the correlation is 0.42 across the 8,703 titles, a moderate link with many exceptions. Format and length matter little. The average score is 6.98 for movies and 6.75 for TV specials, and the four groups of episode counts all average between 6.86 and 6.94. Our outlier rule removed the 1,297 most popular titles, so the best-known anime are not in these numbers.

![Score against members for 8,703 anime, with a trend line](key_plot.png)

Each dot is one title. The red line is the linear trend. Members is the number of users who added the title to their list.

## What I learned

Most of the work was getting the data into a usable shape: numbers stored as text, missing episode counts and unclear dates. A correlation of 0.42 shows that popular titles tend to score higher, but it does not tell us whether popularity raises the score or the other way around.

## Files

- `Scraping_project.ipynb`: the full analysis, from scraping to results.
- Needs Python with `requests`, `beautifulsoup4`, `lxml`, `pandas`, `numpy`, `matplotlib`, `seaborn` and `scipy`.
