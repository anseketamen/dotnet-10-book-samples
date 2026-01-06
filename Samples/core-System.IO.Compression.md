
## System.IO.Compression 名前空間

### ZipArchive クラス

```csharp
using System.IO.Compression;
using System.Text;

File.WriteAllText("test.txt", "Hello, world!");

await using ZipArchive zip = await ZipArchive.CreateAsync(File.Create("test.zip"), ZipArchiveMode.Create, false, Encoding.UTF8);
await zip.CreateEntryFromFileAsync("test.txt", "test.txt");
```
