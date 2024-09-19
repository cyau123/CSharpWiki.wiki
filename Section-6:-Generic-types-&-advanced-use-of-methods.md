# 174. C# without generics. ArrayList
The ArrayList stores elements of the type **object**

ArrayList variousItems = new ArrayList { 1, false, "abc" };

Problems:
- need to do casting in operations
- The bigger problem happens when we put integer inside the ArrayList, we assign **simple types** to objects (boxing) => The performance will be very bad

# 175. Generic methods

We can add <T> to make the method generic, then it will know T is not the name of a class
```
static class ListExtensions
{
    public static void AddToFront<T>(this List<T> list, T item)
    {
        list.Insert(0, item);
    }
}
```

We can declare the type when we use the method too
```
var ints = new List<int> {1,2,3};
ints.AddToFront<int>(4);
```

# 178. A need for type constraints

`new Random().Next(0, 10)` returns a number between 0 and 9

## Type constraint

Type constraints limit the types that can be used as the generic parameter to some specific group that must meet certain criteria.
For example, here we tell that we only accept types that have parameterless constructor.

```
IEnumerable<T> CreateCollectionOfRandomLength<T>(int maxLength) where T: new()
{
   var length = new Random().Next(maxLength + 1);
   var result = new List<T>();

   for (int i = 0; i < length; ++i)
   {
     // here, use the parameter less contructor
     result .Add(new T());
   }

    return result;
}
```

# 179. Improving the performance of the List. Measuring the time of the code execution
```
Stopwatch stopwatch = Stopwatch.StartNew();

// call the method
var dates = CreateCollectionOfRandomLength<DateTime>(0);

stopwatch.Stop();

Console.WriteLine($"Execution took {stopwatch.ElapsedMilliseconds} ms");
```

If we start with declaring the capacity of the List right at the beginning, it will be faster because no resizing needed

# 180. Type constraints - the constraint on the base type

Base type constraint
```
IEnumerable<TPerson> GetOnlyValid<TPerson>(IEnumerable<TPerson> persons) where TPerson : Person
```

The method will now return a collection of TPersons, so It can be any type as long as the type is derived from a Person or Person itself.
So we can use the type specific method without casting e.g. methods of Employee

# 181. IComparable interface. Ordering objects
Need to implement the IComparable<T> interface
and implement the CompareTo method
Someobject.CompareTo(otherObj) will return 1 or -1 (the value does not matter, only the sign)

```
public class Person: IComparable<Person>
{
   public string Name {get; init;}
   public int YearOfBirth {get; init; }
   
   public int CompareTo(Person other)
   {   
       // if current Person is older, it will be placed after the younger 'other'
       if ( YearOfBirth < other.YearOfBirth) {
           return 1;
       }
       else if ( YearOfBirth > other.YearOfBirth) {
           return -1;
       }
       return 0;
   }
}
```

# 183. Type constraints - numeric types. Generic math

New feature (supported by .Net7 onwards)

so the method can be used on all numeric types
```
public static T Square<T>(T input) where T: INumber<T>
       => input * input;
```

# 184. Type constraints - summary. Multiple type constraints

Multiple type constraints
```
void SomeMethod<TPet, TOwner>(TPet pet, TOwner owner)

where TPet: Pet, IComparable<TPet>

where TOwner: new()
```

# 186. Funcs and Actions
Func<int, bool> predicate
The last type parameter is always the return type, and everything preceding it are the types of parameters

Action<string, string, bool> someAction
this will represent any **void** function taking two strings and a bool

```
bool IsLargerThan10(int number)
{
   return number > 10;
}

bool IsEven(int number)
{
   return number % 2 == 0;
}

Func<int, bool> predicate1 = IsLargerThan10;
Func<int, bool> predicate2 = IsEven;

bool IsAny(IEnumerable<int> numbers, Func<int,bool> predicate) {

   foreach (var number in numbers)
   {
      if predicate(number) {
          return true;
      }
    }
    return false;
}
```

And the use the method, pass the predicate to the method
```
IsAny(numbers, predicate1);
IsAny(numbers, predicate2);
```

# 188. Delegates
A delegate is a type whose instances hold a reference to a method with a particular parameter list and return type

```
ProcessString processString1 = TrimTo5Letters;
ProcessString processString2 = ToUpper;

Console.WriteLine(processString2("hiii"));

string TrimTo5Letters(string input);
{
   return input.SubString(0, 5);
}

string ToUpper(string input)
{
   return input.ToUpper();
}
delegate string ProcessString(string input);
```

Multicast delegate: hold references to more than one function

`Print multicast = print1 + print2 + print3;`

It will call all methods stored in the delegate (print1  ,print2 ,print3)

`multicast("Crocodile")`

# 189. Dictionary - introduction
Two ways to initialize a dictionary

1.
```
new Dictionary<string, string>
{
   ["USA"] = "USD",
   ["India"] = "INR",
};
```

2. 
```
new Dictionary<string, string>
{
   {"USA", "USD"},
   {"India", "INR},
}
```
Can check if the key exists in the dictionary
`if (countryToCurrencyMapping.ContainsKey("Italy")`

# 193. Open-Closed Principle. Strategy design pattern
 In SOLID principles
Open-Closed Principle: Modules, classes, and functions should be opened for extension but closed for modification.
The behaviour can be changed by adding new code, not modifying the existing code

```
public List<int> FilterBy(string filteringType, List<int> numbers)
{
   switch (filteringType)
   {
      case "Even":
         return Select(numbers, number => number % 2 == 0);
      case "Odd":
         return Select(numbers, number => number % 2 == 1);
      default:
         throw new NotSupportedException($"{filteringType} is not a valid filter");
   }
}
```
The implementation of filtering should be independent

```
public class FilteringStrategySelector
{

   private readonly Dictionary<string, Func<int, bool>> _filteringStrategies = 
       new Dictionary<string, Func<int, bool>>
   {
       ["Even"] = number => number % 2 == 0,
       ["Odd"] = number => number % 2 == 1,
   }
   public Func<int, bool> Select(string filteringType)
   {
      if (!_filteringStrategies.ContainsKey(filteringType))
       {
           throw new NotSupportedException($"{filteringType} is not a valid filter");
       }
      return _filteringStrategies[filteringType];
   }
}

var filteringStrategy = new FilteringStrategySelector().Select(userInput);
List<int> result = new NumbersFilter().FilterBy(filteringStrategy, numbers);

public class NumbersFilter 
{
   public List<int> FilterBy(Func<int, bool> predicate , List<int> numbers)
   {
      var result = new List<int>();
      foreach (var num in numbers) {
          if (predicate(number))
          {
             result.Add(number);
          }
      }
       return result;
   }
}
```

