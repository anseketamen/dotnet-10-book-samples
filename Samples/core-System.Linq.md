## System.Linq 名前空間

### AsyncEnumerable クラス

```csharp
var sequence = AsyncEnumerable.Sequence(0, 10, 2)
    .Select(x => x * x);

await foreach (var item in sequence)
{
    Console.WriteLine(item);
}
```


### Enumerable クラス

```csharp
foreach (var x in Enumerable.Sequence(0, 10, 4))
{
    Console.Write(x + " ");
}

Console.WriteLine();

foreach (var x in Enumerable.InfiniteSequence(0, int.MaxValue).Take(4))
{
    Console.Write(x + " ");
}
```


```csharp
List<Person> people = [new Person(1, "Subaru", 2), new Person(2, "Tomoka", 1), new Person(3, "Ginga", 0)];
List<School> schools = [new School(1, "Keishin"), new School(2, "Nashiba")];

var joined = people.LeftJoin(schools,
    person => person.SchoolId,
    school => school.Id,
    (person, school) => new
    {
        person.Id,
        person.Name,
        SchoolName = school?.SchoolName
    });

foreach (var person in joined)
{
    Console.WriteLine(person);
}

record Person(int Id, string Name, int SchoolId = 0);
record School(int Id, string SchoolName);
```


```csharp
Person[] people = [new("Subaru", 15), new("Tomoka", 12), new("Maho", 12)];

foreach (var x in people.Shuffle())
{
    Console.WriteLine(x);
}

record Person(string Name, int Age);
```
