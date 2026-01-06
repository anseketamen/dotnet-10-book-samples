## System 名前空間

### ArgumentOutOfRangeException クラス

```csharp
int? x = 1;
int? y = null;

// .NET 9ではCS0313エラー
ArgumentOutOfRangeException.ThrowIfEqual(x, y);
```


### Console クラス

```csharp
ReadOnlySpan<char> message = "Hello, world!";
Console.WriteLine(message);
```


### Convert クラス

```csharp
ReadOnlySpan<byte> source = "010203"u8;
byte[] array = Convert.FromHexString(source);
Console.WriteLine(BitConverter.ToString(array));
```


### EventHandler デリゲート

```csharp
var c = new MyClass();
// 以前は (object? sender, int eventArgs) の形で、senderのキャストが必要だった
c.MyEvent += (MyClass sender, int eventArgs) => { };

class MyClass
{
    public event EventHandler<MyClass, int>? MyEvent;
}
```


### Guid 構造体

```csharp
ReadOnlySpan<byte> source = "01234567-8901-2345-6789-012345678901"u8;
var guid = Guid.Parse(source);
Console.WriteLine(guid);
```


### Int128 構造体

```csharp
Int128 x = (Int128)1e+20;
Int128 higher = Int128.BigMul(x, x, out Int128 lower);
Console.WriteLine($"H: {higher}");
Console.WriteLine($"L: {lower}");
```


### MemoryExtensions クラス

```csharp
ReadOnlySpan<int> data = [0, 1, 2, 3, 4];
var comparer = new AhoComparer();
Console.WriteLine(data.Contains(5, comparer));

// アホになるかどうかで同一判定するComparer
class AhoComparer : IEqualityComparer<int>
{
    public bool Equals(int x, int y) => IsAho(x) == IsAho(y);
    public int GetHashCode(int obj) => obj;

    private static bool IsAho(int x)
    {
        if (x <= 0)
            return false;

        // 3の倍数か5の倍数
        if (x % 3 == 0 || x % 5 == 0)
            return true;

        // 3がつく数 最大長になるのは2147483647で10桁
        var buffer = (stackalloc byte[10]);
        if (x.TryFormat(buffer, out var bytesWritten) && buffer.Contains((byte)'3'))
            return true;

        return false;
    }
}
```

```csharp
using System.Buffers;

ReadOnlySpan<char> source = "Windows 98".AsSpan();
Console.WriteLine(source.CountAny("0123456789"));

Span<char> mutableSource = source.ToArray().AsSpan();

mutableSource.ReplaceAny(SearchValues.Create("0123456789"), '1');
Console.WriteLine(mutableSource);

mutableSource.ReplaceAnyExcept(SearchValues.Create("0123456789"), '-');
Console.WriteLine(mutableSource);
```


### MemoryExtensions.SpanSplitEnumerator\<T\> 構造体

```csharp
ReadOnlySpan<char> message = "Hello, world! see you!".AsSpan();
string[] result = message.Split(' ').ToArray();
Console.WriteLine(result.Length);

public static class Ex
{
    public static string[] ToArray(this MemoryExtensions.SpanSplitEnumerator<char> enumerator)
    {
        var elements = new List<string>();
        foreach (var range in enumerator)
        {
            elements.Add(enumerator.Source[range].ToString());
        }
        return elements.ToArray();
    }
}
```


### Random クラス

```csharp
var r = new Incremental();

Console.WriteLine(r.GetHexString(16));
Console.WriteLine(r.GetString("●○", 16));

class Incremental : Random
{
    private int _count;
    public override int Next(int maxValue) => ++_count < maxValue ? _count : (_count = 0);
}
```


### StringNormalizationExtensions クラス

```csharp
string msg1 = "どうして";
string msg2 = "と\u3099うして";

Console.WriteLine($"{msg1}: {msg1.GetNormalizedLength()}");
Console.WriteLine($"{msg2}: {msg2.GetNormalizedLength()}");
```


### TimeSpan クラス

```csharp
// .NET 9 では f1 側が CS0123 エラー
Func<long, TimeSpan> f1 = TimeSpan.FromMilliseconds;
Func<long, long, TimeSpan> f2 = TimeSpan.FromMilliseconds;

Console.WriteLine(f1(1000));
Console.WriteLine(f2(1000, 0));
```


### Version クラス

```csharp
if (Version.TryParse("1.2.3"u8, out Version? v))
{
    Console.WriteLine(v);
}
```
