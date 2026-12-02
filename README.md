# SuburbIQ

**Franchise site intelligence for Sydney: data-driven decisions before the lease is signed.**

SuburbIQ helps franchise development managers and retail investors decide which Sydney suburb to expand into. Pick a suburb and a business category, and it scores the location using 311,266 points of interest from Foursquare's open places dataset, maps every competitor, and lets you question the numbers through a built-in AI analyst.

Built for the [SUDATA](https://www.sudata.com.au/) Data-Hack 2026 (Theme 2: Foursquare Location Data) at the University of Sydney.

## Features

- **Saturation score (0–100):** competitor density per km², normalised against Sydney's 95th percentile.
- **Opportunity score (0–100):** a weighted metric of saturation (60%), anchor strength (25%) and category gaps (15%).
- **Competitor map:** every competing business plotted, with separate markers for corporate chains and independents.
- **Anchor business analysis:** counts of foot-traffic generators (offices, transport, hospitals, schools) to validate demand.
- **Category gaps:** retail categories that are undersupplied in the suburb compared with Sydney averages.
- **Suburb comparison:** two suburbs side by side with synchronised maps and benchmarks.
- **AI co-pilot:** a chat analyst (Llama 3.3 70B on Groq) that reads the live dashboard metrics and answers questions such as "Is the foot traffic here strong enough to offset the competition?", ending in a go / no-go verdict.
- **PDF export:** download the analysis as a report.
- **Cascading filters:** the category list only shows categories with data for the selected suburb, so there are no empty screens.

## Tech stack

| Layer | Technology |
|---|---|
| AI analyst | Groq (Llama 3.3 70B) |
| Data processing | Polars, PyArrow |
| Geospatial | GeoPandas, Shapely (point-in-polygon joins) |
| Storage | SQLite with pre-aggregated statistics |
| Frontend | Streamlit with custom CSS |
| Visualisation | Folium, Plotly |

## Getting started

```bash
git clone https://github.com/nova6709/suburbiq.git
cd suburbiq
pip install -r requirements.txt
```

The AI co-pilot needs a [Groq API key](https://console.groq.com/). Create `.streamlit/secrets.toml`:

```toml
GROQ_API_KEY = "your_groq_key_here"
```

Then run the app:

```bash
streamlit run app/app.py
```

On first run the app downloads the pre-built SQLite database into `data/`. Everything except the AI co-pilot works without an API key.

## Project structure

```
app/app.py          Streamlit app: scoring, maps, comparison, AI co-pilot, PDF export
.streamlit/         Theme configuration
DEMO_SCRIPT.md      Walkthrough used for the hackathon demo
requirements.txt    Python dependencies
```

## Commercial case

Site selection is a high-stakes decision: one bad location can cost a franchise $200K–$2M. SuburbIQ targets the self-serve mid-market (franchise development managers, commercial property developers and small businesses) as a subscription product, in a market of 1,300+ franchise systems in Australia.

## Acknowledgements

Thanks to my teammates Vanco and Yu Chien for their work on the features, slides and pitch, and to COMM-STEM and SUDATA for organising the hackathon.
