**LifeExpectancyBasedOnSocioEconomicIndicators Project-wiki**

##### Objective:
This project build with the aim to determine relation of the Life expectancy in different communities of Chicago based on Socio-Economic indicators like poverty, unemployment and Per Capita Income.


***
 

##### GitHub URL:
https://github.com/statavarthy/Project-Life-Expectancy-Based-on-SocioEconomic-Indicators


***


##### Data Used:

1.Public health Statistice- Life Expectancy By Community Area - https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Life-Expectancy-By-Commun/qjr3-bm53

2.census data- Socio Economic indicators-https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2


***


Programming Language used : C#
Solution Environment : Visual Studio Ultimate 2013
Testing Framework used : Nunit Framework


***


##### Approach:

Function `parselifeExpectancyData` parse the life expectancy CSV file and store the value of life expectancy and community area in an array of structure.

Function `parsesocioEconomicData` parse the socio-economic indiactor CSV file and store the value of community area, poverty, unemployment, per capita income in an array of structure.

Function `CorrelationAnalysis(lifeExpectancy[] lifeExpectancyData, SocioEconomicIndicators[] socioEconomicData)` store data of life expectancy, poverty, Unemployment and per capita income in respective arrays and perason correlation is used to find the relation of life expectancy withe different socio-economic indicators.

`processData()` is used to call the functions `parselifeExpectancyData`, `parsesocioEconomicData` and `CorrelationAnalysis`.

**GUI Controls:**

Find Correlation `Button_Click(object sender, RoutedEventArgs e)`

This method checks which check-box is clicked and display the result of the correlation of life expectancy with various socio-economic indicators depending upon the check-box clicked.

Clear `Button_Click_1`- This method clears the result box and set check-box LifeUnemployment, LifeperCapita and LifePoverty unchecked.

To view Life expectancy for different communities in Chicago button `Button_Click_2` outputs a form showing the life expectancy in Chicago community wise.

To view Poverty in different communities of Chicago `Button_Click_4` outputs a form showing poverty, community wise.

To view Unemployment in different communities of Chicago `Button_Click_5` outputs a form showing Unemployment, community wise.

To view Per Capita Income in different communities of Chicago `Button_Click_6` outputs a form showing per-capita Income, community wise.

To view the trend of life expectancy in Chicago `Button_Click_7`outputs the life expectancy trend for the year 1990 and 2000 in the selected community.

To view the contributions of various indicators in a particular neighborhood `Button_Click_9 ` outputs a piechart representation of the contribution.

##### Queries:

Write to -  statavarthy@luc.edu or pagarwal@luc.edu

