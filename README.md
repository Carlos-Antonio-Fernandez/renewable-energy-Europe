# EU Renewables Dashboard

This project provides a comprehensive data analysis of the progress of European Union countries in adopting renewable energy, comparing their advances against the 2020 and 2030 targets. The analysis focuses on renewable energy shares for overall consumption, electricity, heating and cooling, and transport.

The project includes an interactive dashboard that allows users to explore historical trends and country rankings.

## Key Features

* **Detailed Analysis**: Explore the evolution of renewable energy by country and sector.
* **Interactive Visualizations**: Dynamic charts created with **Plotly** that allow users to filter and explore the data.
* **Reproducibility**: Data is sourced directly from the **Eurostat API**, ensuring the analysis is always up-to-date and reproducible.
* **Interactive Dashboard**: A static HTML dashboard is generated to summarize the main findings and is easily shareable.

##  Technologies Used

* **Python**: Primary programming language.
* **Jupyter Notebook**: Environment for analysis and visualization.
* **Pandas**: Data manipulation and analysis.
* **Plotly**: Creation of interactive charts.
* **Eurostat API**: Data source.
* **ipywidgets**: For the interactive interface.
* **pycountry**: To handle country codes.

##  Key Findings

* ![EU Renewables Dashboard Sample](Data/processed/dashboard_sample.png)

* **Renewables Leaders**: Norway and Albania stand out with renewable electricity production shares exceeding 100% of their consumption, thanks to their vast hydropower resources.
* **EU Progress**: The general progress of the EU in meeting its 2030 Agenda goals can be observed.
* **Sectoral Challenges**: The analysis reveals that the transport sector presents the greatest challenges for renewable energy adoption in most countries.

##  How to Run the Project

To run the notebook and replicate the analysis, follow these steps:

1.  Clone this repository:
```
git clone https://github.com/Carlos-Antonio-Fernandez/renewable-energy-Europe.git
    
cd renewable-energy-Europe
```
2.  Create a virtual environment (recommended):
```
    python -m venv venv
    source venv/bin/activate  # On macOS/Linux
    venv\\Scripts\\activate   # On Windows
```
3.  Install the necessary dependencies:
```
    pip install pandas numpy pyarrow eurostat plotly ipywidgets pycountry nbformat
```
4.  Open the notebook in Jupyter and run it cell by cell:
```
    jupyter notebook notebooks/renewables_eu_dashboard_clean.ipynb
```


##  License

This project is licensed under the MIT License.