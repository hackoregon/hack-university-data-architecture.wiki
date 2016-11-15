# Data Cleaning and Documenting Documentation

Danny Hendrix and Kyle Joecken

## Abstract

We'd like to begin to document the process of staging, cleaning, and documenting data that Hack Oregon will ingest.  Perhaps this takes the form of a list of considerations for each part of a table/relation (e.g. column names, data types) and a codebook that goes with each table, documenting what each column is and represents.

## List of Issues from Education Project

The eventual intention is to flesh this list out into a more general set of common issues to consider when receiving a new data set.  At the moment I am simply collecting a list of them and possibly categorizing them.

### Naming Conventions

- Tables
- Columns
- Rows

### Columns

- A key column that can be used to join various tables together
- Columns with inconsistent data types

### Rows

- Missing data
- Duplicate data

### General

- Aggregation statistics propagated throughout a 'transactional' table
- Lack of documentation (including data source)

## Codebook Requirements

- One codebook per table
- Source of data clarified in header (with a link if available)
- Description of table in header
- For each column: a datatype, a description of the column, and some example values
- If the values are difficult to parse and changing them is infeasible, value descriptions should be added

## Sample

### Table: performance

#### Description

The `performance` table contains percentages of students that participated in proficiency tests in three subjects (English, Math, Science) as well as a percentage (of the whole student body) that met the proficiency score.

#### Source

The data are provided by the Oregon Department of Education (ODE).  A direct link is unavailable.

#### Columns

`SchoolID`

- Data type: Integer
- Description: A foreign key to the `school` table.
- Example values: 1, 2, 5253

`Eng_Part`

- Data type: Numeric
- Description: The percentage of students that took the English proficiency exam.
- Example values: 100.0, 0.0, 95.4

`Eng_Met`

- Data type: Numeric
- Description: The percentage of students that met the proficiency score on the English proficiency exam.
- Example values: 100.0, 0.0, 95.4

`Math_Part`

- Data type: Numeric
- Description: The percentage of students that took the Math proficiency exam.
- Example values: 100.0, 0.0, 95.4

`Math_Met`

- Data type: Numeric
- Description: The percentage of students that met the proficiency score on the Math proficiency exam.
- Example values: 100.0, 0.0, 95.4

`Sci_Part`

- Data type: Numeric
- Description: The percentage of students that took the Science proficiency exam.
- Example values: 100.0, 0.0, 95.4

`Sci_Met`

- Data type: Numeric
- Description: The percentage of students that met the proficiency score on the Science proficiency exam.
- Example values: 100.0, 0.0, 95.4

## Crime

### Table: Sep-16

#### Description

The 'NIJ2016_SEP01_SEP30.xlsx' file contains Portland crime data information for September 2016. Each entry is a Call-For-Service (CFS) with information for each, such as crime type.

#### Source 

Portland Police Bureau provided this data to the National Institute of Justice. 
[NIJ Crime Forecasting Challenge](http://www.nij.gov/funding/Pages/fy16-crime-forecasting-challenge.aspx#data)

#### Columns

`Category`

- Data type: String
- Description: The event type as defined by the crime forecasting challenge.
- Example values: Burglary, Motor Vehicle Theft, Street Crimes, Other.

`Call_Groups`

- Data type: String
- Description: Specific crime or suspected crime type.
- Example values: Suspicious, Property Crime, Disorder, Person Crime, Property Crime, Traffic, Non Criminal/Admin

`Type`

- Data type: String
- Description: Short code for Description column.
- Example values: BURG, BURGP, PROWLP, ASSLT, ASSLTT, ASSLTW, DIST, DISTP, DISTW, GANG, ROB, ROBP, ROBW, SHOOT, SHOOTW, SHOTS, STAB, STABW, VICE, RSTLN, VEHREC, VEHST, VEHSTP

`Description`

- Data type: String
- Description: Specific description of suspected crime.
- Example values: "BURGLARY - COLD", "GANG RELATED", "VEHICLE RECOVERED"

`Date`

- Data type: Timestamp
- Description: The date of the CFS.
- Example values: '2016-09-01 00:00:00'

`X_coord`

- Data type: float
- Description: The longitude value of the location of the CFS with the decimal point removed.
- Example values: 7624094

`Y_coord`

- Data type: float
- Description: The latitude value for the location of the CFS with the decimal point removed.
- Example values: 709457

`Census`

- Data type: float
- Description: The number of the census tract for the given CFS. 
- Example values: 4200.0

## Getting Started

We will be using iPython utilizing the Pandas library to clean and manipulate the code for analysis.

First import pandas.

    import pandas as pd

Note that we will now be using 'pd' throughout the code to reference pandas when calling pandas methods.

We will now pull in the September excel file and save it as 'wb' for 'workbook'. We will then rename the columns to be more readable.

    wb = pd.read_excel('data/Sep16/NIJ2016_SEP01_SEP30.xlsx')
    wb.columns = ['category','call_groups','type','description','date','x_coord','y_coord','census']



