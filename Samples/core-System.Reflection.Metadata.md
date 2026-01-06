## System.Reflection.Metadata 名前空間

### EventDefinition 構造体

```csharp
using System.Reflection.Metadata;
using System.Reflection.PortableExecutable;

internal class Program
{
    // イベントを宣言
    public event Action? SomeEvent;

    private static void Main(string[] args)
    {
        // 自身を読み込み
        using var file = File.OpenRead(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, AppDomain.CurrentDomain.FriendlyName + ".dll"));
        using var peReader = new PEReader(file);

        var metadataReader = peReader.GetMetadataReader();

        EventDefinition eventDefinition = metadataReader.GetEventDefinition(metadataReader.EventDefinitions.First());
        // イベントが宣言されている型を取得できるようになった
        TypeDefinition type = metadataReader.GetTypeDefinition(eventDefinition.GetDeclaringType());

        string eventName = metadataReader.GetString(eventDefinition.Name);
        string typeName = metadataReader.GetString(type.Name);
        Console.WriteLine($"{eventName} is in {typeName}");
    }
}
```


### TypeName クラス

```csharp
using System.Reflection.Metadata;

string fullName = typeof(Dictionary<,>).FullName!;
Console.WriteLine(fullName);

TypeName typeName = TypeName.Parse(fullName);
Console.WriteLine(typeName.Namespace);
```


```csharp
using System.Reflection.Metadata;

Console.WriteLine(TypeName.Unescape("hoge\\fuga\\\\piyo"));
```
