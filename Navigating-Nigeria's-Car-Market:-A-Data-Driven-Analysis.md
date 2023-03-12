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

# Verify if the number of null values is morethan the rows with values
naija_cars['Car'].shape

# Values of all the unique characters in the column
unique_car_types = naija_cars['Car'].unique()
print(unique_car_types)

# Use the replace value method to clean this column

naija_cars['Car'].fillna("Not Provided", inplace= True)

# Verify if the column has been cleaned
# Yes, it has been cleaned
print(naija_cars.isna().sum())
print(naija_cars['Car'].isna().sum())

#Verify again if the null values have been removed
unique_car_types = naija_cars['Car'].unique()
print(unique_car_types)

#Verify again if the null values have been removed
print(naija_cars['Car'].isna().sum())

# Inspecting the number of columns remaining and the null values present
naija_cars.info()

# Drop the following columns due to insufficient values that can affect the analysis

# Check for the number of null values left in each column
naija_cars.isna().sum()

#Get list of all the columns
naija_cars.columns

#Drop the following columns due to inssuficient values that can affect the analysis
naija_cars.drop(
    columns=[
        'Trim',
        'Drivetrain',
        'Seats',
        'Number of Cylinders',
        'Horse Power'
    ], axis= 1, inplace=True
)

# Verify that the columns have been dropped.
naija_cars.isna().sum()
```

**Registered City**
```Python
# Verify the number of vehicles registered in each city
Counter(naija_cars['Registered city'])

#Get the unique values of the registered city

unique_registered_city = naija_cars['Registered city'].unique()

print(unique_registered_city)

naija_cars['Registered city'].fillna('Not Provided', inplace=True)

Counter(naija_cars['Registered city'])

## Drop values 0, SEME and FKJ-880HM in the Registered City column
naija_cars = naija_cars[naija_cars['Registered city'] != 'SEME']
naija_cars = naija_cars[naija_cars['Registered city'] != '0']
naija_cars = naija_cars[naija_cars['Registered city'] != 'FKJ-880HM']

#Verify if FKJ-880HM, SEME and 0 are present in the list
Counter(naija_cars['Registered city'])

#Replace null values

naija_cars['Registered city'].isna().sum()

naija_cars.fillna({'Registered city' : 'Not Provided'}, inplace= True)

#Verify that null values have been replaced with "Not Provided"
#They have been replaced

naija_cars['Registered city'].isna().sum()

# Get the unique values in the Registered City column

unique_registered_city = naija_cars['Registered city'].unique()

# Arrange values in ascending order

unique_registered_city.sort()

print(unique_registered_city)

# This is to distinguish the different cities by uppercase, lowercase and mixedcase words.

uppercase_registered_city = [word for word in unique_registered_city if word.isupper()]
lowercase_registered_city = [word for word in unique_registered_city if word.islower()]
mixedcase_registered_city = [word for word in unique_registered_city if not word.islower() and not word.isupper()]

print(uppercase_registered_city)
print(lowercase_registered_city)
print(mixedcase_registered_city)

#Replace the different city names with correct city names

#For States
naija_cars['Registered city'].replace(
    {
        'Abuja':'ABUJA',
        'FCT': 'ABUJA',
        'LAGOS STATE':'LAGOS',
        'Lagos State':'LAGOS',
        'Lagso':'LAGOS',
        'lagos':'LAGOS',
        'Lagos': 'LAGOS',
        'ABEOKUTA' : 'OGUN',
        'Ogun' : 'OGUN',
        'AKURE':'ONDO',
        'Akwa-Ibom':'AKWA IBOM',
        'ASABA':'DELTA',
        'Benue':'BENUE',
        'BENUE STATE':'BENUE',
        'Cross River':'CROSS RIVER',
        'Delta':'DELTA',
        'Delta state':'DELTA',
        'Imo':'IMO',
        'Kaduna':'KADUNA',
        'Kano State':'KANO',
        'Kwara':'KWARA',
        'NASARRAWA':'NASARAWA',
        'NASSARAWA':'NASARAWA',
        'Nasarawa':'NASARAWA',
        'Ogun':'OGUN',
        'Ondo':'ONDO',
        'OSUN STATE':'OSUN',
        'Osun':'OSUN',
        'Oyo':'OYO',
        'Plateau':'PLATEAU',
        'PLATEAU STATE':'PLATEAU',
        'RIVERS STATE':'RIVERS',
        'RIVER STATE':'RIVERS',
        'Rivers':'RIVERS',
        'Rivers state':'RIVERS',
        'Sokoto':'SOKOTO',
        'sokoto':'SOKOTO',
        'yobe':'YOBE',
        'BENIN': 'EDO',
        'Ekiti':'EKITI',
        'Katsina':'KATSINA'
    },inplace= True
)

#Verify to check that they have been changed
unique_registered_city = naija_cars['Registered city'].unique()

print(unique_registered_city)

#Verify to check that they have been changed
Counter(naija_cars['Registered city'])

#Verify
unique_registered_city.shape

print(unique_registered_city)

unique_registered_city.sort()

print(unique_registered_city)

#Verify the number of columns and verify if there are any null values left
naija_cars.info()
```

**Car Make**
``` Python
unique_car_make = naija_cars['Make'].unique()
unique_car_make.sort()

print(unique_car_make)

# Verify the numbers each for the different makes

Counter(naija_cars['Make'])

# As suspected, they all have just one item each. 

#Proceed to take them out of the list so that they will not affect the analysis

naija_cars = naija_cars[naija_cars['Make'] != 'Seat']
naija_cars = naija_cars[naija_cars['Make'] != 'Other']
naija_cars = naija_cars[naija_cars['Make'] != 'Self Contained']
naija_cars = naija_cars[naija_cars['Make'] != 'Swipe Key Cards']

# Verify if they have been deleted

# They have been deleted

unique_car_make = naija_cars['Make'].unique()

print(unique_car_make)
```

**Car Model**
```Python
# Check for Null values
# No null value found in the array
unique_car_model = naija_cars['Model'].unique()

print(unique_car_model)

unique_car_model.sort()

print(unique_car_model)
```

# Phase 4: Analyse

During the Analyze phase of the Nigerian Cars Analysis, exploratory data analysis techniques were used to gain insights into the data. Various statistical analyses were conducted to uncover patterns and relationships in the data. Additionally, data visualizations were created to communicate findings to stakeholders.

**I could make the following inferences from the provided data.**

* Price Distribution of Different Car Makes (Most Expensive Cars and Least Expensive Cars)
* Fuel Type of Different Car Makes
* Gear Types
* Most Popular Car Brands
* Least Popular Car Brands
* Body Type Trends and Car Make
* Car Condition
* Registered Cities

### Price Distribution of Different Car Makes

Here, I would like to analyse the list of cars that are the most expensive and the least expensive with their makes and models.

```Python
#To get the columns for this particular insisght
naija_cars[
    {
        'Make', 
        'Model',
        'Price',
        'Year of manufacture'
    }
].head(10)

for_price_variation = naija_cars[
    {
        'Make',
        'Model',
        'Price',
        'Year of manufacture',
        'Condition'
        
    }
]
```
**Most Expensive Cars**
``` Python
max_for_price_variation = pd.DataFrame(for_price_variation)
max_for_price_variation.sort_values('Price', ascending=False, inplace=True)

max_for_price_variation.head(20)

pd.set_option('display.max_rows', None)

max_for_price_variation.value_counts()

print(max_for_price_variation.head(20))

```
**Least Expensive Cars**
```Python
min_for_price_variation = pd.DataFrame(for_price_variation)
min_for_price_variation.sort_values('Price', ascending=True, inplace=True)

min_for_price_variation
```
### Fuel Type of Different Car Makes

Here, I aim to find the relationship between fuel types of the different cars with their individual prices.

```Python
# Identify the different fuel types present in the dataset

unique_fuel_type = naija_cars['Fuel Type'].unique()

print(unique_fuel_type)

naija_cars[
    {
        'Make',
        'Model',
        'Fuel Type'
    }
]

naija_cars[
    {
        'Make',
        'Model',
        'Fuel Type'
    }
].head(10)
```
**Most Used Fuel Type**

It shows that petrol is the most used fuel type in the dataset

```Python
Counter(naija_cars['Fuel Type'])

# Convert to table format

# create a Counter object of the fuel types
fuel_counts = Counter(naija_cars['Fuel Type'])

# convert the Counter object to a pandas DataFrame
fuel_type = pd.DataFrame.from_dict(fuel_counts, orient='index', columns=['Count'])

# sort the DataFrame by the count of each fuel type
fuel_type = fuel_type.sort_values(by='Count', ascending=False)

# reset the index to make the fuel types a column
fuel_type = fuel_type.reset_index().rename(columns={'index': 'Fuel Type'})

# display the resulting table
print(fuel_type)

# This is to filter for only cars that use "Petrol"

fuel_type_petrol = naija_cars[naija_cars['Fuel Type'] == 'Petrol']

# Verify
fuel_type_petrol

# Get a list of all car makes that use "Petrol

unique_fuel_type_petrol_make = fuel_type_petrol['Make'].unique()

print(unique_fuel_type_petrol_make)

# This is to rearrange the list in an ascending order

unique_fuel_type_petrol_make.sort()

print(unique_fuel_type_petrol_make)

# This is to get the number of each vehicle make and model that uses petrol

count_petrol_make = fuel_type_petrol[
    {
        'Make', 
        'Model'
    }
].value_counts()

print(count_petrol_make.head(20))

# This is to filter for only cars that use "Diesel"
```Python
fuel_type_diesel = naija_cars[naija_cars['Fuel Type'] == 'Diesel']

# Verify
fuel_type_diesel

# Get a list of all car makes that use 'Diesel'

unique_fuel_type_diesel_make = fuel_type_diesel['Make'].unique()

print(unique_fuel_type_diesel_make)

# This is to get the number of each vehicle make and model that uses diesel

count_diesel_make = fuel_type_diesel[
    {
        'Make', 
        'Model'
    }
].value_counts()

print(count_diesel_make)

# This is to filter for only cars that use "Hybrid"

fuel_type_hybrid = naija_cars[naija_cars['Fuel Type'] == 'Hybrid']

#Verify
fuel_type_hybrid

# Get a list of all car makes that use 'Hybrid'

unique_fuel_type_hybrid_make = fuel_type_hybrid['Make'].unique()

print(unique_fuel_type_hybrid_make)

# This is to get the number of each vehicle make and model that uses hybrid

count_hybrid_make = fuel_type_hybrid[
    {
        'Make', 
        'Model'
    }
].value_counts()

print(count_hybrid_make)

```
### Gear Type

**Ratio of the Different Gear Types**
``` Python
Gear_type = Counter(naija_cars['Gear Type'])

print(Gear_type)

Counter(naija_cars['Gear Type'])
```
**Vehicles that use Automatic, Manual and CVT**

**Automatic Gear Type**

```Python
# Filter for only cars that use "Automatic" gear type

gear_type_automatic = naija_cars[naija_cars['Gear Type'] == 'Automatic']

print(gear_type_automatic)

# Get the number of each vehicle make and model that uses automatic gear type

count_automatic_gear_type = gear_type_automatic[
    {
        'Make',
        'Model',
        'Year of manufacture'
    }
].value_counts()

print(count_automatic_gear_type.head(20))

```
**Manual Gear Type**

```Python
# Filter for only cars that use "Manual" gear type

gear_type_manual = naija_cars[naija_cars['Gear Type'] == 'Manual']

print(gear_type_manual)

# Get the number of each vehicle make and model that uses manual gear type

count_manual_gear_type = gear_type_manual[
    {
        'Make',
        'Model',
        'Year of manufacture'
    }
].value_counts()

print(count_manual_gear_type)
```

**CVT Gear Type**
```Python
# Filter for only cars that use "CVT" gear type
gear_type_CVT = naija_cars[naija_cars['Gear Type'] == 'CVT']

print(gear_type_CVT)

# Get the number of each vehicle make and model that uses CVT gear type
count_CVT_gear_type = gear_type_CVT[
    {
        'Make',
        'Model',
        'Year of manufacture'
    }
].value_counts()

print(count_CVT_gear_type)
```

### Most Popular Car Brands

This analysis aims at revealing the most popular car brands in Nigeria based on the frequency of occurrence in the dataset.

**Car Make**

```Python
for_most_popular_make = naija_cars[
    {
        'Make',
        'Model'
    }
].value_counts()

pd.set_option('display.max_rows', None)

print(for_most_popular_make.sort_values( ascending = False, inplace=True))

# This shows the 20 most popular car make based on the number of of individuals that own them

for_most_popular_make.head(20)
```

**Car Model**
```Python
for_most_popular_model = naija_cars[
    {
        'Make',
        'Model'
    }
].value_counts()

# This shows the 20 most popular car models based on the number of of individuals that own them

for_most_popular_model
```

### Least Popular Car Brands

**Car Model and Make**
```Python
for_least_popular_make = naija_cars[
    {
        'Make',
        'Model'
    }
].value_counts()

print(for_least_popular_make.sort_values( ascending = True, inplace=True))

# This shows the 20 least popular cars based on the number of individuals that own them

for_least_popular_make.head(30)

```

### Body Type Trends and Car Make

This analysis shows the trends in car make and body type in Nigeria over time. 

It can reveal which car brands and body types are becoming more popular and which are losing their popularity.

```Python
unique_car_body_type = naija_cars['Car'].unique()

print(unique_car_body_type)

# Number of vehicles present in each category of car body type
naija_cars['Car'].value_counts()

```
### Car Condition

```Python
# Create a statement to provide the unique values in the "Condition Column"

unique_car_condition = naija_cars['Condition'].unique()

print(unique_car_condition)

# Get the number of vehicles present in each car condition
naija_cars['Condition'].value_counts()
```

**Nigerian Used Cars**
```Python
condition_nigerian_used = naija_cars[naija_cars['Condition'] == 'Nigerian Used']

print(condition_nigerian_used)

nigerian_used = condition_nigerian_used[
    {
        'Make',
        'Model'
    }
].value_counts()

# To display all rows
pd.set_option('display.max_rows', None)

print(nigerian_used)

#nigerian_used_df = nigerian_used.to_frame()
#print(nigerian_used_df.head(len(nigerian_used_df)))
```

**Foreign Used Cars**
```Python
condition_foreign_used = naija_cars[naija_cars['Condition'] == 'Foreign Used']

print(condition_foreign_used)

foreign_used = condition_foreign_used[
    {
        'Make',
        'Model',
        'Year of manufacture',
    }
].value_counts()

pd.set_option('display.max_rows', None)

print(foreign_used)
```

**Brand New Cars**
```Python
condition_brand_new = naija_cars[naija_cars['Condition'] == 'Brand New']

condition_brand_new[
    {
        'Make',
        'Model',
        'Year of manufacture',
        'Registered city'
    }
]
```
### Registered Cities

This insight is basically providing geographical insights on the number of cars registered in each city.

```Python
naija_cars['Registered city'].value_counts()
```

# Phase 5: Share (Complete Report)
![Naija Car Analysis Report](https://github.com/donaldebube/Nigeria-Cars-Dataset-Case-Study-with-Python/blob/master/Nigerian%20Cars%20Analysis%20Report.jpg)

**For the purpose of verification for the case study, kindly click on the link to go through the live project (dashboard) on the Power BI platform.**

[Nigerian Cars Analysis Live Report](https://app.powerbi.com/view?r=eyJrIjoiNzk1MzdlNjctNjBjYS00ZGEzLWE1NDYtMmYwMGI5NmNlYzA0IiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9&embedImagePlaceholder=true)

# Phase 6: Act

### Insights Gathered from Analysis
* Toyota is the most popular car make in Nigeria, followed by Honda and Lexus.
* The majority of cars in Nigeria use petrol as fuel.
* The average price of cars in Nigeria is relatively low compared to other countries, with the most expensive cars being luxury brands such as Mercedes Benz, Rolls Royce and Bentley.
* The number of cars on the road has been steadily increasing over the years, with Lagos having the highest number of registered cars.
* SUVs and Sedans are the most common types of cars in Nigeria.
* The Nigerian automotive industry has potential for growth and investment opportunities, especially in areas such as car manufacturing and assembly.

### Recommendations
**For Nigerians Looking to Sell Vehicles**

* Focus on popular car makes and models in Nigeria, such as Toyota, Honda, and Lexus, as they have a high demand in the market.
* Consider selling Nigerian used cars in good condition, as they are more affordable and appeal to the majority of the market.
* Leverage the insights on the most popular body types and fuel types in Nigeria to help determine the types of cars to stock up on.

**For Nigerians Looking to Purchase Vehicles**

* Consider purchasing Nigerian used cars, as they are more affordable than brand new and foreign used cars.
* Look for cars with fuel-efficient engines, such as those that run on petrol, hybrid or electric, to save on fuel costs.
* Utilize insights on the most popular car makes and models to help narrow down options and make a more informed decision.




