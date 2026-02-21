# United-Kingdom-Crime-Data-Analysis-using-Apache-Spark
The project analyses large-scale UK crime data using Apache Spark to identify spatial, temporal and categorical crime patterns across five police force areas in the UK - Essex, Nottinghamshire, Leicestershire, Cumbria and the City of London Police. 

##  📊 The Business
Public sector organisations rely on crime data to support strategic planning, resource allocation, and trend monitoring. However, UK Police Open Data is published across multiple files, time periods, and formats, making large-scale integration and analysis technically complex. This project applies scalable data engineering and analytics using Apache Spark to integrate and analyse crime data across multiple UK police force areas.

## 📁 Project Objective
The objective was to demonstrate scalable data processing and structured insight generation using real-world public sector data. 

## 📌 Project Overview
Built a large-scale crime analytics pipeline using PySpark and Spark SQL to:
1. Ingest and harmonise multi-source police datasets
2. Standardise inconsistent schemas
3. Perform temporal and geographic analysis
4. Generate actionable crime pattern insights

## 📁 Dataset
Source: UK Police Open Data
Period: October 2023 – October 2025

Three datasets: Street Crime (offences + location), Outcomes (case resolution status), Stop & Search
Across Five Police Force Areas: Essex, Nottinghamshire, Leicestershire, Cumbria, City of London Police

## 🛠️ Tools Used
Python (PySpark)
Apache Spark SQL

## 📊 Data Engineering
1. Ingested multiple CSV files using schema inference
2. Standardised inconsistent column names across datasets
3. Performed name-based unions to harmonise structures
4. Derived police force identifiers from metadata
5. Engineered temporal features for year-on-year and seasonal analysis
6. Grouped 30+ granular offence types into 10 analytical categories
7. Achieved 99% record mapping accuracy across police forces

## 🔍 Key Insights
1. Crime Distribution - Essex recorded the highest crime volumes and City of London recorded the lowest. Theft-related offences and violence & sexual offences dominate across all regions.
<img src="Screenshot 2026-02-21 at 13.58.05.png" width="500"/>

2. Seasonal Trends - Crime peaks in Autumn (30.7%) and the Lowest levels were recorded in Winter (22.4%). Supports routine activity theory (lower outdoor activity reduces crime).
<img src="Screenshot 2026-02-21 at 13.58.35.png" width="500"/>

3. Annual Trends - 2024 recorded peak crime levels and 2025 shows decline compared to 2024. Essex consistently highest volume across all years.
 <img src="Screenshot 2026-02-21 at 13.58.43.png" width="500"/>
 
4. Case Outcomes - 79% of cases remain unresolved, this indicates investigative and evidential constraints.
   
## 🔍 Limitation
1. Outcome data is published independently of crime records, limiting direct linkage between offences and resolutions.
2. Neighbourhood-level analysis was constrained due to missing geographic identifiers in some datasets.
3. Results reflect recorded crime patterns, not crime prevalence, as population-normalised rates were not available.

## 🔍 Conclusion
This project demonstrates how Apache Spark can be effectively used to analyse large-scale public sector datasets, enabling the integration and exploration of complex crime data from multiple sources. The findings highlight consistent crime patterns across regions and time while emphasising the importance of understanding data structure and limitations when working with administrative datasets.

## 📬 Contact
Made by Bukola Soneye
LinkedIn:https://inkedin.com/in/bukola-soneye/
