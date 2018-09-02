# Description
HttpClient provides methods for working with REST. This class supports GET, POST, PUT, DELETE, HEAD, PATCH methods. All methods have two versions: sync and async. Also there is _Exec_ method for execution web requests with custom _Http method name_.

## Initialization
For creation HttpClient you need to fill required parameter _[IAirContentProcessor](https://github.com/Viridovics/AirHttp/wiki/IAirContentProcessor) contentProcessor_. 

### Example
```
var contentProcessor = new WeakJsonContentProcessor();
var airClient = new AirHttpClient(contentProcessor);
```