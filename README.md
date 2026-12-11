# Wimbledon Singles Finals: Tableau Analysis (1877-2026)

Interactive Tableau analysis of 271 Wimbledon singles finals: where champions come from, how
efficiently countries turn finals into titles, and how match duration and set scores have changed.

**Interactive version:** [View on Tableau Public](https://public.tableau.com/app/profile/veronica.low/viz/WimbledonTennisChampionsDataVisualisation/WimbledonChampionNationalitiesandGenderDistribution1877-2026)

**Tools:** Tableau (maps, treemap, scatter, line, parallel coordinates, calculated fields, LOD, pivoted data, custom tooltips)

## About this project
I used Tableau to explore a Wimbledon Singles Finals dataset provided by the University of Technology Sydney. This analysis is aimed at Tennis enthusiasts, commentators, broadcast analysts, players and coaches. 

## Summary
- **Success is concentrated in 3 nations.** The United States (90 champions), United Kingdom (73) and Australia
  (27) account for 190 of 271 titles. Gender splits differ: 63% of US champions are women,
  versus 49% for the UK and 22% for Australia.
- **Reaching more finals does not necessarily mean converting more champions.** The US converts 55.2% of its 163 finals,
  the UK 48.0%. Smaller nations such as Sweden (7 of 9) and Switzerland (69%) convert higher
  shares, though small samples make these rates unstable.
- **Finals have got longer throughout the years.** Median men's final duration rose from about 74.5 minutes in the 1960s
  to 143 in the 1970s and 182.5 in the 2020s. The jump coincides with the start of the Open Era in 1968.
  
## Techniques demonstrated
- Pivoting a dataset so champions and runner-ups are analysed together
- Calculated fields (binned categories, conditional counts, ranks, recoding seeds)
- A level-of-detail expression (FIXED) to flag players with 5+ titles
- Dual-axis map with pie charts, custom tooltips on every chart
- Choosing medians over means for outlier-heavy data

## Key findings

### 1. Champions by country and gender
<img width="1447" height="882" alt="image" src="https://github.com/user-attachments/assets/d7c25969-5193-43c8-bf07-342d9f3633e1" />

**Finding:** The US, UK and Australia lead, with different gender splits.

**What it suggests:** Titles are concentrated in a few countries. The map has no time dimension, so it doesn't show when each country won.

### 2. Conversion rate: finals reached vs finals won
<img width="1448" height="888" alt="image" src="https://github.com/user-attachments/assets/94b3c7a8-93ed-4982-b6e0-14fc91b1f458" />

**Finding:** The US and UK reach the most finals but convert about half of them. Sweden has only
9 finals but converts 77.8%.

**What it suggests:** Volume and efficiency are different. Rates for countries with 1-3 finals are
not reliable (Kazakhstan's 100% comes from a single final).

### 3. Does champion seed relate to match duration?
<img width="1451" height="883" alt="image" src="https://github.com/user-attachments/assets/f0aec8dd-467f-4fd4-aa1f-6cea2f793faa" />
**Finding:** Most champions were seeded in the top few places, but duration varies widely within
every seed, with no obvious relationship. Men's finals extend to longer durations, consistent with
best-of-five vs best-of-three formats.

**What it suggests:** Seed predicts who tends to win more than how long the final lasts. Unseeded (33) and wildcard (34) values are recoded so they can be plotted.

### 4. Median final duration by decade
<img width="1436" height="871" alt="image" src="https://github.com/user-attachments/assets/e990f39d-46d6-4538-8587-7bc4cf4ed256" />
**Finding:** Median duration rises for both genders, most sharply for men from the 1960s to the 1970s.
Women's median rises from 45 minutes in the 1880s to 112 in the 2020s (+149%).

**What it suggests:** The rise coincides with the Open Era, but it may also reflect equipment, court
speed and playing style. Decades with 3-6 finals (1870s, 1910s, 1940s, 2020s) are volatile.

### 5. Top Players vs Other Champions: set scores
<img width="1448" height="887" alt="image" src="https://github.com/user-attachments/assets/b00314fe-f226-4ad4-80aa-85cc1eee0754" />
**Finding:** Top Players (5+ titles) and Other Champions have similar typical set scores. In sets 1-4,
Other Champions reach longer sets (up to 14 games vs 10), and these occurred before tiebreaks were
introduced in 1971. The longest set overall is Federer's 16-14 in 2009.

**What it suggests:** Scoring rules explain much of the difference, so this isn't evidence of different playing skill.

