## System.Text.Json 名前空間


### JsonSerializerOptions クラス

```csharp
using System.Text.Json;

string json = """{"value": 5, "value": 25}""";
JsonSerializerOptions options = new()
{
    AllowDuplicateProperties = false,
    PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower
};

MyClass? parsed = JsonSerializer.Deserialize<MyClass>(json, options);

record MyClass(int Value);
```


```csharp
using System.Text.Json;

var options = new JsonSerializerOptions(JsonSerializerDefaults.Strict)
{
    WriteIndented = true
};

string json = JsonSerializer.Serialize(new MyClass(25), options);
Console.WriteLine(json);

record MyClass(int value);
```


### Utf8JsonWriter クラス

```csharp
using System.Text.Json;

Console.OutputEncoding = System.Text.Encoding.UTF8;
var writer = new Utf8JsonWriter(Console.OpenStandardOutput(), new JsonWriterOptions { Indented = true });

writer.WriteStartObject();
writer.WritePropertyName("data");
writer.WriteBase64StringSegment([0, 1, 2, 3], false);
writer.WriteBase64StringSegment([4, 5, 6, 7], true);
writer.WriteEndObject();
writer.Flush();
```


```csharp
using System.Text.Json;

Console.OutputEncoding = System.Text.Encoding.UTF8;
var writer = new Utf8JsonWriter(Console.OpenStandardOutput(), new JsonWriterOptions { Indented = true });

writer.WriteStartObject();
writer.WritePropertyName("data");
writer.WriteStringValueSegment("Hello, "u8, false);
writer.WriteStringValueSegment("world!"u8, true);
writer.WriteEndObject();
writer.Flush();
```


## System.Text.Json.Nodes 名前空間

### JsonArray クラス

```csharp
using System.Text.Json.Nodes;

var names = new JsonArray(["Tomoka", "Maho", "Airi", "Hinata", "Saki"]);
names.RemoveRange(2, 2);
Console.WriteLine(names.ToJsonString());

names.RemoveAll(node => node?.GetValue<string>()?.Length < 5);
Console.WriteLine(names.ToJsonString());
```


### JsonObject クラス

```csharp
using System.Text.Json.Nodes;

var jsonObject = new JsonObject();
jsonObject["name"] = "Tomoka";

if (jsonObject.TryAdd("age", 12, out int addedIndex))
    Console.WriteLine($"age index: {addedIndex}");

if (jsonObject.TryGetPropertyValue("name", out JsonNode? nameNode, out int nameIndex))
    Console.WriteLine($"name index: {nameIndex}, value: {nameNode}");
```


## System.Text.Json.Serialization 名前空間

### JsonIgnoreCondition 列挙型

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

var myObject = new MyClass(26);
string json = JsonSerializer.Serialize(myObject);
Console.WriteLine(json);

public record MyClass([property: JsonIgnore(Condition = JsonIgnoreCondition.WhenWriting)] int Id);
```


### JsonSourceGenerationOptionsAttribute クラス

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

string json = """{"Value": 5, "Value": 25}""";
MyClass? parsed = JsonSerializer.Deserialize(json, MyContext.Default.MyClass);
Console.WriteLine(parsed);

[JsonSourceGenerationOptions(AllowDuplicateProperties = false)]
[JsonSerializable(typeof(MyClass))]
partial class MyContext : JsonSerializerContext { }

record MyClass(int Value);
```


```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

var hinata = new Person { Name = "Hinata" };
var kagetsu = new Person { Name = "Kagetsu" };
hinata.Sister = kagetsu;
kagetsu.Sister = hinata;

string json = JsonSerializer.Serialize(hinata, PreserveContext.Default.Person);
Console.WriteLine(json);

// 循環参照を処理するSerializationContext
[JsonSourceGenerationOptions(ReferenceHandler = JsonKnownReferenceHandler.Preserve, WriteIndented = true)]
[JsonSerializable(typeof(Person))]
partial class PreserveContext : JsonSerializerContext { }

record Person
{
    public required string Name { get; set; }
    public Person? Sister { get; set; }
}
```


```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

var hinata = new Person { Name = "Hinata" };
var kagetsu = new Person { Name = "Kagetsu" };
hinata.Sister = kagetsu;
kagetsu.Sister = hinata;

string json = JsonSerializer.Serialize(hinata, IgnoreContext.Default.Person);
Console.WriteLine(json);

// 循環参照を無視するSerializationContext
[JsonSourceGenerationOptions(ReferenceHandler = JsonKnownReferenceHandler.IgnoreCycles, WriteIndented = true)]
[JsonSerializable(typeof(Person))]
partial class IgnoreContext : JsonSerializerContext { }

record Person
{
    public required string Name { get; set; }
    public Person? Sister { get; set; }
}
```
