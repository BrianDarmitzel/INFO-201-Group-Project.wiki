## 3.0  The Data Sets
### Dataset 1
The dataset is available here. [Light Duty Vehicles and Trucks Test Results](https://www.epa.gov/sites/production/files/2019-02/light-duty-vehicle-test-results-report-2014-present.xlsx).
* #### Who created it?
  This dataset was created by the EPA (United States Environmental Protection Agency). 
* #### Why was it created?
  It was created to demonstrate compliance with federal fuel economy regulations. 
* #### Where can you access it?
  You can access the dataset [here](https://www.epa.gov/compliance-and-fuel-economy-data/annual-certification-data-vehicles-engines-and-equipment) on EPA's website. 
* #### What represents an “observation”?
  An **"observation"** consists of the manufacturer's name and model including specific information about the car 
  like it's weight, transmission type, type of fuel it runs on etc. 
* #### What “variables” does each observation have?
  There are 45 columns in our dataset with many we don't require for the purpose of our project. Most importantly, 
  it shows the CO2 standard(g/ton-mile), which informs us of how much CO2 would be emitted per mile, and thus how 
  serious it would affect our environment. Information about variables we used can be found in **Appendix 1: Data 
  Dictionary**. 
* #### How big is the dataset?
  The dataset is very large containing about 186,985 entries. Thus, we can come up with good insights as the 
  dataset contains all or nearly all major car manufactures in the US. 
* #### Strengths and weaknesses
  As shown in the dataset, the vehicles consuming diesel and natural gas commonly have lower CO2 standard, 
  compared to those using gasoline and electricity. Therefore, analyzing this dataset will help us find out 
  which type of vehicle is most environment friendly (**Environmental Sustainability**). One drawback of the 
  dataset is that you cannot consider other countries (**Crossing National Boundaries**) as this dataset only 
  deals with cars in the US.

### Dataset 2
The dataset is available [here](https://www.fueleconomy.gov/feg/epadata/vehicles.csv.zip).
* #### Who created it?
  This dataset was created by the U.S Department of Energy. 
* #### Why was it created?
  It was created to provide the public with fuel economy data of the different car manufacturers in the US.
* #### Where can you access it?
  You can access the dataset [here](https://www.fueleconomy.gov/feg/download.shtml). 
* #### What represents an “observation”?
  An **"observation"** consists of vehicle information with very specific details of the cars like type of 
  alternative fuel used, annual petroleum consumption in barrels, time to charge an electric vehicle in hours at 
  120 V etc. 
* #### What “variables” does each observation have?
  There are 83 columns in this dataset with many we don't require for the purpose of our project. Since we aim to 
  determine which type of vehicle result in less pollutions, the vehicle category with more variables would lead 
  to more accurate analysis. In addition, the dataset includes green house gas scores(ghgScore), not only CO2 
  standard, which helps us comprehensively figure out its impact on environment. Information about variables we 
  used can be found in **Appendix 1: Data Dictionary**. 
* #### How big is the dataset?
  The dataset is large (smaller compared to **dataset 1**) containing about 41,956 entries. Thus, we can come up 
  with good insights as the dataset contains all or nearly all major car manufactures in the US with more specific 
  vehicle information. 
* #### Strengths and weaknesses
  The advantages of this dataset are numerous. The dataset is trustworthy (as it was created by the US 
  department of energy), spreads awareness(by providing specific details of the cars) and facilitates 
  environmental sustainability(by providing green house gas scores) (**Choose desired values**). One weakness of 
  the dataset is that if you consider it 10 years down the line, with more eco-friendly and fuel efficient cars on 
  the market, the dataset may no longer hold any value(**Obsolescence**). 

### How we organized and cleaned our data
For organizing our data using these big datasets, we filtered out columns that we felt we don't need. 
* In **dataset 1**, we filtered out columns like **Number of Gears, Transmission Type and Certificate Region**. We only used five columns, **Model Year, Represented Test Vehicle Make, Represented Test Vehicle Model, Emission Name and Rounded Emission Result**. These were the most useful columns to us and we filtered it by grouping by car manufacturers and using their Carbon Monoxide emissions. We didn't have much problem dealing with missing values as the dataset was good and barely had any. For the rare case of a missing value, we just used **na.rm = true** in our summarize function. Refer to **Appendix 1: Data Dictionary** for more information on these variables. 

* In **dataset 2**, we directly removed the columns we don't require from the dataset using **select and the '-' operator**. Some of these columns include, **city08U, cityA08U, startStop, hpv etc**. 
For this particular dataset, the naming of the columns were unclear. So while selecting the columns useful to us, we renamed them using the metadata for our users to understand it better. We didn't have any problem dealing with missing values as the dataset was good and had none. Information on all the variables we used from this dataset can be found in **Appendix 1: Data Dictionary**. 

[Next Page](https://github.com/BrianDarmitzel/INFO-201-Group-Project/wiki/Page-3:-INFO-201-GROUP-PROJECT:--Information-Visualizations)