# Introduction: 

The **Nigerian Cars Analysis Report** aims to provide insights into the trends and patterns in the Nigerian car market. The report covers various aspects of the car industry, such as car models, body types, fuel types, and price ranges. Through this analysis, stakeholders can make informed decisions about their business strategies in the Nigerian car market.

## Aim of Case Study:

The purpose of the Nigeria Cars Analysis Report is to provide insights into the Nigerian car market and help stakeholders make informed decisions based on the data analysis.

## Objective of Case Study:

The objective of the project is to analyze various aspects of the Nigerian car market, including the distribution of cars by body type, brand new vehicles, foreign used vehicles, Nigerian used vehicles, fuel types, most popular car makes and models, as well as the most expensive and least expensive cars.

# Phase 1: Ask

Here, we asked the following questions:
* What is the distribution of car types across different cities in Nigeria?
* What are the most popular car brands in Nigeria and how have their sales changed over time?
* What are the most popular car models in Nigeria and how do they compare in terms of fuel efficiency and other important features?
* What factors influence consumers' decision-making when buying cars in Nigeria?
* Are there any demographic or geographic trends that impact car sales in Nigeria?
* Are there any emerging trends or opportunities in the Nigerian car market that could be leveraged by manufacturers or sellers?
* What recommendations can be made based on the analysis to improve business decisions related to the Nigerian car market?

# Phase 2: Prepare

In the Prepare phase of the Nigerian Cars Analysis, data was collected from the Kaggle online platform and then cleaned and transformed to be usable for analysis. This involved dealing with missing values, duplicates, and outliers, as well as merging and reshaping data to prepare it for analysis.

## Guiding Question:
1. **Where is the dataset located?**
The dataset was gotten from the Kaggle platform.

2. **How is the dataset arranged and organized?**
The dataset used for this anlysis upon the uncleaned form, comes in a csv format with about 3723 rows and 20 columns.

3. **Are there issues with bias or credibility in this data? Does your data ROCCC?**
Yes, there might be an issue with this dataset due to the fact that it was not gotten directly from the Nigerian Database for car registration in the country.

4. **How are you addressing licensing, privacy, security, and accessibility?**
For the licensing, the dataset was made public directly by Kaggle Platform, which therefore means that it is open to the public to use for the analysis.

5. **How did you verify the data’s integrity?**
For this dataset, I ensured to check the dataset for accuracy, completeness, consistency, and trustworthiness of the data throughout its lifecycle and by doing this, it shows that the dataset has consistent columns, and each column has the essential type of data required.

6. **Are there any problems with the data?**
Personally, I would have preferred that the dataset had more insightful data that could be used to aid the analysis.

# Phase 3: Process

The process phase of the Nigerian Cars Analysis involved cleaning and transforming the data, exploring relationships between variables using data visualization tools, and performing statistical analysis to uncover insights and trends. This phase also involved creating new variables, grouping data, and selecting appropriate data models.

**Tools used for this analysis are:**

* Python
* VsCode
* Mirosoft Power BI

## Cleaning of Dataset:

**Change Column Names:**

Here, I will write a code that will give the column names a generic naming structure.

```Python
# First of all, get a list of all the columns
naija_cars.info()
```


```Python
# Perform the action
naija_cars = naija_cars.rename(columns=
    {
        'car_id':'Car ID',
        'price':'Price',
        'fuel type':'Fuel Type',
        'gear type':'Gear Type',
        'car':'Car'
    }
)

naija_cars.info()
```
**Get a list of all null values in the dataset in each column**

```Python
naija_cars.isnull().sum()
```

**Next step is to take each column that have null values and handle them individually**

**Fuel Type**
```Python
# Fill the empty column with 'Not Provided' of the column

naija_cars['Fuel Type'].fillna("Not Provided", inplace = True)

# Verify values 
unique_fuel_type = naija_cars['Fuel Type'].unique()

print(unique_fuel_type)
```

**Gear Type**
```Python
naija_cars.head(4)

# Check for the null values

gear_type_null_rows = naija_cars[naija_cars['Gear Type'].isna()]

print(gear_type_null_rows)

# Fill the empty column with 'Not Provided' of the column

naija_cars['Gear Type'].fillna("Not Provided", inplace= True)

# Verify that it has been cleaned
# It has been cleaned.

naija_cars['Gear Type'].isna().sum()

# Verify if the the values in the column
unique_gear_type = naija_cars['Gear Type'].unique()

print(unique_gear_type)

# Verify the number in value
Counter(naija_cars['Gear Type'])

```

**Car Colour**
``` Python
# Verify that the items in the column are appropraite for this column
# They are appropraite
unique_car_colour = naija_cars['Colour'].unique()

print(unique_car_colour)

# Check for the null values
naija_cars['Colour'].isna().sum()

# Fill the empty column with 'Not Provided' of the column
naija_cars['Colour'].fillna("Not Provided", inplace= True)

# Verify that it has been cleaned
# It has been cleaned.

naija_cars['Colour'].isna().sum()


unique_car_colour = naija_cars['Colour'].unique()

print(unique_car_colour)
```
**Car Mileage**
```Python
# Check for the null values

naija_cars.head(3)

# Check for the null values

naija_cars['Mileage'].isna().sum()

# Fill the empty column with the mean of the column
naija_cars['Mileage'].fillna(naija_cars['Mileage'].mean(), inplace= True)

# Verify that it has been cleaned
# It has been cleaned.

naija_cars['Mileage'].isna().sum()

```

**Bought Condition of Cars**
``` Python
# Verify the number of bought condition values in the column
unique_bought_condition = naija_cars['Bought Condition'].unique()

print(unique_bought_condition)

```
**Selling Condition of Cars**
``` Python
# Verify the number of selling condition values in the column

Counter(naija_cars['Selling Condition'])

unique_selling_condition = naija_cars['Selling Condition'].unique()

print(unique_selling_condition)
```
**Car Condition**
```Python
# Verify the number of condition values in the column
naija_cars.notnull().sum()

Counter(naija_cars['Condition'])

unique_car_condition = naija_cars['Condition'].unique()

print(unique_car_condition)

```

**Car Engine Size**

```Python
unique_engine_size = naija_cars['Engine Size'].unique()

print(unique_engine_size)

# Check if the colum is a numerical column or character column
# It has numerical values

naija_cars.head(5)

# Verify the null values in the Engine Size column

naija_cars['Engine Size'].isna().sum()

# Replace the null values with interpolation method

naija_cars['Engine Size'].interpolate(method='linear', inplace= True)

# Verify that it has been cleaned
# It has been cleaned.
print(naija_cars.isna().sum())
print(naija_cars['Engine Size'].isna().sum())

unique_engine_size = naija_cars['Engine Size'].unique()

print(unique_engine_size)

Counter(naija_cars['Engine Size'])
```
**Car Type**
```Python
naija_cars['Car'].isna().sum()




```