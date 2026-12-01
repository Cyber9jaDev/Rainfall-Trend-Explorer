# Ibadan Rainfall Trend Explorer

An exploratory analysis of 30+ years of daily rainfall and temperature in Ibadan, Oyo State, Nigeria, using NASA POWER satellite-derived climate data.

## Question

Has rainfall in Ibadan changed since 1990? Specifically:

1. Has total yearly rainfall increased, decreased, or stayed the same?
2. Has the distribution of rainfall across the months shifted?
3. Does the rainy season now start later (or earlier) than it did in the 1990s?

These questions matter for farmers in southwest Nigeria, who time planting around the onset of the rains, and for soil and water conservation planning.

## Data

- **Source:** [NASA POWER](https://power.larc.nasa.gov/) Data Access Viewer, Agroclimatology community
- **Location:** Ibadan (approximately 7.38° N, 3.90° E)
- **Period:** 1990 to present, daily resolution
- **Variables:**
  - `PRECTOTCORR`: precipitation (mm/day)
  - `T2M`: mean air temperature at 2 m (°C)
  - `T2M_MAX` / `T2M_MIN`: daily maximum and minimum temperature (°C)

NASA POWER values are modelled and satellite-derived, not ground station measurements, so they are best used for trends rather than exact daily values.

## Methods

- Load and clean the daily data with pandas (handle missing-value codes, parse dates)
- Resample to monthly and yearly totals
- Plot long-term trends with rolling averages
- Compare monthly rainfall patterns across decades
- Estimate rainy-season onset each year using a cumulative rainfall threshold method from published West African studies

## Project status

🚧 In progress. This is my first data science project, built while learning pandas and data visualisation.

- [x] Repository set up
- [ ] Download and load the data
- [ ] Clean the data
- [ ] Yearly and monthly rainfall trends
- [ ] Decade comparison
- [ ] Rainy-season onset analysis
- [ ] Summary of findings

## Results

To be added as the analysis progresses.

## Repository structure

```
ibadan-rainfall/
├── data/
│   └── raw/            # NASA POWER CSV downloads (unchanged)
├── notebooks/
│   └── 01_exploration.ipynb
├── figures/            # Saved charts
└── README.md
```

## How to run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/ibadan-rainfall.git
   cd ibadan-rainfall
   ```
2. Install the dependencies:
   ```bash
   pip install pandas matplotlib jupyter
   ```
3. Open the notebook:
   ```bash
   jupyter notebook notebooks/01_exploration.ipynb
   ```

Or open the notebook directly in Google Colab.

## Tools

Python, pandas, matplotlib, Jupyter / Google Colab

## Author

Oladapo Ayodeji, Agricultural and Environmental Engineering graduate, University of Ibadan

## Data acknowledgement

These data were obtained from the NASA Langley Research Center (LaRC) POWER Project funded through the NASA Earth Science/Applied Science Program.
