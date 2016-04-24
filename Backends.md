# BACKENDS

Snorkel is actually a querybuilder for various backends. As long a DB supports
filtering and 3 main query types: raw samples, group by string and group by
integer, snorkel can run queries against it (it just needs to be shown how)

## Supported backends

By default, snorkel supports mongodb - a NoSQL style database, but can be
adjusted to run on [postgres](http://postgresql.org) (with or without JSONB
columns) and [sybil](http://github.com/logv/sybil). 

More backend support is planned in the future, using an ORM library

## Why use postgres vs. mongo vs. something else?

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
