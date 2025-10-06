# Generate Curl from HttpClient in Console

💡 The examples below use POST requests, but the package also supports GET, PUT, DELETE, and PATCH and works with JSON, XML, or other content types.

## Sample Request

```csharp
using System;
using System.Net.Http;
using System.Text;
using HttpClientToCurl;

class Program
{
    static void Main()
    {
    HttpClient client = new();

    var payload = new
    {
        title = "New Post",
        body = "This is the body of the new post",
        userId = 1
    };

    string jsonPayload = JsonSerializer.Serialize(payload);

    HttpRequestMessage request = new(HttpMethod.Post, apiUrl);

    request.Headers.Add("Authorization", "Bearer YourAccessToken"); // Add any necessary headers

    request.Content = new StringContent(jsonPayload, Encoding.UTF8, "application/json");

    // Log the curl command for debugging or testing.
    // This generates a curl command that can be imported into Postman.
    // Use it to check and compare against all the requirements.

    client.GenerateCurlInConsole(request);
    }
}
```
