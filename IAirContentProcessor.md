# Description
IAirContentProcessor describes behavior of serialization (for request body)/deserialization (for response content) and content type.

```
    public interface IAirContentProcessor
    {
        string ContentType { get; } // You can use AirHttp.Protocols.ContentTypes constants for implementation of _ContentType_

        T DeserializeObject<T>(string serializedObject);

        string SerializeObject<T>(T pocoObject);
    }
```

# Implementation examples
* [XML](https://github.com/Viridovics/AirHttp/blob/master/src/AirHttp.SystemXml/Configuration/SystemXmlAirContentProcessor.cs)
* [Json](https://github.com/Viridovics/AirHttp/blob/master/src/AirHttp.NewtonsoftJson/Configuration/NewtonsoftJsonAirContentProcessor.cs) using NewtonsoftJson

# Embedded implementations
## SimpleJsonContentProcessor
[Implementation](https://github.com/Viridovics/AirHttp/blob/master/src/AirHttp/ContentProcessors/SimpleJsonContentProcessor.cs)

Features
* Support DataContracts
* Case sensitive for fields naming

## WeakJsonContentProcessor
[Implementation](https://github.com/Viridovics/AirHttp/blob/master/src/AirHttp/ContentProcessors/WeakJsonContentProcessor.cs)

Features
* Case insensitive for fields naming
* _Warning_: There may be naming collisions
