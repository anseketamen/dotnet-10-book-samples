## System.Runtime.ExceptionServices 名前空間

### ExceptionHandling クラス

```csharp
using System.Runtime.ExceptionServices;

AppDomain.CurrentDomain.UnhandledException += (sender, args) =>
{
    if (args.ExceptionObject is Exception ex)
        Console.WriteLine($"Unhandled exception: {ex.GetType()}");
};

ExceptionHandling.RaiseAppDomainUnhandledExceptionEvent(new InvalidOperationException());

Console.WriteLine("Finished.");
```


```csharp
using System.Runtime.ExceptionServices;

ExceptionHandling.SetUnhandledExceptionHandler(ex =>
{
    Console.WriteLine($"Caught unhandled exception: {ex.GetType()}");
    // アプリ自体を終了させないようにするにはtrueを返す
    return true;
});

Thread thread = new Thread(() => int.Parse("Zero"));
thread.Start();

// メインスレッドで例外をcatchしなかったらアプリは終了する。
// つまり、コメントアウトを解除したら Finished. は表示されない。
// int.Parse("Zero");

Console.WriteLine("Finished.");
```
