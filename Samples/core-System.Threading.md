## System.Threading 名前空間

### Volatile クラス

```csharp
public struct DataPayload
{
    public bool Ready;
    public long Value;

    public void Initialize(long value)
    {
        Value = value;
        Volatile.WriteBarrier();
        Ready = true;
    }
}
```
