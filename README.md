# Used Cars Price Analysis and Data Cleaning Project

## Project Overview
This project works with a used cars dataset where the main target variable is **Price**, measured in **lakhs**. The dataset is tabular, where each row represents one used car listing and each column represents a car attribute such as model, location, year, mileage, fuel type, transmission, engine, power, seats, and original new price.

The purpose of this project is to clean the data, prepare it for analysis, and perform basic data manipulation operations that are commonly used in data science and machine learning workflows.

## Objective
The goal of this project is to preprocess the used car dataset and complete the following tasks:
- Identify missing values and handle them correctly
- Remove text units from numeric columns
- Convert selected categorical columns into numerical form using one-hot encoding
- Create a new derived feature
- Perform common dataframe operations such as select, filter, rename, mutate, arrange, and summarize/group by

## Dataset Features
The dataset contains the following major variables:
- **Name** – car make and model
- **Location** – city of sale
- **Year** – manufacturing year
- **Kilometers_Driven** – total distance driven
- **Fuel_Type** – petrol, diesel, CNG, LPG, etc.
- **Transmission** – manual or automatic
- **Owner_Type** – first owner, second owner, etc.
- **Mileage** – fuel efficiency
- **Engine** – engine capacity in CC
- **Power** – engine power in bhp
- **Seats** – number of seats
- **New_Price** – original new price of the car
- **Price** – current used car selling price in lakhs

## Work Done

### 1. Missing Value Handling
Missing values were checked in all columns.

Observed missing values:
- `Mileage` – very few missing values
- `Engine` – few missing values
- `Power` – few missing values
- `Seats` – few missing values
- `New_Price` – a very large number of missing values

#### Action taken
- For **Mileage**, **Engine**, **Power**, and **Seats**, missing values were filled using the **median**.
- The **New_Price** column was dropped.

#### Justification
Median was used because these columns are numeric and may contain outliers. In used car data, some cars have very high engine size, power, or unusual mileage values. Median is more stable than mean and gives a more realistic replacement value. `New_Price` was removed because too many values were missing, and imputing most of the column would reduce data reliability.

### 2. Unit Removal and Numeric Conversion
Some columns contained values with text units attached. These were cleaned so that only numeric values remained.

#### Columns cleaned
- `Mileage` – removed `kmpl` or `km/kg`
- `Engine` – removed `CC`
- `Power` – removed `bhp`
- `New_Price` – removed `Lakh` and converted `Cr` values into lakhs

This step makes the dataset suitable for numerical analysis and modeling.

### 3. One-Hot Encoding
The categorical columns below were converted into one-hot encoded numerical columns:
- `Fuel_Type`
- `Transmission`

Examples of generated columns:
- `Fuel_Type_Diesel`
- `Fuel_Type_Petrol`
- `Fuel_Type_CNG`
- `Transmission_Manual`
- `Transmission_Automatic`

This conversion is useful because machine learning models and many numerical operations require numeric input.

### 4. Feature Engineering
A new column called **Car_Age** was created using the formula:

`Car_Age = 2026 - Year`

This feature helps represent how old the car is, which is an important factor in used car price analysis.

### 5. Data Manipulation Operations Performed
The project also included common dataframe operations:

#### Select
Selected useful columns such as car name, location, year, kilometers driven, price, and car age.

#### Filter
Filtered cars based on conditions, for example:
- cars sold in a specific city
- cars above a certain price

#### Rename
Some columns were renamed to make them easier to understand, such as:
- `Kilometers_Driven` → `KM_Driven`
- `Owner_Type` → `Ownership_Type`
- `Price` → `Used_Car_Price_Lakh`

#### Mutate
Created new calculated columns such as:
- `Car_Age`
- `Price_per_Year_Age`

#### Arrange
Sorted the dataset by used car price to identify the most expensive cars.

#### Summarize with Group By
Grouped the data by location and calculated summary values such as:
- average car price
- average kilometers driven
- number of cars listed

## Tools and Libraries Used
This project was completed in **Python** using:
- **pandas** for data cleaning and transformation
- **numpy** for missing value support
- **re** for extracting numeric values from text columns

## Output
The final cleaned dataset was saved as:

`used_cars_cleaned.csv`

This cleaned dataset is ready for:
- exploratory data analysis
- visualization
- machine learning model building
- price prediction tasks

## Conclusion
This project focused on preparing a used car dataset for analysis by handling missing values, cleaning numeric fields, encoding categorical variables, creating a new useful feature, and performing important dataframe operations. These steps improve data quality and make the dataset suitable for deeper analysis and predictive modeling.


---

# Diabetes Population Sampling and Bootstrap Analysis Project

## Project Overview
This project uses the `diabetes.csv` dataset containing data for **768 patients**. For this assignment, the full dataset is treated as the **population**. The dataset has **8 predictor attributes** and **1 binary response variable**, `Outcome`, where:
- `1` means the patient has diabetes
- `0` means the patient does not have diabetes

The main purpose of this project is to apply **random sampling**, **percentile analysis**, and **bootstrap resampling** to compare sample statistics with population statistics.

## Dataset Features
The dataset contains the following variables:
- **Pregnancies**
- **Glucose**
- **BloodPressure**
- **SkinThickness**
- **Insulin**
- **BMI**
- **DiabetesPedigreeFunction**
- **Age**
- **Outcome**

## Objective
The goal of this project is to perform the following statistical analysis tasks:
- Draw a reproducible random sample of 25 observations
- Compare sample and population statistics for **Glucose**
- Compare the **98th percentile** of **BMI** for the sample and population
- Use **bootstrap sampling with replacement** to estimate average statistics for **BloodPressure**
- Visualize the comparisons using charts
- Report findings clearly in a markdown report

## Work Done

### 1. Random Sampling for Glucose Analysis
A random seed was set to ensure reproducibility, and a random sample of **25 observations** was selected from the population.

#### Statistics calculated
For the variable **Glucose**, the following values were computed:
- Sample mean
- Population mean
- Sample maximum value
- Population maximum value

#### Results
- **Sample mean of Glucose:** 116.6400
- **Population mean of Glucose:** 120.8945
- **Sample highest Glucose value:** 183
- **Population highest Glucose value:** 199

#### Finding
The sample mean is reasonably close to the population mean, but it is not exactly the same because the sample size is small. The maximum Glucose value in the sample is lower than the population maximum, which shows that a small random sample may not capture the most extreme values in the full dataset.

### 2. BMI 98th Percentile Comparison
The **98th percentile** of **BMI** was computed for both the sample and the full population.

#### Results
- **Sample 98th percentile of BMI:** 40.2480
- **Population 98th percentile of BMI:** 47.5260

#### Finding
The sample 98th percentile is lower than the population 98th percentile. This indicates that the small sample does not fully represent the upper-end BMI values that exist in the complete population.

### 3. Bootstrap Analysis for BloodPressure
Bootstrap resampling was performed using the following setup:
- **Number of bootstrap samples:** 500
- **Size of each bootstrap sample:** 150 observations
- **Sampling method:** with replacement (`replace=True`)

For each bootstrap sample, the following statistics were calculated for **BloodPressure**:
- Mean
- Standard deviation
- 98th percentile

After that, the average of these 500 bootstrap statistics was computed and compared with the population statistics.

#### Results
- **Average bootstrap mean of BloodPressure:** 69.1763
- **Population mean of BloodPressure:** 69.1055
- **Average bootstrap standard deviation of BloodPressure:** 19.1689
- **Population standard deviation of BloodPressure:** 19.3558
- **Average bootstrap 98th percentile of BloodPressure:** 98.2538
- **Population 98th percentile of BloodPressure:** 99.3200

#### Finding
The bootstrap averages are very close to the actual population statistics. This shows that bootstrap resampling is an effective way to estimate population behavior, even when working with smaller resampled datasets.

## Charts Created
The following comparison charts were generated for the assignment:
- **Part A:** Glucose mean and maximum comparison between sample and population
- **Part B:** BMI 98th percentile comparison between sample and population
- **Part C:** BloodPressure average bootstrap statistics vs population statistics

These charts help visually explain how close the sample and bootstrap results are to the true population values.

## Report File
A markdown findings report was created using Python string formatting and saved as:

`findings.md`

The report includes:
- Part A findings
- Part B findings
- Part C findings
- Overall conclusion

## Tools and Libraries Used
This project was completed in **Python** using:
- **pandas** for reading data and computing statistics
- **numpy** for reproducibility and numerical operations
- **matplotlib** for charts and visual comparison

## Output Files
The following files were produced as part of the project:
- `diabetes_assignment_solution.py`
- `part_a_glucose_comparison.png`
- `part_b_bmi_p98_comparison.png`
- `part_c_bootstrap_bp_comparison.png`
- `findings.md`
- `cleaned_diabetes.csv` *(if data cleaning or saving step was included later)*

## Conclusion
This project demonstrated how random sampling and bootstrap resampling can be used to compare sample-based statistics with population statistics. The small sample captured the general pattern of the population but missed some extreme values. The bootstrap results were much closer to the population values, showing that repeated resampling provides a strong estimate of the population characteristics.
