# 55. "out" keyword
We can use the "out" keyword when we want **two results** from a method:

```
var variousNumbers = new int[] { 10, -8, 2, 12, -17 };
// No need to initialise countOfNonPositiveNumbers
int countOfNonPositiveNumbers;

// Or we can declare within the parameter i.e. out int countOfNonPositiveNumbers
var onlyPositive = GetOnlyPositive(variousNumbers, out countOfNonPositiveNumbers);

List<int> GetOnlyPositive(
    int[] numbers, out int countOfNonPositive)
{
    var result = new List<int>();
    countOfNonPositive = 0;
    foreach (var number in numbers)
    {
        if (number > 0)
        {
            result.Add(number);
        }
        else
        {
            ++countOfNonPositive;
        }
    }
    return result;
}
```

# 56. TryParse Method
int.TryPase(aString, out int result) will return a boolean whether the Parse succeeds or not, and assigns the result to the second parameter

```
bool isParsed = int.TryParse(userInput, out int userInputParsedToInt);

if (isParsed)
{
    Console.WriteLine(
        "Parsed successfully, the result is: " + userInputParsedToInt);
}
else
{
    Console.WriteLine(
        $"Could not parse '{userInput}' to int");
}


Console.WriteLine("Press any key to close");
Console.ReadKey();
```

