## System.Security.Claims 名前空間

### ClaimsIdentity クラス

```csharp
using System.Security.Claims;

List<Claim> claims = [new Claim(ClaimTypes.Name, "Tomoka")];
var identity = new ClaimsIdentity(claims: claims, stringComparison: StringComparison.Ordinal);
Console.WriteLine(identity.HasClaim(ClaimTypes.Name, "Tomoka"));
Console.WriteLine(identity.HasClaim(ClaimTypes.Name, "tomoka"));
```
