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