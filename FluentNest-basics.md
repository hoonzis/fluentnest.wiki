* [Filters](#filters)
 * [Basic filtering](#basic-filtering)
 * [Composing filters](#composing-filters)
 * [Value Within Filter](#value-within-filter)
* [Aggregations](#aggregations)
 * [Basic aggregations](#basic-aggregations)
 * [Conditional aggregations](#conditional-aggregations)
* [GroupBys](#groupbys)
 * [Basic grouping](#basic-grouping)
 * [Nested groups](#nested-groups)
 * [Dynamic nested groups](#dynamic-nested-groups)
* [Histogram](#histogram)
* [TopHits](#tophits)
* [Distinct values](#distinct-values)

## Filters
ElasticSearch 1.* used to have two different ways of filtering, in NEST these were awailable as [Filtered](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-filtered-query.html) and [Filter](https://www.elastic.co/guide/en/elasticsearch/guide/current/_queries_and_filters.html) queries.

ElasticSearch 2.* has only one way to filter the queries and *Filtered* query is now obsolate in NEST. Filtering with FluentNest is simple:

### Basic filtering
```csharp
var startDate = new DateTime(2010, 1, 1);
var result = client.Search<Car>(s => s.FilterOn(x => x.Timestamp == startDate));
```
Basic data types are supported, including enums:

```csharp
var result = client.Search<Car>(s => s.Filter(x => x.EngineType == EngineType.Diesel));
```

### Composing filters
FluentNest will translate the lambda passed into combination of *And*, *Or*, *Bool* or similar filters.

```csharp
client.Search<Car>(s => s.FilterOn(x => x.Timestamp >= startDate && x.Timestamp <= endDate && x.CarType == "type0"));
```

Other usefull way of composing filters is their creation outside of the query. In some cases you might want to compose your filter outside of the query specially if there is some filters should be applied only if certain conditions in your code are met. This becomes usefull when you want to conditionaly filter the query based on some external criteria.

```csharp
var filter = Filters.CreateFilter<User>(x => x.Name == "name1" && x.Age >= 5);
if(filterMail) {
    filter = filter.AndFilteredOn<User>(x => x.Email == "Email@email1.com");
}
var users = client.Search<User>(s => s.Filter(filter));
```

### Value Within Filter
This filter can be used to check whether given field or property of a document falls within a provided list.

```csharp
var list = new List<string> {"name1", "name2"};
var users = client.Search<User>(sc => sc.FilteredOn(Filters.ValueWithin<User>(x => x.Name, list)));
```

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
### Basic aggregations

```csharp
var result = client.Search<Car>(sc => sc.Aggregations(agg => agg.SumBy(x=>x.Price)));
var result = client.Search<Car>(sc => sc.Aggregations(agg => agg.MaxBy(x=>x.Length)));
var sum = result.Aggs.GetSum<Car, decimal>(x => x.Price);
```

### Conditional aggregations
All the aggregations method can take a lambda filter as second parametr, this allows to filter each aggregation

```csharp
var result = client.Search<Car>(sc => sc.Aggregations(agg => agg
    .SumBy(x => x.Price, x => x.Sold == true)
));
```

### Retrieving multiple aggregations in the same time

```csharp
var result = client.Search<Car>(s => s.Aggregations(agg => agg
    .CountBy(x => x.Name, c => c.EngineType == EngineType.Diesel)
    .SumBy(x => x.Price)
    .AverageBy(x => x.Length)
    .CountBy(x => x.CarType)
   .CardinalityBy(x => x.EngineType))
);
```

### Retrieving the values
FluentNest provides a typed container for results, which faciliates the retrieval of values. One does not need to repeat always the type of stored entity

```csharp
var result = client.Search<Car>(sc => sc.Aggregations(agg => agg
    .MinBy(x => x.Length)
    .MaxBy(x=> x.Length))
);

var container = result.Aggs.AsContainer<Car>();
var min = container.GetMin(x => x.Length);
var max = container.GetMax(x => x.Length);
```

## GroupBys
Grouping values is quite essential when creating statistical reports. The most common ussage is a grouping combined with aggregations.

```csharp
var result = client.Search<Car>(sc => sc.Aggregations(agg => agg
    .SumBy(s => s.Price)
    .GroupBy(s => s.EngineType))
);

var carTypesList = result.Aggs.GetGroupBy<Car>(x => x.EngineType);
var carTypesDictionary = result.Aggs.GetDictionary<Car,EngineType>(x => x.EngineType);
```
take into account that EngineType is the type and not the name of the field

Two methods are available to retrieve the results - one gives you an IEnumerable of *INestItem* (NEST defined objects) and the other a simple dictionary.

### Nested groups

Nested groups are wery natural with FluentNest. As a general rule, any aggregation before the *GroupBy* call is grouped, including a different *GroupBy* call.

```csharp
var result =client.Search<Car>(search =>search.Aggregations(agg => agg
    .SumBy(s => s.Price)
    .GroupBy(s => s.EngineType)
    .GroupBy(b => b.CarType)
));
```

### Dynamic nested groups
In some cases you might need to group dynamically on multiple criteria specified at run-time. For such cases there is an overload of **GroupBy** which takes the name of the field for grouping. This overload can be used to obtain nested grouping on a list of fields:

```csharp
var result = client.Search<Car>(search => search.Aggregations(x => agg
    .SumBy<Car>(s => s.Price)
    .GroupBy(new List<string> {"engineType", "carType"})
));
```

## Histogram
Histograms are useful to get documents in buckets, depending on their distribution. There are two ways to use them with *FluentNest*. Either we are interested in the documents per each bucket or we might want to aggregate the data per bucket (sums, averages).

This is the first example, just getting the histogram.

```csharp
var histogram = client.Search<Car>(s => s.Aggregations(a => a
    .DateHistogram(x => x.Timestamp, DateInterval.Month)
);
```

Other way is to wrap any previous aggregation into a histogram.

```csharp
var result = client.Search<Car>(sc => sc.Aggregations(agg => agg
    .SumBy(y => y.Price)
    .IntoHistogram(y => y.Length, 5)
));

```
Of course histograms can be wrapped by groups and vice-versa.

```csharp
var histogram = client.Search<Car>(s => s.Aggregations(a => a
    .DateHistogram(x => x.Timestamp, DateInterval.Month)
    .GroupBy(x => x.CarType))
);
```

## TopHits
Top hits aggregations are and easy way to get the documents snapshot per each buckets. One has to provide the size and the fields of the document to retrieve (not obligatory). This example will get 3 documents per bucket, retrieving the *Name* of each document.

```csharp
var result = client.Search<Car>(search => search.Aggregations(agg => agg
    .TopHits(3, x => x.Name)
    .GroupBy(b => b.CarType)
));
```

### Sorted Top Hits

To get the documents that contribute in certain way to each bucket, *SortedTopHits* provides a way to sort the top hits. For instance the following query tries to get the maximum per bucket and for each bucket, we get the documents that contribute to the maximum.

```csharp
var result = client.Search<User>(search => search.Aggregations(agg => agg
    .SortedTopHits(40, x=>x.Age, SortType.Descending, x=>x.Name, y=>y.Email)
    .MaxBy(x=>x.Age)
    .GroupBy(b => b.Nationality))
);
```

There are also dedicated methods to retieve the values.

```csharp
var userByNationality = result.Aggs.GetGroupBy<User>(x => x.Nationality).ToList();
var firstNotionality = userByNationality.First();
var oldestt = firstNotionality.GetSortedTopHits<User>(x => x.Name, SortType.Ascending).ToList();
Check.That(oldestt).HasSize(10);
```
Few more details about TopHits are available on [this blog](http://www.hoonzis.com/elasticsearch-tophits-fluentnest/)

## Distinct values

```csharp
var result = client.Search<Car>(search => search.Aggregations(x => agg
    .DistinctBy<Car>(x => x.CarType)
    .DistinctBy(x => x.EngineType)
));
var distinctCarTypes = result.Aggs.GetDistinct<Car, String>(x => x.CarType);
var engineTypes = result.Aggs.GetDistinct<Car, EngineType>(x => x.EngineType);
```