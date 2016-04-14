* Filters
 * Basics
 * Composing filters
 * ValueWithin
* Aggregations
 * Basics
 * Conditional
* GroupBy
* Histogram
* TopHits
* Distinct

## Filters
There are two discinct ways to filter documents in ElasticSearch [Filtered](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-filtered-query.html) and [Filter](https://www.elastic.co/guide/en/elasticsearch/guide/current/_queries_and_filters.html). Both can be achieved with FluentNest.

### Basics

    var startDate = new DateTime(2010, 1, 1);
    var result = client.Search<Car>(s => s.FilterOn(x => x.Timestamp == startDate));

Basic data types are supported, including enums:

   var result = client.Search<Car>(s => s.Filter(Filters.CreateFilter<Car>(x => x.EngineType == EngineType.Diesel)));

### Composing filters
FluentNest will translate the lambda passed into combination of *And*, *Or*, *Bool* or similar filters.

    client.Search<Car>(s => s.FilterOn(x => x.Timestamp >= startDate && x.Timestamp <= endDate && x.CarType == "type0"));


Other usefull way of composing filters is their creation outside of the query. In some cases you might want to compose your filter outside of the query.

    var filter = Filters
          .CreateFilter<User>(x => x.Name == "name1" && x.Age >= 5)
          .AndFilteredOn<User>(x => x.Email == "Email@email1.com");
    var users = client.Search<User>(s => s.Filter(filter));

This becomes usefull when you want to conditionaly filter the query based on some external criteria.
    var filter = Filters.CreateFilter<User>(x => x.Name == "name1" && x.Age >= 5);
    if(filterMail)
	filter = filter.AndFilteredOn<User>(x => x.Email == "Email@email1.com");

var users = client.Search<User>(s => s.Filter(filter));

### Value Within Filter

    var list = new List<string> {"name1", "name2"};
    var users = client.Search<User>(sc => sc.FilteredOn(Filters.ValueWithin<User>(x => x.Name, list)));

## Aggregations
Currently supported basics aggregatsions are:

* Sum
* Average
* Count
* Cardinality
* Percentile
* Stats
* Max

All of them can be used the same way, here are few examples:
### Basics

    var result = client.Search<Car>(sc => sc.Aggregations(agg => agg
	.SumBy(x=>x.Price)
    ));
   var result = client.Search<Car>(sc => sc.Aggregations(agg => agg.MaxBy(x=>x.Length)));

### Conditional aggregations
All the aggregations method can take a lambda filter as second parametr, this allows to filter each aggregation

    var result = client.Search<Car>(sc => sc.Aggregations(agg => agg
	.SumBy(x => x.Price, x => x.Sold == true)
    ));

### Retrieving multiple aggregations in the same time

    var result = client.Search<Car>(s => s.Aggregations(agg => agg
	.CountBy(x => x.Name, c => c.EngineType == EngineType.Diesel)
	.SumBy(x => x.Price)
	.AverageBy(x => x.Length)
	.CountBy(x => x.CarType)
	.CardinalityBy(x => x.EngineType))
    );

## GroupBy
## Histogram
## TopHits
## Distinct