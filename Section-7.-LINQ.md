# 204. LINQ, IEnumerable<T> and method chaining
Linq methods never modify the input collection. A new collection will be created instead

Usually Input and Output is IEnumerable<T>

# 205. Deferred execution
`ToList()` Transforms the query into a list. It materialised the query

**Deferred execution** improves performance

The query is being executed at the same time as the foreach loop iterates
When you write a LINQ query, you're defining the query, but it doesn't immediately execute. Instead, it executes only when you iterate over the query, such as when using a **foreach loop**, calling methods like **ToList()**, **ToArray()**, or **Count()**

Example:

```
var animals = new List<string>() {"Duck", "Lion", "Dolphin", "Tiger"};

var animalsWithD = animals.Where(animal => { Console.WriteLine("checking animal" + animal; return animal.StartsWith('D');});

foreach(var animal in animalsWithD) 
{
   Console.WriteLine(animal);
}
```

Results would be:
Checking animal: Duck
Duck
Checking animal: Lion
Checking animal: Dolphin
Dolphin
Checking animal: Tiger

This is because under the hood, they use a for loop to evaluate the where clause

# 208. Count
The `Count` method is like counting the number of objects return from the where clause
Count(pet => pet.Name = "Bruce")
LongCount(pet => pet.Name ="Bruce")

# 210. OrderBy
OrderBy(pet => pet.Name)
OrderByDescending(pet -> pet.Name)

return IOrderedEnumerable

After calling OrderBy, we can chain it using
`ThenBy` or `ThenByDescending`
We can chain many ThenBy methods

# 212. Where
`var indexesSelectedByUser = new[] {1, 6, 7};`
We can use a take pets which have the desired weight and within the selection of the User
`.Where((pet, index) => pet.Weight < 5 && indexesSelectedByUser.Contains(index))`

# 215. Average. Anonymous types
Anonymous type objects

- Created using object initialiser, we can name the properties however we want

Example: we want to order a list of lists by the average of a list
```
var result = listOfNumbers.Select(listOfNumbers => new {
                     Count = listOfNumbers.Count(),
                     Average = listOfNumbers.Average()
                    })
                    .OrderByDescending(countAndAverage => countAndAverage.Average)
                    .Select(countAndAverage => $"Count is : {countAndAverage.Count} Average is {countAndAverage.Average}"

Console.WriteLine(string.Join(Environment.NewLine, result);
```

- All anonymous type object are ****readonly****, if settable, use named types

# 216. Assignment - Refactoring to LINQ - Description and requirements
We can shorten the code

`.Select(recipe => RecipeFromString(recipe)`
to
`.Select(RecipeFromString)`
****when we pass the lambda parameter to a method and it's the only parameter of this method****

# 219. Assignment - Refactoring to LINQ - Find and Replace window
A temporary file is a miscellaneous file
