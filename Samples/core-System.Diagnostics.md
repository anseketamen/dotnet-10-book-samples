## System.Diagnostics 名前空間

### ActivitySource クラス

```csharp
using System.Diagnostics;

ActivitySourceOptions options = new("Source")
{
    TelemetrySchemaUrl = "https://anseketamen.net/schema"
};

using ActivitySource source = new(options);
Console.WriteLine(source.TelemetrySchemaUrl);
```


### ProcessStartInfo クラス

```csharp
using System.Diagnostics;
using System.Runtime.InteropServices;

// CreateNewProcessGroup = true のうちはこのイベントは呼ばれない
Console.CancelKeyPress += (s, e) => Console.WriteLine("Parent received Ctrl+C.");

// 無限ループする子プロセス
var startInfo = new ProcessStartInfo()
{
    FileName = "pwsh",
    CreateNewProcessGroup = true,
    Arguments = """
        -c "Try{While($true){}}Finally{Write-Host ""Child finished.""}"
        """,
    UseShellExecute = false
};

var process = Process.Start(startInfo)!;
await Task.Delay(1000);

// Ctrl+Cを送信
GenerateConsoleCtrlEvent(0, (uint)process.Id);

await Task.Delay(1000);
Console.WriteLine("Parent finished.");

[DllImport("kernel32.dll", SetLastError = true)]
static extern bool GenerateConsoleCtrlEvent(uint dwCrlEvent, uint dwProcessGroupId);
```


## System.Diagnostics.CodeAnalysis 名前空間

### ExperimentalAttribute クラス

```csharp
using System.Diagnostics.CodeAnalysis;

#pragma warning disable TEST_FLAG
Test();

[Experimental(diagnosticId: "TEST_FLAG", Message = "テスト")]
static void Test() => Console.WriteLine();
```


### RequiresDynamicCodeAttribute クラス

```csharp
using System.Diagnostics.CodeAnalysis;

var c = new MyClass();
c.MyDynamicMethod();

[RequiresDynamicCode("message", ExcludeStatics = true)]
class MyClass
{
    public void MyDynamicMethod()
    {
        // リフレクションを使用する処理
    }
}
```
