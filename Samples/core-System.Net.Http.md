## System.Net.Http 名前空間

### HttpMethod クラス

```csharp
using var client = new HttpClient();
var response = await client.SendAsync(new HttpRequestMessage(HttpMethod.Query, "https://anseketamen.net"));
Console.WriteLine(response.StatusCode);
```
