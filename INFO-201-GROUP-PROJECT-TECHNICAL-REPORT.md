# WHICH CARS ARE GONNA SAVE THE WORLD?

## GREEN CARS

#### Team Members: Brian Darmitzel, Rishabh Goyal, Xiying Huang, Shray Arora
#### Contact Info: briandarmitzel@gmail.com, rishabhgoyal555@gmail.com, xiying10@uw.edu, shray8@uw.edu

Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019  

## 1.0 Introduction
#### 1.1 Problem Situation
Today, an approximate of **150 million** Americans live in areas that do not meet federal [air quality standards](https://www.ucsusa.org/resources/vehicles-air-pollution-human-health#:~:targetText=Passenger%20vehicles%20are%20a%20major,hydrocarbons%20emitted%20into%20our%20air). The direct stakeholders of this issue include Automobile manufacturers and the indirect stakeholders are all residents of America. Furthermore, this problem is **worldwide** and not in the slightest limited to the US only. Large cities and developing countries throughout the world tend to be worse off when it comes to air pollution.

The [**EPA**](https://www.epa.gov/greenvehicles/learn-about-green-vehicles) (United States Environmental Protection Agency) helps you find information on vehicles that are more efficient and less polluting. They give you a list of vehicle technologies and fuels that are eco-friendly. Our project builds on this by providing exact manufacturers of the most eco-friendly cars. Furthermore, our project aims to spread awareness about how much pollutants are produced by vehicles in America. Through our project, we hope to persuade people to buy more eco-friendly and fuel efficient vehicles.

#### 1.2 What is the problem?
The [main types of pollutants](https://auto.howstuffworks.com/air-pollution-from-cars.htm) emitted from cars include **carbon monoxide, hydrocarbons, nitrogen oxide and particulate matters**. These pollutants contribute towards several serious health related problems like Asthma attacks, Chronic Obstructive Pulmonary Disease, Reduced lung function, Pulmonary cancer and many  more. Its effects on the environment cannot be ignored either. Nitrogen dioxide released from automobiles can result in acid rain when they mix with oxygen and water in the atmosphere. [Acid rain](https://www.nationalgeographic.org/encyclopedia/air-pollution/#:~:targetText=Long%2Dterm%20health%20effects%20from,air%20pollutants%20cause%20birth%20defects.) erodes soil, degrades water quality and  can even cause the decay of buildings. It can also lead to **ozone depletion, wildfires, and global climate change**.

#### 1.3 Why does it matter?
Reducing pollutants in the air is important for human health and the environment. As discussed earlier, motor vehicles release these harmful pollutants which lead to circulatory and respiratory issues as well as disastrous environmental effects. It is time that we take these issues seriously. The resources we have on this earth aren't **infinite**. We might not have enough for future generations to thrive or even us if we're not sparing. Thus, reducing the number of vehicles which are not efficient and emit pollutants in large quantities can be a huge step towards fighting issues such as climate change and providing a healthy life for ourselves as well as the future generations.

#### 1.4 How will it be Addressed?
Our group aims to expose which vehicle manufacturing companies are good for the environment and which ones are harmful, based on the fuel economy and the quantity of pollutants emitted by the cars manufactured by these companies. We are using large and reliable datasets for our project which will enable us to analyze and provide this information. In general, we are using a bar graph to depict the fuel efficiency of the cars based on manufacturers. For data wrangling, we filtered out data not relevant to us. 
This will help in spreading awareness and influencing people's decision while buying new cars. This in turn can also bring down the sales of car companies which do not make environmental friendly cars, forcing them to refine their manufacturing methods. 

## 2.0 Research Questions
#### Research Question 1:
Which car manufacturer makes the most 'eco-friendly' cars, as in which of these manufacturers does the least harm to the environment through their cars?
    
#### Research Question 2:
Which car manufacturers make the most fuel-efficient cars, and can run the furthest on a single gallon of gasoline?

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

## 4.0 Information Visualizations
### Visualization one 
![Visualization 1](https://github.com/BrianDarmitzel/INFO-201-Group-Project/blob/master/pictures/newvis1.png)

As you can see above, we implemented a bar graph that directly answers **Research Question 1** by showing us the **top 20** car manufacturers that contribute to most pollution. We show this by setting **Average Carbon Monoxide Emitted (g/mi)** on the x-axis against various **car manufacturers** on the y-axis. Furthermore, we ordered our results is descending order so it is easier for anyone to understand the exact ranking in terms of pollution. 

### Visualization two
![Visualization 2](https://github.com/BrianDarmitzel/INFO-201-Group-Project/blob/master/pictures/newvis2.png)

As you can see above, we implemented a bar graph that directly answers **Research Question 2** by showing us the **top 20** most fuel efficient car manufacturers based on it's miles per gallon ratio. More miles per gallon implies better fuel efficiency. More fuel efficiency is better for the environment as lesser gas is used resulting in lesser emission into the atmosphere and cheaper cost of fuel. We allow the user to choose what goes on the x-axis. They have the option of comparing fuel efficiency of cars based on city MPG, highway MPG and an option to look at both. In the example above, we set **Miles per gallon on city** on the x-axis against various **car manufacturers** on the y-axis. Furthermore, we ordered our results is descending order so it is easier for anyone to understand the exact ranking in terms of fuel efficiency. 

### Visualization three
![Visualization 3](https://github.com/BrianDarmitzel/INFO-201-Group-Project/blob/master/pictures/searchviz.png)
As you can see above, we implemented a column bar chart as part of the search tab of our shiny app. So far, our visualizations only considered manufacturers. This particular one consider specific models of cars. Furthermore,  the values shown on the bars represent how much above or below average the selected car is in relation to all other cars in our data. If the number shown is better than the average value of all other cars, then it will be shown in blue. For example, a lower MPG and higher gas consumption will both be shown as red on the graph. 
For this visualization we have combined 6 different graphs that give us a good idea about the eco friendly nature of the cars.

## 5.0 Technical description of Shiny application
We built our Shiny application primarily through the R programming language’s libraries and frameworks. Our app is titled “Green Car Research Project” and has five tabs. The Introduction tab has a small description of our project. The Visualizations tab has some visualizations regarding the fuel efficiency of cars. The Search tab has an option to select a specific car model and provide some details and statistics about that car brand. Additionally, the search tab shows us a visualization about how the user selected car model compares to the average of all the cars in our dataset. Finally, the About tab has our group’s information.

### 5.1 How did we load our data?
The data was given to us in **CSV** format. We loaded the data by sourcing the .R files that read the CSV files into a dataframe.

### 5.2 What major libraries did we use?
The libraries used in the shiny application were **shiny, htmltools, ggplot2, dplyr, plotly, gridExtra and shinythemes**.

### 5.3 How did we organize our code (directories and code files)?
We organized our code into 3 files, **my_ui.R, my_server.R and app.R**. The my_ui file is responsible for creating the user interface for our shiny app. The my_server file creates the data and interaction that the app's UI can work with. The app.R file combines the server and UI file in order to launch the application.

## 6.0 Conclusion
In the opinion of our group, this project was an interesting exercise in creating
an entire project from scratch and working together to solve an unknown problem.
We thought that it allowed us excellent amounts of independent choice and freedom
to choose topics that we are both passionate about and feel are truly important
to our generation. There were also, at times, moments when we felt that directions
may have been a bit too vague and our requirements were not always the most specific.
But from these sometimes vague requirements we learned how to interpret directions
in the way that we saw best fit and to make the most of what we had to work with.
We learned that sometimes good grades cannot be earned by just following guidelines
and rules mindlessly. Success requires constant effort and an open mind to developing
your best work and making sure that you see it through to the end. And from this
project, we have gained valuable experience in working in teams and contributing
to a technical project involving lots of knowledge about the R programming language
and it's many sub-packages, such as Shiny. In this way we are more prepared to go
into the professional world ready to take on both STEM and non-STEM careers.

## References
[1] Union of Concerned Scientists. (2014, July 18). Vehicles, Air Pollution, and Human Health.
Retrieved from https://www.ucsusa.org/resources/vehicles-air-pollution-human-health.

[2] National Geographic Society (2012). Air Pollution.
Retrieved from https://www.nationalgeographic.org/encyclopedia/air-pollution/.

[3] Berman, B. (2017, June 21). 2017 Electric Car Rankings.
Retrieved from https://www.plugincars.com/electric-cars-rack-nearly-perfect-safety-ratings-132968.html.

[4] Shahan, Z. (2019, May 24). Visualization: 2012–2019 US Electric Car Sales
(This Is A Must See). EcoTropical.
Retrieved from https://ecotopical.com/cleantechnica/257184/visualization-20122019-us-electric-car-sales-must-see/.

[5] "Learn About Green Vehicles | US EPA". US EPA, 2019. Online. Internet. 4 Dec. 2019. . Available: https://www.epa.gov/greenvehicles/learn-about-green-vehicles.

[6] Brinson, Linda. "How much air pollution comes from cars?". HowStuffWorks, 2019. Online. Internet. 4 Dec. 2019. . Available: https://auto.howstuffworks.com/air-pollution-from-cars.htm.

[7] "air pollution". National Geographic Society, 2019. Online. Internet. 4 Dec. 2019. . Available: https://www.nationalgeographic.org/encyclopedia/air-pollution/#:~:targetText=Long%2Dterm%20health%20effects%20from,air%20pollutants%20cause%20birth%20defects.

## Appendix 1: Data Dictionary
### Dataset 1:

| Variable name          | Description                          | Data type .    | Measurement type .     |
| ---------------------- | ------------------------------------ | -------------- | ---------------------- |
| Number of Gears        | Number of gears in each car model .  | Number         |                        |
| Model year             | The year the current model was made  | Number         | year                   |  
| Represented Test Vehicle Make | Name of the car brand .       | String .       |                        |
| Emission Name          |Name of the gas emitted from the car  | String         |                        |
| Rounded Emission result | Value of emission emitted .         | Number .       | grams/ mile .          |

### Dataset 2:

| Variable name          | Description                          | Data type .    | Measurement type .     |
| ---------------------- | ------------------------------------ | -------------- | ---------------------- |
| barrels08              | Annual petroleum consumption in barrels for main fuel| Number | Manual |
| barrelsA08             | Annual petroleum consumption in barrels for alternate fuel| Number | Manual | 
| charge120              | Time to charge electric vehicle at 120 V | Number| Hours | 
| charge240              | Time to charge electric vehicle at 240 V | Number | Hours |
| combinedCD             | Combined gas usage  in charge depleting mode | Number | (gal/100 mi) |
| combinedUF             | EPa combined utility factor for PHEV | Number | |
| ghgScore               | EPA GHG(greenhouse has) score | Number | |
| city08                 | City MPG for main fuel(miles per gallon) | Number | miles/ gallon |
| cityA08 | City MPG for alternate fuel(miles per gallon) | Number | miles/ gallon |
| cityCD | City gas consumption (gallons/100 miles) in charge depleting mode | Number | gallons/100 miles |
| cityE | City electricity consumption in kw-hrs/100 miles | Number | kw-hrs/100 miles |
| cityUF | EPA city utility factor for PHEV (hybrid cars) | Number | |
| co2 | Tailpipe CO2 in grams/mile for main fuel | Number | grams/ mile |
| co2A | Tailpipe CO2 in grams/mile for alternate fuel | Number | grams/mile |
| comb08 | Combined MPG for main fuel | Number | miles/gallon |
| combA08 | Combined MPG for alternate fuel | Number | miles/gallon |
| combE | Combined electricity consumption in kw-hrs/100 miles | Number | kw-hrs/100 miles |
| engId | EPA model type index | Number | |
| eng_dscr | Engine Description | String | |
| evMotor | Electric Motor | String | |
| feScore | EPA fuel economy score | Number | |
| fuelCost08 | Annual fuel cost for main fuel | Number | Dollars
| fuelCostA08 | Annual fuel cost for alternate fuel | Number | Dollars     

## Appendix 2: Reflections

### Rishabh Goyal
Through this project, I learned a lot about data wrangling and manipulation techniques such as filtering, cleaning, and sorting data. I also gained some insights into car features and emission types by working on data sets about vehicles. The satisfying part about this project was making an actual interactive application with various panels and bars. I have never created an app before. The frustrating part was working with data and dealing with errors. The data sets were huge and there were missing values in a lot of cells. So filtering out bad data and selecting specific rows and columns took a lot of time and effort. Next time, I would probably want to take coding the data manipulation part more seriously because I realized how time-consuming it can be. As a coder, I learned to design a user interface as well as server-side programming. I can finally say that I developed an application after this project.

### Brian Darmitzel
This project has taught me more about working with other people in a team, and
contributing to a shared effort where everyone's grade is at a collective stake.
It was satisfying to meet our deadlines and work through problems that we
encountered, and it was also frustrating when there were times that we were not
sure that we could overcome what we encountered. Ultimately though, we did overcome
these problems and we did realized that these large projects are not over our heads,
that we can do the exact same things that other web developers do, not matter how
daunting.

### Xiying Huang
At the beginning, we choose two big data frames which show the information
about vehicle categories, manufacturers, CO2 emission and so on. By doing this
project, I get to know how to choose the data that are useful and meaningful from
a big data frame by ourselves, instead of receiving the datasets from the
assignments . What I’m satisfying is that we know how to analysis the raw data
by using “dplyr” and eventually draw the conclusion. Taking advantage of
“ggplot2”, we made the data visualization and illustrate to readers which car
brand is the most environmentally friendly. By doing the project, the thing I was
considering is not just how to write the code correctly. Rather, I was thinking
more about how to prove something by the data I have. On the other hand,
writing the code still made me frustrated, especially the debugging. But I believe
practice more in the future project will make it better. I’ll enjoy it and learn more
from it!

### Shray Arora
This project was one of the best one's I've participated in University. I feel so because the topic we've chosen can actually make a difference if implemented properly. Hailing from India, I know the dire consequences of pollution firsthand as the situation there is much worse and I've faced the consequences a few times.
Thus, I understand the value our project can bring. I developed my R understanding further by finding datasets that might be useful to us and extracting information relevant to the question we want answered. Furthermore, it was great using the envisioning cards as it made me think much beyond the scope I thought we were doing. It felt great when we divided work equally and worked as a team to complete our work before the deadline. There were frustrating moments when I all of us were stuck on a single error and none of us were able to understand why. However, we worked together as a team and solved it and that satisfaction was worth the struggle.

## Appendix 3: Use of envisioning cards
The envisioning cards made us think out of the box and consider all values, tensions and ethics that might come to play through our project. We read through each envisioning card carefully and wrote about whatever topic fit into the idea of our project. Through this report, we mentioned the different envisioning cards we used in parenthesis in bold (See Strengths and weaknesses of our dataset). 