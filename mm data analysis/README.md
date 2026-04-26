# MM Data Analysis

Jupyter notebooks and collected CSV data from HaLow experiments. The notebooks were built for fast experimentation and plotting during data collection — use them as starting points and adapt as needed for new datasets or reporting.

## Notebooks

### [data_rate.ipynb](data_rate.ipynb)
Analyzes UDP throughput across different bandwidth and packet-size configurations.

Data files in [data_rate/](data_rate/):
- `data_rate_max_runs.csv` — runs at maximum offered load to find peak throughput
- `lower_data_rate_smaller_packet_size_runs.csv` — runs at reduced bandwidth with small packets (IoT-representative)

### [halow_mcu_data.ipynb](halow_mcu_data.ipynb)
Compares HaLow-side and MCU-side measurements for the same set of runs. Useful for checking how much the host MCU's own overhead affects reported metrics.

Data files in [halow and mcu data/](halow%20and%20mcu%20data/):
- Files are named `{source}_{bandwidth}_{data_rate}_{packet_size}.csv`
  - `source`: `HaLow` (radio-side) or `MCU` (host-side)
  - `bandwidth`: `1MHz` or `8MHz` channel width
  - `data_rate`: offered load in kbps (e.g. `5kbs`, `100kbs`, `16000kbs`)
  - `packet_size`: UDP payload size in bytes (`200` or `1470`)

### [penetration.ipynb](penetration.ipynb)
Analyzes signal quality and throughput as a function of distance and physical obstructions.

Data files in [penetration/](penetration/):
- `distance_penetration_reordered_runs.csv` — varying distance between node and AP
- `meat_signal_penetration_runs.csv` — penetration through a meat medium (useful for biomedical/body sensor use cases)

### [power_data.ipynb](power_data.ipynb)
Analyzes device current/power consumption across bandwidth, data rate, and packet size configurations.

Data files in [power/](power/):
- Files are named `{bandwidth}_{data_rate}_{packet_size}.csv`
  - `bandwidth`: `1MHz` or `8MHz`
  - `data_rate`: offered load in kbps (e.g. `20kbs`, `200kbs`, `19000kbs`)
  - `packet_size`: `200` or `1470` bytes

## Environment

Dependencies are managed with a virtual environment in `.venv/`. To activate:

```bash
# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

Then launch Jupyter:

```bash
jupyter notebook
```
