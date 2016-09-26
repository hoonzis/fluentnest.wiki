FluentNest can compile some standard C# expressions into queries. The way it's done is by analysing the expression tree and emiting a correct NEST code for each part of the expression. Ofcourse only subset of possible C# queries can be transpiled into NEST.

### Basic approach
Let's take the following expression:

```csharp
var sc = new SearchDescriptor<Car>().Index(index).FilterOn(x => x.Emissions > 2 && x.Price < 20 && x.Emissions < 6);
```

If we analyze it from C# point of view it is a **BinaryExpression** with two childern expression. The right child [x.Emissions < 6] and left child another **BinaryExpression** forming the other logical addition. This one in turn can be decomposed into [x.Emissions > 2] and [x.Price < 2].

We can decompose any expression in this way and generate an adequate NEST query. For instance any logical AND can be compiled into:

```javascript
{"bool": { "must": [left, right] } }
```

If left or right is a logical AND another "bool" "must" combination will follow:

```javascript
{"bool": { "must": [{"bool":{"must": [innerLeft,innerRight]}}, right] } }
```

If we take this approach, the C# above will be compiled into:

```javascript
{
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "must": [
              {
                "range": {
                  "emissions": {
                    "gt": 2.0
                  }
                }
              },
              {
                "range": {
                  "price": {
                    "lt": 20.0
                  }
                }
              }
            ]
          }
        },
        {
          "range": {
            "emissions": {
              "lt": 6.0
            }
          }
        }
      ]
    }
  }
}
```

That is correct, but obviously not very efficient.

### Optimizations and heuristics
There are 2 optimization techniques that we can take:
* Detect consequent AND clauses and generate a single **bool** with multiple inner expressions
* Detect comparisons on same variables / properties to generate proper **Range** filters. 

