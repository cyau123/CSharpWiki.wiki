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

# 179 Improving the performance of the List. Measuring the time of the code execution
```
Stopwatch stopwatch = Stopwatch.StartNew();

// call the method
var dates = CreateCollectionOfRandomLength<DateTime>(0);

stopwatch.Stop();

Console.WriteLine($"Execution took {stopwatch.ElapsedMilliseconds} ms");
```

If we start with declaring the capacity of the List right at the beginning, it will be faster because no resizing needed