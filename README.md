# Hilite Mall Visitor Experience Survey

A group data analytics project for the Route Upskill Academy Real-World Project (Excel + Power BI). We surveyed visitors at Hilite Mall, Kozhikode, cleaned the responses, and built a Power BI dashboard to find out what drives satisfaction and spending.

## Problem statement

What drives visitor satisfaction and spending at Hilite Mall, and what should it improve?

## Data

- **Source:** anonymous Google Form survey, 87 responses
- **Collected:** 26 Nov, 27 Nov and 3 Dec 2026 (all weekdays)
- **Fields:** gender, age group, occupation, residence, visit purpose, visit frequency, time of day, time spent, spend range, ratings (cleanliness, safety, facilities, overall satisfaction), top improvement area, would recommend
- **Privacy:** no names, phone numbers or email addresses were collected

## Process

1. **Collect:** Google Form shared by QR code and link
2. **Clean (Power Query):** standardised spend labels, set data types, added helper columns (`Satisfied_Flag`, `Age_Band`, `Spend_Order`, `Time_Order`)
3. **Analyse (Power BI):** DAX measures, KPI cards, slicers and charts across 3 dashboard pages

## Key findings

- 85% of visitors rate their overall experience 4 or 5, and 80% would recommend the mall
- Average ratings: cleanliness 4.32, safety 4.29, facilities 4.26 (out of 5)
- Shopping visitors spend the most: 47% spend Rs. 2,000 or more, against 11% of time-pass visitors
- 66% of visits happen in the evening or at night
- Pricing, facilities, food options and crowds are the most named problems; 38% say nothing needs improving

## Recommendations

1. Convert time-pass visitors into shoppers with offers and events
2. Improve facilities and parking
3. Review pricing and food options
4. Plan for evening and night crowds

## Limitations

- 87 responses from one mall, so findings are indicative, not conclusive
- Collected on three weekdays only, so there is no weekend comparison
- 52% of respondents are aged 18-25
- 22 responses were collected within a single hour on 3 Dec
- Spend and ratings are self-reported

## Repository structure

```
.
├── README.md
├── data/
│   ├── raw/        # Google Form export (unchanged)
│   └── cleaned/    # cleaned dataset
├── dashboard/      # Power BI (.pbix) file
└── presentation/   # slide deck
```

## Tools

Google Forms, Power Query, Power BI Desktop (DAX)
