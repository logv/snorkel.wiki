Snorkel is in essence a query builder for sybil - a NoSQL style OLAP. Sybil is a custom backend written for snorkel and append only instrumentation. When installing snorkel from pypi, sybil will get installed as well. 


### Backend History

Snorkel was originally built on mongo for convenience reasons: it is nice to be
able to add new instrumentation and not have to define and maintain table
schemas.  With mongo, samples can be emitted without any prior schema, allowing
for dynamic and changing instrumentation.

On the other hand, the performance of mongo can be limited. In personal
experiences, a single mongo node is good up to 1 - 3 million data points or so
per dataset, but starts to slow down after that.

In general, instrumentation does not need a large volume of data to get a good picture of what is going on. If you
have 1 million data points, you can still make plenty of insightful
observations about what is going on in your ecosystem. However, I knew that it should
be possible to write a backend that is able to query more than 3mm datasets, so I decided to investigate what it would take to build a better backend and set down the path of building a custom datastore to support snorkel's use cases better.

