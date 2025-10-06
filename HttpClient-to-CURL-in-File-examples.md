# Generate Curl from HttpClient in File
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

     // config is optional
     client.GenerateCurlInFile(request, config =>
     {
         // Customize file configuration if needed
         config.TurnOn = true; // Enable generating curl command to file
         config.Filename = "curl_commands.txt"; // Specify the file name
         config.Path = "C:\\Path\\To\\Directory"; // Specify the directory path
         config.NeedAddDefaultHeaders = true; // Specify if default headers should be included
     });

    }
}
```
