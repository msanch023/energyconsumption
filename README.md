# Energy Consumption Heatmap (1980 to 2020)

An interactive world map that shows how much energy each country used, and what kind, from 1980 to 2020.

**Live site:** https://msanch023.github.io/energyconsumption/
**Write-up:** [writeup.html](writeup.html)

## At a glance

- **Question:** How does energy use, and the mix of energy sources, differ between countries and change over time?
- **Data:** [Our World in Data energy dataset](https://github.com/owid/energy-data) joined to world country shapes from [geojson-maps.ash.ms](https://geojson-maps.ash.ms/).
- **Approach:** Cleaned and merged the data with pandas and GeoPandas, summed consumption across energy types, and colored each country by the z-score of its total use so smaller countries still show change next to China and India.
- **Features:** Year slider, a green color scale, and a click tooltip that breaks a country's use down by energy type in terawatt hours.
- **Tools:** Python (pandas, GeoPandas, NumPy, SciPy), D3.js, HTML, CSS, JavaScript.

## Data cleaning highlights

- Kept only countries whose ISO codes appear in the map file.
- Limited the years to 1980 to 2020, because most countries have no recorded data before 1980.
- Mapped USSR data for 1980 to 1984 onto Russia's shape so the map isn't blank there, and labeled it USSR in the tooltip.

## Files

| File | What it is |
|---|---|
| `merge.py` | Cleans and merges the raw data and writes `data.json` |
| `owid-energy-data.csv` | Raw energy data from Our World in Data |
| `geo.json` | World country shapes |
| `data.json` | Merged data the map reads |
| `index.html`, `script.js`, `style.css` | The interactive map |
| `writeup.html` | Full project write-up |

## Run it locally

```bash
pip install -r requirements.txt
python merge.py              # rebuilds data.json
python -m http.server 8000   # then open http://localhost:8000
```
