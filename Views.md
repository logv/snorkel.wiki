## Views

In snorkel (and many analytics applications), many queries are of the form: `SELECT <aggregations> FROM <dataset> GROUP BY <groupings> WHERE <filter>` or have similarities with that query.

All the views in snorkel are based off this simple query, as each "view" is a visualization + query type on the underlying data. Sharing the inputs between views inside a dataset is vital to quick and iterative analysis. 

For example, if you select a GROUP BY in a Time Series view, that GROUP BY will be retained when you switch to any other view that uses GROUP BY. As a premise, snorkel tries to keep the query parameters overlapping between views as much as possible.

For more details on what the various controls in the sidebar do, check the [[Sidebar|Sidebar]] wiki page


## Main Views

### Table 

The table view displays rows of aggregate results. It is the equivalent of the standard SQL query outlined in the intro. In the screenshot above, a comparison query against 1 day ago is being displayed (see the comparison section for more details about comparison queries) 

### Time Series

A time series is a line graph that is keyed on the "time" field of a dataset. Snorkel will attempt to guess the appropriate time field, but you can always provide your own through the UI. 

### Distribution


The distribution query shows you the full distribution of a metric for a population. 

### Samples

Screenshot coming!

## Comparisons

Some of the above views support the idea of *comparison* queries. The comparison query can either be based on time (compare the current query against itself a week ago) or on filters (compare the current query against a sub-slice of the data). 

Comparisons are a powerful way of looking at and comparing data. They can be used for running experiments, discovering root causes or even just understanding the details of the dataset better. 

## Additional Views


Snorkel supports the above 4 views, as well as several others, including: bar graphs, stacked area, grouped distributions, scatter plots and drilldowns.