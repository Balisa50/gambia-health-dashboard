# Gambia Health & Development

65 years of Gambian indicators pulled from the World Bank. Cleaned, charted, and written up for anyone who wants a quick read on where the country has been since 1960.

This is a personal project. I am a Statistics student at KNUST and wanted to apply pandas and matplotlib to data about my own country rather than a textbook dataset.

## What's inside

- 19 indicators across health, education, economy, and demographics
- 13 figures
- A short writeup of what the data shows
- Observations and some open questions at the end

## How to run it

```
pip install -r requirements.txt
python src/fetch_data.py
python src/clean.py
python src/plots.py
```

Or open `notebooks/gambia_analysis.ipynb` and run the cells top to bottom.

## The headline numbers

| Indicator | Earliest | Latest | Change |
|---|---|---|---|
| Life expectancy | 34.6 yrs (1960) | 66.1 yrs (2024) | +91% |
| Infant mortality | 157 per 1,000 (1960) | 33 per 1,000 (2024) | -79% |
| Maternal mortality | 1,454 per 100k (1985) | 354 per 100k (2023) | -76% (still high) |
| Fertility rate | 6.3 (1960) | 3.9 (2024) | -37% |
| Primary enrolment (gross) | 21% (1971) | 100% (2025) | +369% |
| Secondary enrolment (gross) | 7% (1971) | 107% (2021) | +1,434% |
| GDP per capita (current US$) | $94 (1966) | $871 (2024) | +823% |
| GDP per capita PPP | $1,409 (1990) | $3,476 (2024) | +147% |
| Inflation (latest) | - | 11.6% (2024) | volatile |
| Remittances received | $0.3M (1978) | $529M (2024) | huge |
| Population | 398k (1960) | 2.76M (2025) | +593% |
| Urban share | 9% (1960) | 64% (2025) | +609% |

![Headline](figures/05_health_headline.png)

## What the data shows

These are descriptive observations from World Bank series. They show what moved
together over time; they do not show what caused what.

### Life expectancy almost doubled

A baby born in 1960 could expect to live about 35 years; today the figure is
about 66. The rise is mostly steady, with a small dip in the early 1990s.

Life expectancy and infant mortality are very closely correlated (r = -0.997).
That is expected, since deaths in the first year weigh heavily on life
expectancy at birth, so the correlation should not be read as a separate finding.

![Life expectancy](figures/01_life_expectancy.png)

### Infant mortality fell sharply

Infant deaths fell from 157 per 1,000 births in 1960 to 33 today. The
Sub-Saharan African average is around 50 and the world average around 27.

![Infant mortality](figures/02_infant_mortality.png)

### Maternal mortality remains high

Maternal deaths fell from 1,454 per 100,000 births in 1985 to 354 in 2023, a
reduction of about 76%. The current level is still many times higher than in
high-income countries.

![Maternal mortality](figures/03_maternal_mortality.png)

### School enrolment rose steeply

In 1971 fewer than one in five primary-age children were enrolled; the gross
primary enrolment ratio is now about 100%, and secondary enrolment rose from 7%
to 107%. Gross enrolment counts pupils, not learning, and the adult literacy
series has only four data points in 65 years, so learning outcomes cannot be
assessed from this data.

![School enrolment](figures/07_school_enrolment.png)

### Immunisation is high but has slipped

Measles immunisation rose from 69% in 1980 to above 90% in the 2000s, then fell
back to 83% in 2024.

![Immunization](figures/06_immunization.png)

### Income grew, with frequent shocks

GDP per capita rose from $94 in 1966 to $871 in 2024 in current US dollars. In
purchasing-power terms, income per person has roughly doubled since 1990.
Inflation was 11.6% in 2024, there have been six episodes above 15% since 1980,
and two years of negative growth.

![GDP per capita](figures/08_gdp_per_capita.png)

![Macro volatility](figures/09_macro_volatility.png)

### Remittances became large

Remittances received grew from very little in 1978 to $529 million in 2024,
about 22% of GDP.

![Remittances](figures/10_remittances.png)

### The population urbanised quickly

About 91% of Gambians lived in rural areas in 1960; today about 36% do.

![Population & urbanisation](figures/11_population_urban.png)

### Indicators move together

Health, school enrolment, urbanisation and GDP per capita all rise together over
the period, while inflation and growth volatility move separately. Series that
trend over time tend to correlate with each other, so this matrix is a summary,
not evidence of links between them.

![Correlation matrix](figures/12_correlation.png)

![Decade averages](figures/13_decade_averages.png)

## Questions this raises

- How much of the fall in infant mortality came from specific programmes, such
  as immunisation, and how much from broader change?
- What explains the recent slip in measles immunisation coverage?
- How well are students learning, given that enrolment is now near universal?
- How large is the effect of remittance costs on the amount families receive?

Answering any of these would need data and methods beyond this descriptive
exercise.

## Source

All data from the World Bank Open Data API via the `wbdata` Python client. Country code GMB. Indicator codes are in `src/fetch_data.py`. Latest pull: 2025.

## Author

Abdoulie Balisa, BSc Statistics, KNUST.
