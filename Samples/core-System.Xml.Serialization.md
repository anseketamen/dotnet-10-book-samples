## System.Xml.Serialization 名前空間

```csharp
using System.Xml.Serialization;

var myObject = new MyClass { Date = new DateOnly(2025, 11, 30), Time = new TimeOnly(9, 0, 0) };

var stream = new MemoryStream();
var serializer = new XmlSerializer(typeof(MyClass));
serializer.Serialize(stream, myObject);

Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.OpenStandardOutput().Write(stream.ToArray());

public class MyClass
{
    public DateOnly Date { get; set; }
    public TimeOnly Time { get; set; }
}
```
