* Filters
 * Basics
 * ValueWithin
* Aggregations
 * Sum
 * Count
 * Cardinality
* GroupBy
* Histogram
* TopHits
* Distinct

## Filters
There are two discinct ways to filter documents in ElasticSearch [Filtered](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-filtered-query.html) and [Filter](https://www.elastic.co/guide/en/elasticsearch/guide/current/_queries_and_filters.html). Both can be achieved with FluentNest.

Filtering using single property
-------------------------------
    var startDate = new DateTime(2010, 1, 1);
    var result = client.Search<Car>(s => s.FilterOn(x => x.Timestamp == startDate));

Basic data types are supported, including enums:

   var result = client.Search<Car>(s => s.Filter(Filters.CreateFilter<Car>(x => x.EngineType == EngineType.Diesel)));

Composing filters
-----------------
FluentNest will translate the lambda passed into combination of *And*, *Or*, *Bool* or similar filters.

    client.Search<Car>(s => s.FilterOn(x => x.Timestamp >= startDate && x.Timestamp <= endDate && x.CarType == "type0"));




Composing filters outside of the query
--------------------------------------
In some cases you might want to compose your filter outside of the query.

    var filter = Filters
          .CreateFilter<User>(x => x.Name == "name1" && x.Age >= 5)
          .AndFilteredOn<User>(x => x.Email == "Email@email1.com");
    var users = client.Search<User>(s => s.Filter(filter));

This becomes usefull when you want to conditionaly filter the query based on some external criteria.
    var filter = Filters.CreateFilter<User>(x => x.Name == "name1" && x.Age >= 5);
    if(filterMail)
	filter = filter.AndFilteredOn<User>(x => x.Email == "Email@email1.com");

var users = client.Search<User>(s => s.Filter(filter));

## Aggregations
## GroupBy
## Histogram
## TopHits
## Distinct