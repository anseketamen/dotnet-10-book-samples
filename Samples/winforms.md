## System.Windows.Forms 名前空間

### Clipboard クラス

```csharp
Thread.CurrentThread.SetApartmentState(ApartmentState.Unknown);
Thread.CurrentThread.SetApartmentState(ApartmentState.STA);

var subaru = new Person("Subaru", 15);
Clipboard.SetDataAsJson("Person", subaru);

if (Clipboard.TryGetData("Person", out Person? person))
    Console.WriteLine($"In clipboard: {person}");

record Person(string Name, int Age);
```


### DataObject クラス

```csharp
Thread.CurrentThread.SetApartmentState(ApartmentState.Unknown);
Thread.CurrentThread.SetApartmentState(ApartmentState.STA);

var subaru = new Person("Subaru", 15);
var dataObject = new DataObject();
dataObject.SetData(DataFormats.UnicodeText, "すばる15歳");
dataObject.SetDataAsJson("Person", subaru);
Clipboard.SetDataObject(dataObject);

// クリップボード内のフォーマット一覧
Console.WriteLine($"Formats: {string.Join(", ", Clipboard.GetDataObject()!.GetFormats())}");

if (Clipboard.TryGetData("Person", out Person? person))
    Console.WriteLine($"In clipboard (Person): {person}");
if (Clipboard.TryGetData(DataFormats.UnicodeText, out string? text))
    Console.WriteLine($"In Clipboard (text): {text}");

record Person(string Name, int Age);
```


### Form クラス

```csharp
Thread.CurrentThread.SetApartmentState(ApartmentState.Unknown);
Thread.CurrentThread.SetApartmentState(ApartmentState.STA);

var form = new Form();
form.Controls.Add(new Label()
{
    Text = "Hello, world!",
});
form.FormScreenCaptureMode = ScreenCaptureMode.HideWindow;

Application.Run(form);
```
