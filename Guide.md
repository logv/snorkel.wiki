## Views

In analytics applications, many queries are of the form: `SELECT METRIC(COL_1), METRIC(COL_2) FROM <dataset> GROUP BY DIM_1, DIM_2, DIM_3 WHERE <filter1> AND <filter2> AND <filter3>` or have similarities with that query.

In snorkel, each "view" is a visualization + query type on the underlying data. All the views in snorkel are powered off the idea of sharing the inputs between queries and being able to fluidly jump between views inside a dataset. 

The main query types that snorkel uses are table queries, time series queries, histogram queries and raw sample queries. All the views are based off these 4 simple queries. 






# UNDER CONSTRUCTION


## Main Views

### Table 

### Time Series

### Distribution

### Samples


## Alternative Views

### Bar Graph

### Stacked Area

### Grouped Distributions

### Scatter Plots

## Advanced Views 

### AutoCorrelation & Lag Plots

### Drilldown & Impact Analysis

## Writing your own View



