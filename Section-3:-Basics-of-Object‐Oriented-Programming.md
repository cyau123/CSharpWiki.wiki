# 78. Validation of constructor parameters
We can use `nameOf(Width)` so that when we change the name of the field (Width), it will be pickup by Visual Studio

`Ctrl + R + R` can change all occurrences of the text, except occurrences within String

```
 public Rectangle(int width, int height)
 {
     Width = GetLengthOrDefault(width, nameof(Width));
     _height = GetLengthOrDefault(height, nameof(_height));
     ++CountOfInstances;
 }

 public int Width { get; }

 private int _height;

 private int GetLengthOrDefault(int length, string name)
 {
    const int defaultValueIfNonPositive = 1;
    if (length <= 0)
    {
        Console.WriteLine($"{name} must be a positive number.");
        return defaultValueIfNonPositive;
    }
    return length;
 }
```
# 81. Properties
## Fields
* Variable-like
* Single access modifier
* No separate getter and setter
* Cannot be overridden in derived classes
* Should always be private

## Properties
* Method-like
* Separate access modifiers for getter and setter
* Getter or setter may be removed
* Can be overridden in derived classes
* Can safely be public

# 83. Computed properties
```
public string Description => $"A rectangle with width {Width} " + $"and height {_height}";
```

# 84. Static methods and classes

Using static methods can save memory
If a private method does not use instance data, make it static

For example:
```
public string NotUsingAnyState() => "abc";
```

All const fields are implicity static
```
public const int NumberOfSides = 4;
```

Need to access using Rectangle.NumberOfSides

# 87. Single Responsibility Principle - Refactoring (part 1)

```private const string Separator = Environment.NewLine;```

will throw an error because the Unix new line character is "\n" while Non Unix (Windows) new line character is "\r\n", it is not known at compile time, so can use

```private static readonly string Separator = Environment.NewLine;```

