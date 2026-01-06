## System.IO 名前空間

### BinaryReader クラス

```csharp
var source = new MemoryStream([0xFF, 0xFF, 0xFF, 0xFF]);

BinaryReader reader = new BinaryReader(source);
Span<byte> buffer = stackalloc byte[5];
reader.ReadExactly(buffer);
```
