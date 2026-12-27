# JB Price Skyline

**Home sales in Johor Bahru in 3D, 2021 to 2026, seen from the rules for foreign buyers.**

48,635 recorded home sales in the district of Johor Bahru, on a 3D map with high-rise homes, landed estates and new projects. The map opens at Bukit Chagar, the station of the RTS Link to Singapore, which is under construction. Buildings and estates are coloured by price band, and a click shows prices, completion year and the number of sales of RM1m or more.

- **3D map:** https://likrentai.github.io/jbpriceskyline/
- **Case study:** https://likrentai.github.io/jbpriceskyline/case-study.html ([PDF](docs/case-study.pdf))

![The centre of Johor Bahru in 3D, looking north, with high-rise homes in the colours of their price band and new projects as diamonds](docs/images/cslead.jpg)

## What I found

- **New projects ask well above recent sale prices.** 7 of 8 projects start above the median of recorded sales nearby, with a median difference of 42%. Against homes of a similar size, all 5 that can be compared ask more, by 7% to 62%.
- **Many more high-rise homes are on the way.** About 34,700 are announced in 27 projects (a rough figure), against about 4,300 recorded high-rise sales a year.
- **Most homes of RM1m or more are landed.** 83% of these sales are landed homes. Only 6% of the high-rise sales reach RM1m, and ten sites hold 79% of those.
- **RM1m buys much more space in a landed home.** The median home sold for about RM1m was 1,141 sq ft for a serviced apartment and 1,851 sq ft for a terraced house.
- **Landed homes have moved ahead since 2024.** Compared with themselves, landed and high-rise prices kept pace until 2023. From 2021 to 2024 landed homes rose by 11.5% and high-rise homes by 6.8%.
- **Homes below RM1m** are mostly closed to foreign buyers, as far as guides report. The case study describes the exceptions and the purchase costs.

The sales are recorded transfers, from developers and between owners: the data does not say which. Details and limits are in the case study.

## How it is built

| Notebook | What it does |
|---|---|
| 00feasibilitycheck | Reads the sales files, checks what they hold and tests how many sales can be placed. |
| 01jbdownloads | Downloads the map layers and buildings of the district in tiles of 3 km. |
| 02jbschemes | Places the high-rise schemes on their buildings, with heights and completion years. |
| 03landedestates | Places the landed estates by name and by the roads in the sales file. |
| 04newprojects | Compares the starting prices of new projects with recorded sales nearby. |
| 05webdata | Writes the files for the map and works out how prices changed over time. |
| 06casestudy | Draws the charts in the case study. |

The map (docs/index.html) uses deck.gl 9.4.1 with no basemap. Other buildings are loaded in tiles of 3 km (docs/data/tiles) as the view comes near them.

To run the notebooks: create a Python 3 virtual environment and `pip install -r requirements.txt`. Two inputs are not in this repository:

- **Sales:** download NAPIC's Open Transaction Data for Johor (residential and commercial) into data/raw.
- **New projects:** the two tables read by `00` and `04` (newprojects.csv and newprojectsadded.csv) are not published, because they also hold prices from other sources that the developers have not confirmed. The results are in docs/data/projects.json.

The OpenStreetMap and Overture downloads are made by the notebooks and stored in data/. The tables in data/ with completion years, building heights and stations were made by hand, with their sources.

To view the pages on your own computer, run `python -m http.server 8000` inside docs and open http://localhost:8000/.

## Data and credits

- **Sales:** National Property Information Centre (NAPIC), Valuation and Property Services Department (JPPH), Ministry of Finance Malaysia, Open Transaction Data, January 2021 to September 2026.
- **Buildings, estates, streets, rail, parks, water and boundary:** OpenStreetMap contributors (ODbL), via Overpass and Nominatim.
- **Outlines and heights of other buildings:** Overture Maps Foundation.
- **New projects:** developers' pages, announcements and listings, press reports and property sites. Each project has its link on the map where one was found.
- **Rules (as at December 2026):** Ministry of Tourism, Arts and Culture (MOTAC), and property and visa guides named in the case study.
- **Unsold homes:** Malay Mail, 10 September 2026, on the official report.

This is an independent project, not affiliated with or endorsed by any of the sources or developers, and not financial or legal advice.

## Licence

Code (notebooks and the HTML pages): MIT, see LICENSE. The processed data in docs/data are derived from the sources above and remain under their terms (OpenStreetMap data under the ODbL). Fonts in docs/fonts and data/fonts (Bricolage Grotesque, Newsreader): SIL Open Font License.

Lik Ren Tai, December 2026
