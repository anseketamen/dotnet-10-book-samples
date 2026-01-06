## System.Numerics 名前空間

### Vector クラス

```csharp
using System.Numerics;

var source = Enumerable.Repeat<ushort>(0xFF01, Vector<ushort>.Count).ToArray();
var ushorts = new Vector<ushort>(source);

var narrowedWithSaturation = Vector.NarrowWithSaturation(ushorts, ushorts);
Console.WriteLine($"With Saturation: {narrowedWithSaturation[0]}");
var narrowed = Vector.Narrow(ushorts, ushorts);
Console.WriteLine($"Without Saturation: {narrowed[0]}");
```


### Vector2 構造体

```csharp
using System.Numerics;

Vector2 x = new Vector2(1, 2);
Vector2 y = new Vector2(3, 4);
float cross = Vector2.Cross(x, y);

// 1 * 4 - 2 * 3 = -2
Console.WriteLine(cross);
```


### Vector4 構造体

Vector2と同様に、Generic Mathに対応するプロパティやメソッド、演算子が追加されました。また、クロス積を計算する`Cross`メソッドが追加されました。

```csharp
using System.Numerics;

Vector4 x = new Vector4(1, 2, 3, 4);
Vector4 y = new Vector4(5, 6, 7, 8);

Console.WriteLine(Vector4.Cross(x, y));
```
