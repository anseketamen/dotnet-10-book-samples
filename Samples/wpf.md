## System.Security.Cryptography 名前空間

### ProtectedData クラス

`Protect`・`Unprotect`メソッドにSpanベースのオーバーロードが追加されました。また、Spanベースの`TryProtect`・`TryUnprotect`メソッドが追加されました。

```csharp
using System.Security.Cryptography;

ReadOnlySpan<byte> source = "Hello, world!"u8;

// 暗号化
Span<byte> destination = new byte[1024];
var bytesWritten = ProtectedData.Protect(source, DataProtectionScope.CurrentUser, destination, null);
Console.WriteLine($"Encrypted Data: {bytesWritten} bytes");

// 復号
Span<byte> decodedBuffer = new byte[1024];
var bytesDecoded = ProtectedData.Unprotect(destination[..bytesWritten], DataProtectionScope.CurrentUser, decodedBuffer, null);
Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.OpenStandardOutput().Write(decodedBuffer[..bytesDecoded]);
```


## System.Windows 名前空間

### MessageBoxButton 列挙型

```csharp
using System.Windows;

MessageBox.Show("本文","タイトル",MessageBoxButton.AbortRetryIgnore);
```


### MessageBoxResult 列挙型

```csharp
using System.Windows;

MessageBoxResult result = MessageBox.Show("本文", "タイトル", MessageBoxButton.RetryCancel);
Console.WriteLine(result);
```
