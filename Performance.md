### HTTP Request Times (ms)

Tests were run against a SQL database (Azure West Basic (5 DTUs)) and the in memory EF provider. 
All times are in milliseconds. 
Results have been averaged across 5 runs.

```http
GET /api/items HTTP/1.1
Accept: application/vnd.api+json
```

| ITEMS | SQL Server        | In-Memory        |
|-------|-------------------|------------------|
| 1000  | 1049              | 696              |
| 2000  | 1684              | 764              |
| 5000  | 3448              | 1020             |
| 10000 | 6147              | 1592             |
| 15000 | 8604              | 1862             |
| 20000 | 11411             | 2542             |

Future performance evaluations will be performed using [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet). See [#196](https://github.com/json-api-dotnet/JsonApiDotNetCore/pull/196) for details.