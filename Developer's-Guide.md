Welcome to the Project-LifeExpectancyBasedOnSocioEconomicIndicators wiki!

Objective: This project build with the aim to determine relation of the Life expectancy in different communities of Chicago based on Socio-Economic indicators like poverty, unemployment and Per Capita Income. 

GitHub URL: https://github.com/statavarthy/Project-Life-Expectancy-Based-on-SocioEconomic-Indicators

Data Used:

1.Public health Statistice- Life Expectancy By Community Area - https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Life-Expectancy-By-Commun/qjr3-bm53

2.census data- Socio Economic indicators-https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2

Programming Language used : C#
Solution Environment : Visual Studio Ultimate 2013
Testing Framework used : Nunit Framework

Approach:
1.Parsed the Grocery Stores CSV file and stored the values of grocery store names, license ID in an array of structure.
2.Parsed the Food Inspection CSV file and stored the values of inspection status for the only grocery stores of the year 2013 in an array of structure.
3.Parsed the building Inspection CSV file and store the values of building address and building violations.
4. Compared the License ID in the grocery stores with the food Inspection to check for FAILED inspections in the year 2013.
5.Entries not found in Food Inspections, are termed as Not Inspected.
6.Compared the Failed entries address with building violations to check for building violations.
7.Compared the Not inspected entries with building violations to check for building violations.
8.In the final database checked for multiple entries with different dates to consider only latest cases.
9.Displayed options to the user to see the different types of records that the user wishes to see.
10.Displayed the selected records to the user.
