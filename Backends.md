Snorkel is actually a querybuilder for various backends. As long a DB supports
filtering and 3 main query types: raw samples, group by string and group by
integer, snorkel can run queries against it (snorkel just needs to be shown how)

## Supported backends

By default, snorkel supports mongodb - a NoSQL style database, but can be
adjusted to run on [postgres](http://postgresql.org) (with or without JSONB
columns) and [sybil](http://github.com/logv/sybil). 

More backend support is planned in the future, using an ORM library (probably sequelize)

### MongoDB support

Snorkel has two drivers for mongoDB: `mongo` (which reads & writes snorkel style data schemas) and `mongo_raw`, which reads (but doesn't write) any mongo collection. Use `mongo_raw` if you already have an existing DB that you want to query and visualize, but keep in mind that all samples need a timestamp! if a sample doesn't have a time field, it won't be picked up by snorkel

### Postgres support

Snorkel also has two drivers for postgres. The first driver, `postgres` makes use of postgres JSONB columns and can be used for reading and writing samples. The second driver, `postgres_raw` can be used for reading any postgres table, but can't write samples. 


### Sybil support

Sybil is a custom backend written for speed of reading / querying, at the cost of write speed. To use sybil, install sybil from [its github repo](http://github.com/logv/sybil) using `go get github.com/logv/sybil` and then set the backend to `sybil` in your snorkel config. 


### Why use postgres vs. mongo vs. something else?

Snorkel was originally built on mongo for convenience reasons: it is nice to be
able to add new instrumentation and not have to define and maintain table
schemas.  With mongo, samples can be emitted without any prior schema, allowing
for dynamic and changing instrumentation.

On the other hand, the performance of mongo can be limited. In personal
experiences, a single mongo node is good up to 1 - 3 million data points or so
per dataset, but starts to slow down after that.

After a few million datapoints, using a sharded mongo cluster, postgres or
another DB might be more appropriate, but in general, instrumentation does not
need a large volume of data to get a good picture of what is going on. If you
have 1 million data points, you can still make plenty of insightful
observations about what is going on in your ecosystem.
