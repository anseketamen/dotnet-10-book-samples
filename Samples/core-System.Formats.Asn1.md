## System.Formats.Asn1 名前空間

### AsnWriter クラス

```csharp
using System.Formats.Asn1;

using var memoryStream = new MemoryStream();
var writer = new AsnWriter(AsnEncodingRules.DER);

writer.PushSequence();
writer.WriteCharacterString(UniversalTagNumber.UTF8String, "Hello");
writer.PopSequence();

var length = writer.Encode(memoryStream, static (stream, data) =>
{
    stream.Write(data);
    return data.Length;
});

Console.WriteLine(length);
Console.WriteLine(BitConverter.ToString(memoryStream.ToArray()));
```
