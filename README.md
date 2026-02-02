# California-Groundwater-nitrate-analysis
data-driven analysis of California groundwater nitrate trends and regulatory exceedances using GMA datasets.
## Overview
This project analyzes long-term groundwater nitrate concentrations in
California, focusing on Tulare and Monterey counties. The analysis identifies
temporal trends, rolling averages, statistical anomalies, and EPA regulatory
exceedances.

## Methodology
- Filtered GAMA groundwater data to nitrate-related analytes
- Cleaned invalid dates and non-numeric measurements
- Normalized chemical units (mg/L, mg/L as N)
- Focused analysis on Tulare and Monterey counties
- Computed rolling averages (10-sample window)
- Detected anomalies using z-score analysis
- Flagged EPA Maximum Contaminant Level (MCL) exceedances (10 mg/L)

## Results
### Groundwater Nitrate Trends
![Nitrate Trends](results/nitrate_trends.png)

### Rolling Average Nitrate Levels
![Rolling Average](results/rolling_average.png)

### Detected Anomalies
![Anomalies](results/anomalies.png)

## Data Source
Groundwater Ambient Monitoring and Assessment (GAMA) Program  
California State Water Resources Control Board

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Repository Structure
