# Description
HttpClient provides methods for working with REST. This class supports GET, POST, PUT, DELETE, HEAD, PATCH methods. All methods have two version: sync and async. Also there is method _Exec_ for execution web requests with custom _Http method name_.

## Initialization
For creation HttpClient you need filling required parameter _[IAirContentProcessor](https://github.com/Viridovics/AirHttp/wiki/IAirContentProcessor) contentProcessor_. 

### Example
```
var contentProcessor = new WeakJsonContentProcessor();
var airClient = new AirHttpClient(contentProcessor);
```