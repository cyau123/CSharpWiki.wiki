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