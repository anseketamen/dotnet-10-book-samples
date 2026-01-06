## System.Runtime.InteropServices 名前空間

### CollectionsMarshal クラス

```csharp
using System.Collections;
using System.Runtime.InteropServices;

BitArray array = new BitArray([false, true, true, true, true, true, true, true, true]);
Span<byte> bytes = CollectionsMarshal.AsBytes(array);
Console.WriteLine(BitConverter.ToString(bytes.ToArray()));
```


### GCHandleExtensions クラス

```csharp
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

byte[] array = Enumerable.Repeat<byte>(0xAA, 64).ToArray();
using var handle = new PinnedGCHandle<byte[]>(array);

unsafe
{
    byte* pArray = handle.GetAddressOfArrayData();
    var arraySpan = MemoryMarshal.CreateSpan(ref Unsafe.AsRef<byte>(pArray), 12);
    Console.WriteLine("Array : " + BitConverter.ToString(arraySpan.ToArray()));

    void* pObj = handle.GetAddressOfObjectData();
    var objSpan = MemoryMarshal.CreateSpan(ref Unsafe.AsRef<byte>(pObj), 12);
    Console.WriteLine("Object: " + BitConverter.ToString(objSpan.ToArray()));
}
```


### ImmutableCollectionsMarshal クラス

```csharp
using System.Collections.Immutable;
using System.Runtime.InteropServices;

ImmutableArray<char> array = [.. "Hello, world!"];
ImmutableArray<char>.Builder builder = array.ToBuilder();
Memory<char> memory = ImmutableCollectionsMarshal.AsMemory(builder);
Console.WriteLine(memory.Span);
```


### JsonMarshal クラス

```csharp
using System.Text.Json;
using System.Runtime.InteropServices;


byte[] utf8json = """{"name":"Tomoka"}"""u8.ToArray();
JsonDocument doc = JsonDocument.Parse(utf8json);
JsonProperty firstElement = doc.RootElement.EnumerateObject().First();
ReadOnlySpan<byte> utf8Name = JsonMarshal.GetRawUtf8PropertyName(firstElement);

Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.OpenStandardOutput().Write(utf8Name);
```
