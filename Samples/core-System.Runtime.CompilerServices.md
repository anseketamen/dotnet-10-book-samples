## System.Runtime.CompilerServices 名前空間

### ConditionalWeakTable\<TKey, TValue\> クラス

```csharp
using System.Runtime.CompilerServices;

var table = new ConditionalWeakTable<IReadOnlyCollection<int>, string>();
var key = new HashSet<int>();

// 値をそのまま渡すバージョン
table.GetOrAdd(key, "HashSet");
// キーから値を生成するバージョン
table.GetOrAdd(key, k => k.ToString() ?? string.Empty);
// キーから値を生成し、引数も渡すバージョン
table.GetOrAdd(key, (k, defaultValue) => k.ToString() ?? defaultValue, "DefaultValue");

if (table.Remove(key, out string? value))
{
    Console.WriteLine($"Removed: {value}");
}
```


### DefaultInterpolatedStringHandler 構造体

```csharp
using System.Runtime.CompilerServices;

var handler = new DefaultInterpolatedStringHandler();
handler.AppendFormatted(123);
Console.WriteLine(handler.Text);

handler.Clear();

handler.AppendFormatted(456);
Console.WriteLine(handler.Text);
```


### ExtensionMarkerAttribute クラス

```csharp
using System.Reflection;

var assembly = Assembly.GetExecutingAssembly();
var types = assembly.GetTypes();
foreach (var type in types)
{
    foreach (var property in type.GetProperties())
    {
        var attributes = string.Join(", ", property.GetCustomAttributes(false).Select(a => a.GetType().Name));
        Console.WriteLine($"[{attributes}] {type.Name}.{property.Name}");
    }
}

static class Ex
{
    extension<T>(ICollection<T> c)
    {
        public int Length => c.Count;
    }
}
```


### MethodImplOptions 列挙型

```csharp
using System.Runtime.CompilerServices;

Console.WriteLine(MethodImplOptions.Async.ToString("X"));
```


### InlineArray\<T\> 構造体

```csharp
using System.Runtime.CompilerServices;

var buffer = new InlineArray8<byte>();
"Hello"u8.CopyTo(buffer);
Console.WriteLine(Convert.ToHexStringLower(buffer));
```


```csharp
using System.Runtime.CompilerServices;

var buffer = new EightData<byte>();
"Hello"u8.CopyTo(buffer);
Console.WriteLine(Convert.ToHexStringLower(buffer));

[InlineArray(8)]
public struct EightData<T>
{
    public T Data;
}
```


### UnsafeAccessorTypeAttribute クラス

```csharp
using System.Runtime.CompilerServices;

CallM(null, 418);

// object? c の省略はできない (MissingMethodExceptionが発生)
[UnsafeAccessor(UnsafeAccessorKind.StaticMethod, Name = "M")]
static extern void CallM([UnsafeAccessorType("C")] object? c, int value);

static class C
{
    public static void M(int value) => Console.WriteLine(value);
}
```
