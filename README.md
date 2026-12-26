# City Pulse · New York yellow taxis

**[Open the live demo](https://mohamedhakim112.github.io/nyc-taxi/)** · [Download the offline version](https://raw.githubusercontent.com/mohamedhakim112/nyc-taxi/main/index.html)

Choose **Weekdays** and switch between **Peak** and **Off-peak** to compare fares and travel times.

[![City Pulse taxi dashboard with time filters and trip statistics](preview.png)](https://mohamedhakim112.github.io/nyc-taxi/)

For offline use, save the linked HTML file and open it in a browser. The data used by the demo is embedded in the file.

## January 2024 in numbers

The [analysis notebook](analysis.ipynb) records 2,786,363 trips after cleaning. Peak trips were shorter in distance, took slightly longer and cost $0.65 less on average in this sample.

| Pickup period | Trips | Mean fare | Mean distance | Mean duration |
| --- | ---: | ---: | ---: | ---: |
| Peak | 1,058,144 | $17.55 | 3.12 mi | 15.18 min |
| Off-peak | 1,728,219 | $18.20 | 3.38 mi | 14.82 min |

Peak hours cover pickups from 07:00 through 09:59 and 16:00 through 19:59. The fare comparison groups trips by pickup time. It does not control for route or distance.

## Run the analysis

Run these commands inside this directory in a Python environment.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open [analysis.ipynb](analysis.ipynb) and run the cells in order. The notebook downloads the [January 2024 yellow taxi Parquet file](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet) from the NYC Taxi and Limousine Commission. It keeps the timestamp types from Parquet, filters records, derives trip features and compares peak fares with a two-sample test. The final section explores correlations and principal components.

Allow enough memory for several million rows. The dashboard contains a saved snapshot and does not refresh when the notebook runs.
