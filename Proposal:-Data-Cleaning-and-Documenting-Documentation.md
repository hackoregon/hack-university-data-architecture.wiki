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

## Codebook Requirements/Sample

### Requirements

- One codebook per table
- Source of data clarified in header
- Description of table in header
- For each column: a datatype, a description of the column, and some example values
- If the values are difficult to parse and changing them is infeasible, value descriptions should be added