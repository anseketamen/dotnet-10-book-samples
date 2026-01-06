## System.Collections.Frozen 名前空間

### FrozenDictionary<TKey, TValue> クラス

```csharp
using System.Collections.Frozen;

var dict = FrozenDictionary.Create(new KeyValuePair<string, int>("1", 1), new KeyValuePair<string, int>("2", 2));
Console.WriteLine(dict["1"]);
```


## System.Collections.Generic 名前空間

### CollectionExtensions クラス

```csharp
int[] source = [0, 1, 2, 0];
IReadOnlySet<int> set = source.ToHashSet().AsReadOnly();
Console.WriteLine(string.Join(", ", set));
```


### OrderedDictionary\<TKey, TValue\> クラス

```csharp
OrderedDictionary<int, string> dict = new()
{
    [0] = "zero",
    [1] = "one",
};

Console.WriteLine(dict.TryAdd(1, "ONE"));

if (dict.TryGetValue(1, out string? value))
{
    Console.WriteLine(value);
}
```


### PriorityQueue\<T\> クラス

```csharp
// 初期容量を100に設定
PriorityQueue<int, int> queue = new(100);
queue.Enqueue(1, 1);
Console.WriteLine(queue.Capacity);
```


## System.Collections.Immutable 名前空間

### ImmutableDictionary クラス

```csharp
using System.Collections.Immutable;

var dict = ImmutableDictionary.CreateRangeWithOverwrite([
    new KeyValuePair<int, string>(1, "One"),
    new KeyValuePair<int, string>(2, "Two"),
]);
Console.WriteLine(dict[1]);
```


## System.Collections.ObjectModel 名前空間

### ReadOnlyCollection クラス

```csharp
using System.Collections.ObjectModel;

ReadOnlyCollection<int> collection = [0, 1, 2];
Console.WriteLine(string.Join(", ", collection));
```

