# Assignment_2
This is my GitHub for Assignment 2!

# Data

This repository contains two sets of raw Citi Bike data. Both are stored in /data. Both datasets pulled from [CitiBikeNYC.com](https://citibikenyc.com/system-data). The rows of data are each individual Citi Bike ride, so there is a lot of data. 

1. Data from June of each year from 2013-2026. This data has already been cleaned and concatonated (during Assignment 1). The resulting data can be found in /outcomes in a file called all_data.csv. The initial cleaning can be found in Citibike_June_2.ipynb. 

A sample of this cleaned data can be found in /samples, called all_data_sample.csv.

2. Data from every month from June 2025-Oct 2026. This data was cleaned and concatonated in chucks over the course of this assigment. The cleaning can be found in files labled Citibike_2025-6&7.ipynb, Citibike_2025-8&9.ipynb, Citibike_2025-10&11&12.ipynb, Citibike_2026-1&2&3.ipynb, Citibike_2026-4&5.ipynb, Citibike_2026-6&7.ipynb, and Citibike_2026-8&9&10.ipynb. Some of it was further cleaned and aggregated in Month_Analysis_2025-26.ipynb.

A sample of this cleaned data can be found in /samples, called monthly_data_sample.csv.

A sample of what the raw data looks like can be found in /samples, called data_2019_sample.csv and data_2026_sample.csv.


This repository also contains three other sets of raw data. These can all be found in /data.
1. Data from Citi Bike prices over time from 2013-2026. This data was created manually using the WayBackMachine to historically record the prices of Citi Bike memberships and rides during June of each year from 2013-2026. It was cleaned in [Google Sheets](https://docs.google.com/spreadsheets/d/1HC-RvzQG8hfanHNgON3_KNfROoOyJRSwBKGm7tKgCaU/edit?usp=sharing) and is called citi_bike_prices.csv
2. Geo Data of NYC's Community Districts. This data contains NYC's community district geojson data. It is called nyc_cds.geojson.
3. CPI data from the US Bureau of Labor. This data was cleaned on the attached [Google Sheets](https://docs.google.com/spreadsheets/d/1HC-RvzQG8hfanHNgON3_KNfROoOyJRSwBKGm7tKgCaU/edit?usp=sharing) and is called cpi-index.csv


# Methodology

This repository contains three separate analyses. 
1. Member, Ebike Rides Cost Analysis [Month_Cost_Analysis.ipynb]
   
This anaylsis used my second set of data (from every month from June 2025-Oct2026) and my Citi Bike prices data. I called this data into Month-Analysis_2025-26.ipynb in order to create a reduced dataset that only included data from rides done by members on e-bikes. That reduced dataset is stored in /outcomes and is called ebike_member_rides.csv (this file was too big to commit so it was deleted).

I then called that data into Month_Cost_Analysis.ibynb. Here, I evaluated the percentage of rides that costed more than $3.65, the new price cap for Citi Bike rides, per month. The results are stored in /outcomes in a file called Month_Cost_Analysis.csv

I also evaluated the monthly mean and median price of rides in order to add to my cost analysis. The results are stored in /outcomes in a file called Mean&MedianCost-Per_Month.csv.

2. Dock Analysis [Year_Citi_Bike_Docks.ipynb]
   
This analysis used my first set of data (from every June from 2013-2026). Here I evaluated the average annual rate of change in number of Citi Bike docking stations for each of New York's community districts, using the "start_lat" and "start_lng" (the columns representing the latitude and longitude of the different docks that rides began at). The analysis is stored in Year_Citi_Bike_Docs.ipynb and the results are stored in /outcomes in a file called Year_Dock_Changes.csv. 

I also created a dataset for the next analysis called Year_Docks_Per_Year.csv. This dataset contains the total number of Citi Bike docks that were in each commuinty district for every year from 2013-2026. 

Caveats: Because this analysis only used the June of each year, it must be accounted for that there is a potential for a dock missing from the analysis because no one took a Citi Bike ride starting at that dock during that month. 

3. Duration Regression [Year_Citi_Bike_LR.ipynb]
   
This analysis used my first set of data (from every June from 2013-2026), Citi Bike prices data, cpi data and data created in the last analysis called Year_Docks_Per_Year.csv. Here, I used a linear regression to determine the relationship between yearly Citi Bike membership prices changes and the average duration of Citi Bike rides, while controlling for the number of Citi Bike docks that were available and inflation. 

I did another linear regression to determine the relationship between per minute Citi E-Bike price changes and the average duration of Citi Bike rides, while controlling for the number of Citi Bike docks that were available and inflation. However, because of the price structure, I was only able to evaluate for 2020 and afterwards. 


# Visualization

I used two visuals made in Datawrapper to demonstrate this analysis.

The first is a choropleth map demonstrating the average annual rate of change for each NYC community district. The data used for this map can be found in /outcomes in Year_Dock_Changes.csv. It was cleaned and finished in Google Sheets here in the tab labeled “Year_Dock_Changes.”

The visual, Average-Annual-Change.png, maps the average annual rate of change in Citi Bikes since 2013 by NYC community district.

The first is a line chart demonstrating the mean and median cost of a Citi Bike ride taken by a member on an e-bike, compared the the cap of $3.65 for rides of that type. The data used for this map can be found in /outcomes in Mean&MedianCost-Per_Month.csv. It was cleaned and finished in Google Sheets here under the tab “Month_Mean_Median.”

The visual, Mean-Median-Price.png, maps the average annual rate of change in Citi Bikes since 2013 by NYC community district.

# Outputs

There are outputs for each analysis, as noted above. They can be found in /data.

# Running the Analysis Yourself

You can run the analysis yourself. To do so, you'll need the following installed on your computer:

Python 3

# Licensing

All code in this repository is available under the [MIT License](https://opensource.org/license/MIT). The data file in the output/ directory is available under the [[Creative Commons Attribution 4.0 International (CC BY 4.0)] ](https://creativecommons.org/licenses/by/4.0/)license. All files in the data/ directory are released into the public domain.

# Feedback / Questions?

Contact Emily Smith at emily.smith15@journalism.cuny.edu.
