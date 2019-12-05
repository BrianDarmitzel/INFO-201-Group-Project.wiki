## 5.0 Technical description of Shiny application
We built our Shiny application primarily through the R programming language’s libraries and frameworks. Our app is titled “Green Car Research Project” and has five tabs. The Introduction tab has a small description of our project. The Visualizations tab has some visualizations regarding the fuel efficiency of cars. The Search tab has an option to select a specific car model and provide some details and statistics about that car brand. Additionally, the search tab shows us a visualization about how the user selected car model compares to the average of all the cars in our dataset. Finally, the About tab has our group’s information.

### 5.1 How did we load our data?
The data was given to us in **CSV** format. We loaded the data by sourcing the .R files that read the CSV files into a dataframe.

### 5.2 What major libraries did we use?
The libraries used in the shiny application were **shiny, htmltools, ggplot2, dplyr, plotly, gridExtra and shinythemes**.

### 5.3 How did we organize our code (directories and code files)?
We organized our code into 3 files, **my_ui.R, my_server.R and app.R**. The my_ui file is responsible for creating the user interface for our shiny app. The my_server file creates the data and interaction that the app's UI can work with. The app.R file combines the server and UI file in order to launch the application.

[Next Page](https://github.com/BrianDarmitzel/INFO-201-Group-Project/wiki/Page-5:-INFO-201-GROUP-PROJECT-TECHNICAL-REPORT:-Conclusion-and-References)