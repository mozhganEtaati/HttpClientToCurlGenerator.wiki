💡 The examples below use POST requests via the **HttpRequestMessage extension**, but the package also supports GET, PUT, DELETE, and PATCH, and works with JSON, XML, or other content types.

## Code Example - CURL in String

```csharp
using System;
using System.Net.Http;
using System.Text;
using HttpClientToCurl;

class Program
{
    static void Main()
    {
        string requestBody = /*lang=json,strict*/ @"{""name"":""sara"",""requestId"":10001001,""amount"":20000}";

        var requestUri = "api/test";
        var httpRequestMessage = new HttpRequestMessage(HttpMethod.Post, requestUri) { Content = newStringContent(requestBody, Encoding.UTF8,MediaTypeNames.Application.Json) };
        httpRequestMessage.Headers.Add("Authorization", "Bearer 4797c126-3f8a-454a-aff1-96c0220dae61");
        var baseAddress = new Uri("http://localhost:1213/v1/");
        string curl = httpRequestMessage.GenerateCurlInString(baseAddress);
        Console.WriteLine("Generated curl command:\n");
        Console.WriteLine(curl);
    }
}
```
## Code Example - CURL in File
```csharp
```
## Code Example - CURL in Console
```csharp
```
