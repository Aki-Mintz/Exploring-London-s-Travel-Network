# Exploring-London-s-Travel-Network

# Exploring London's Travel Network

## Overview

This project analyzes public transportation data from London using SQL to uncover travel patterns, transportation demand, and passenger behavior across different transport modes.

The analysis focuses on identifying the most popular transport types, examining Emirates Airline ridership trends, and investigating years with the lowest Underground and DLR usage. The project demonstrates how SQL can be used to extract meaningful insights from large transportation datasets.

---

## Objectives

- Analyze transportation usage across London's public transport network.
- Identify the most frequently used transport modes.
- Investigate peak usage periods for Emirates Airline.
- Examine years with the lowest Underground and DLR ridership.
- Practice SQL aggregation, filtering, sorting, and data analysis techniques.

---

## Dataset

The dataset contains journey information from Transport for London (TfL), including:

| Column | Description |
|----------|-------------|
| YEAR | Year of recorded journeys |
| MONTH | Month of recorded journeys |
| JOURNEY_TYPE | Transport mode |
| JOURNEYS_MILLIONS | Number of journeys (in millions) |

---

## Tools Used

- SQL
- PostgreSQL
- DataCamp Workspace

---

## SQL Concepts Demonstrated

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- SUM()
- ROUND()
- Aggregate Functions
- Data Filtering
- Sorting and Ranking

---

## Analysis Performed

### 1. Most Popular Transport Types

Calculated the total journeys for each transport mode and ranked them according to overall usage.

#### Results

| Journey Type | Total Journeys (Millions) |
|-------------|-------------------------:|
| Bus | 24,905.19 |
| Underground & DLR | 15,020.47 |
| Overground | 1,666.85 |
| TfL Rail | 411.31 |
| Tram | 314.69 |
| Emirates Airline | 14.58 |

#### Insight

Buses were the most heavily used mode of transportation in London, recording approximately 24.9 billion journeys. Underground and DLR services ranked second, highlighting their importance in supporting daily commuter movement across the city.

---

### 2. Emirates Airline Popularity

Analyzed the top five months with the highest Emirates Airline passenger journeys.

#### Results

| Month | Year | Journeys (Millions) |
|---------|------|-------------------:|
| May | 2012 | 0.53 |
| June | 2012 | 0.38 |
| April | 2012 | 0.24 |
| May | 2013 | 0.19 |
| May | 2015 | 0.19 |

#### Insight

The highest Emirates Airline ridership occurred during 2012, shortly after the service launched. Passenger demand appears to be influenced by tourism, special events, and seasonal travel rather than daily commuting patterns.

---

### 3. Least Popular Years for Underground & DLR

Identified the years with the lowest total Underground and DLR journeys.

#### Results

| Year | Total Journeys (Millions) |
|------|--------------------------:|
| 2020 | 310.18 |
| 2021 | 748.45 |
| 2022 | 1,064.86 |
| 2010 | 1,096.15 |
| 2011 | 1,156.65 |

#### Insight

The sharp decline in 2020 and 2021 corresponds to the COVID-19 pandemic, which significantly reduced public transportation usage. These years recorded the lowest Underground and DLR ridership in the dataset.

---

## Key Findings

- Bus services were London's most utilized transport mode.
- Underground and DLR services formed the second-largest share of total journeys.
- Emirates Airline ridership peaked during its early years of operation.
- Underground and DLR usage experienced significant declines during the COVID-19 pandemic period.
- Transportation data can reveal important trends for infrastructure planning and service management.

---

## Learning Outcomes

Through this project, I strengthened my skills in:

- SQL querying
- Data aggregation and summarization
- Transportation data analysis
- Trend identification
- Business insight generation
- Data-driven storytelling

---

## Repository Structure

```
├── notebook.ipynb
├── README.md
└── screenshots/
```

---

## Acknowledgment

This project was completed as part of the DataCamp Associate Data Engineer in SQL learning track using Transport for London (TfL) journey data.
