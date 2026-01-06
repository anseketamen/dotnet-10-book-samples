## System.Globalization 名前空間

### CompareOptions 列挙型

```csharp
using System.Globalization;

string[] list = [
    "Windows 2000",
    "Windows Me",
    "Windows Vista",
    "Windows 8.1",
];

var numericOrderComparer = StringComparer.Create(CultureInfo.InvariantCulture, CompareOptions.NumericOrdering);

foreach (var element in list.Order(numericOrderComparer))
{
    Console.WriteLine(element);
}
```


### ISOWeek クラス

```csharp
using System.Globalization;

var date = new DateOnly(2025, 12, 30);
var week = ISOWeek.GetWeekOfYear(date);
Console.WriteLine(week);
var year = ISOWeek.GetYear(date);
Console.WriteLine(year);
```
