# Preschool Education Resource Adjustment under Demographic Change: Evidence from Shanghai, 2020–2025

**Author:** Xue Jiayi

## Project overview

This project examines changes in preschool enrollment and educational resource allocation in Shanghai from 2020 to 2025. The analysis focuses on city-wide annual totals for preschool enrollment, kindergartens, full-time teachers, and building floor area.

The project uses descriptive statistics, fixed-base indices (2020 = 100), annual change rates, and relative resource allocation indicators.

## Data

Shanghai Municipal Education Commission, education statistics: basic statistics of kindergartens by district, 2020–2025.

https://edu.sh.gov.cn/xxgk2_zhzw_tjsj_01/index.html

The workbook contains data for the city and its 16 administrative districts. The analysis uses the published city totals; district data are used for consistency checks.

## Project files

- `article.pdf`: research paper.
- `analysis.ipynb`: Python notebook with the analysis and visualizations.
- `data.xlsx`: source dataset in Excel format.
- `requirements.txt`: Python library dependencies.

## Reproducing the analysis

1. Place `analysis.ipynb` and `data.xlsx` in the same folder.
2. Install the required Python libraries:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open `analysis.ipynb` in Jupyter Notebook or Google Colab. In Colab, upload `data.xlsx` to the runtime's working directory.
4. Run all code cells in order.

The notebook displays analysis results and saves figures and tables in the `outputs/` directory.

## AI assistance

ChatGPT assisted with drafting, simplifying, debugging, and checking the Python analysis and visualization code. This assistance included data loading, calculation of indicators, and chart generation. The code and outputs were independently verified by the author before submission.
