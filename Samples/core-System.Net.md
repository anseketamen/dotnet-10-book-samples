## System.Net 名前空間

### CookieException クラス

```csharp
using System.Net;

throw new CookieException("くっきー！");
```


### IPAddress クラス

```csharp
using System.Net;

Console.WriteLine(IPAddress.IsValid("192.168.1.1"));
Console.WriteLine(IPAddress.IsValidUtf8("192.168.1.256"u8));
```


```csharp
using System.Net;

ReadOnlySpan<byte> address="192.168.1.1"u8;
Console.WriteLine(IPAddress.Parse(address));
```


### IPNetwork 構造体

```csharp
using System.Net;

ReadOnlySpan<byte> address="192.168.1.1/24"u8;
Console.WriteLine(IPNetwork.Parse(address));
```
