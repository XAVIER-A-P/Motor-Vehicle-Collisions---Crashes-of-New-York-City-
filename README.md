# 1 Introduction

I chose to study motor vehicle collisions in the city of New York. More than 46,000 people die in car crashes each year, according to Annual United States Road Crash Statistics (ASIRT). The U.S. traffic fatality rate is 12.4 deaths per 100,000 inhabitants. New York City is the most populous city in the United States with 19.6 million inhabitants. Almost 45 percent of all households in the city own a car. If i were able to study the reasons behind car crashes, we could attempt to implement methods or practices to reduce fatalities per year. Measures such as including more speed breakers or traffic lights in certain intersections that have frequent car crashes, deploying more police patrols at a certain time or place, or revising certain laws and procedures can help prevent a lot of unnecessary loss of life.

The research delves into a multifaceted examination of the geographical and temporal dimensions of car crash collisions within the urban landscape. A main point of interest in my study is where in the city is most susceptible to vehicular collisions. Perhaps road structure, increased traffic, poor speed limits or other factors could lead to increased frequency of collisions in certain areas. Additionally, my study extends to the temporal realm, aiming to discern patterns associated with the occurrence of car crashes. This involves scrutinizing whether discernible weekly or daily trends manifest in the timing and day of the week when collisions are most prevalent. Furthermore, my investigation delves into the root causes behind car crashes such as driver distraction or poor visibility due to weather conditions. I am also interested in the characteristics of the driver. I am particularly interested in demographic variables such as age, gender, and race, recognizing the potential for these factors to play a role in the occurrence and severity of car collisions.

# 2  Data

## 2.1 Technical Description

### 2.1.1 Data Source

The data is taken from the official data catalog of the United States government (data.gov). I used data about the collisions, people and the vehicles involved. These have the same Collision_ID present as a foreign key in the people and vehicles dataset.

### 2.1.2 Data Collection

The Motor Vehicle Collisions crash data contains details on the crash events. Each row represents a crash event. It contain information from all police reported motor vehicle collisions in NYC. The police report (MV104-AN) is required to be filled out for collisions where someone is injured or killed, or where there is at least $1000 worth of damage.
It should be noted that the data is preliminary and subject to change when the MV-104AN forms are amended based on revised crash details. The most accurate, up to date statistics on traffic fatalities can be found on NYPD Motor Vehicle Collisions page, which is updated weekly.

### 2.1.3 Information about the data

The data is available in multiple formats but i have used the .csv file.
The data contains entries from 2012 to as latest as September 22, 2025 and it is updated every week
There are 29 features and 2,208,171 entries of crashes.

The data includes information about the following:

The date, time, and location of the crash
The type of crash (e.g., car-to-car, car-to-pedestrian)
The severity of the crash (e.g., property damage only, injuries, fatalities)
The factors that contributed to the crash (e.g., speeding, drunk driving, distracted driving)
The demographics of the people involved in the crash (e.g., age, gender, race/ethnicity)

### 2.1.4 Issues with the data

One problems with the data is that there are a lot of missing values in many features that need to be handled.

### 2.1.5 How to import the data

I downloaded the data and read it locally as a csv file to analyse it.

## 2.2 Research Plan

The dataset comprises a comprehensive array of variables that align with the research questions outlined in the introduction. The information provided within each column allows for a nuanced exploration of the factors influencing car crash collisions in the city.Let’s break down how each variable contributes to answering the research questions:

#### Geographical Analysis:

BOROUGH: This categorical variable indicates the borough where the collision occurred. It will be instrumental in identifying specific areas with a higher incidence of car crashes, facilitating an analysis of the spatial distribution of collisions within the city.

ZIP CODE: The postal code of the incident occurrence provides a more granular geographical perspective, enabling a detailed examination of collision patterns at the neighborhood level.

LATITUDE and LONGITUDE: These coordinates offer precise spatial information, facilitating mapping and spatial analysis to pinpoint exact locations where collisions are more prevalent.

LOCATION: The latitude and longitude pair in this variable further reinforces the spatial context, allowing for spatial visualization and analysis.

ON STREET NAME and CROSS STREET NAME: These variables offer insights into the specific streets and intersections where collisions occur, contributing to the assessment of road structure and design.

#### Temporal Analysis:

CRASH DATE and CRASH TIME: These variables provide a temporal dimension to the analysis, allowing for the identification of weekly or daily patterns in the occurrence of car crashes. Examining the temporal aspect is crucial for understanding if there are specific times or days when collisions are more likely. Causal Factors and Characteristics:

CONTRIBUTING FACTOR VEHICLE 1-5: These categorical variables capture the factors contributing to each collision, offering valuable information on the reasons behind crashes. Analyzing these factors will aid in understanding whether issues such as distracted driving or weather conditions are prevalent.

NUMBER OF PERSONS INJURED/KILLED, NUMBER OF PEDESTRIANS INJURED/KILLED, NUMBER OF CYCLISTS INJURED/KILLED, NUMBER OF MOTORIST INJURED/KILLED: These numerical variables provide a quantitative overview of the impact of collisions, helping to gauge the severity of incidents.

VEHICLE TYPE CODE 1-5: These variables categorize the types of vehicles involved in each collision. Examining the vehicle types can contribute to understanding collision patterns based on the characteristics of the vehicles.

#### Identification and Tracking:

COLLISION_ID: This unique identifier serves as the primary key for the dataset, allowing for the tracking and analysis of individual collision records.

In summary, the dataset’s rich array of variables facilitates a comprehensive exploration of the spatial, temporal, and causal dimensions of car crash collisions in the city. By leveraging these variables, we can derive meaningful insights into the factors influencing collision patterns and formulate informed recommendations for targeted interventions and policy improvements.

# 3  Conclusion

## 3.1 Main Takeaways:

Pedestrians are the most vulnerable in collisions, while drivers usually walk away relatively safer.

It’s good to be extra careful around Sedans, Station Wagons, Sport Utility Vehicles and Taxis since they are biggest culprits as seen in our data..

People can be educated more on ways to be more attentive while driving, and about the right-of-way and why it’s important to reduce the collisions and their consequences.

The Mystery of Staten Island: While Staten Island had much lower cases of collisions overall, the number of collisions did not change at all when there was a COVID-19 Mandated lockdown. Was there no lockdown in Staten Island!? There probably was, but there had be some kind of change in the pattern of number of cases, and oddly there wasn’t. Unsolved Mystery.

Awareness or dangerous times and areas can help make drivers more alert and cautious while driving.

## 3.2 Limitations:

The dataset is very big in size (414 MB and 800MB), and github has a limit of 50MB for files to be pushed. So the interactivity part was compromised because of that.

The collected data had a lot of NA values and there was just a lot of data that it, in a way, hindered some analysis ideas. Like most frequently involved vehicles has almost 1600 unique values of vehicles; so to show the graphs with their relation to other variables would not be practically feasible.

Some data was highly skewed so some experimental graphs didn’t produce any visible insights. For instance, the number of people injured is exponentially more than the number of people killed; so much so that they were not even comparable.

## 3.3 Future Directions:

This can very easily be extended to more cities/states and more accurate and inclusive insights can be gather from the data which in-turn might help to come up with effective solutions.

From this exploratory analysis, I could employ modelling techniques to see which areas are more prone to collisions, and make those areas safer (eg adding more speed bumps, adding stop signs and more traffic lights).

## 3.4 Lessons Learned:

Learned to work with big dataset (5 million observations) with skewness and a lot of missing values.

The collected data was very dirty, and had to be cleaned in many ways. So, learned to do that.

# Reference

https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95/about_data
