# 102. Inheriting members from the base class. Protected access modifier

protected methods can be used by derived class, but not outside

# 109. Implicit conversion
must use `m` when declare a decimal, because it represents money
```
decimal a = 10.01m;
```

Implicit conversion example (safe and lossless): 
```
int integer = 10;
decimal b = integer;
```
# 110. Explicit conversion
```
decimal c = 10.01m;
int d = (int)c;
```

But error must occur when the decimal is too big for an int e.g. 10.00000000001m

# 113. Null
`is not null` is more certain than `!= null` because operators can be overloaded
i.e. Someone overloads the operator and does not check for null

# 114. "as" operator

The `as` operator will give `null` if cast fails. Hence it will only works if we cast to **nullable** types. (int , datetime, bool cannot be null)

```
Cheddar cheddar = ingredient as Cheddar;
```
Follow by this, we need to check if cheddar is null.

# 116. Abstract methods
## Virtual methods 
methods that may be overridden in the derived classes

### virtual modifier
* Must have an implementation
* Overriding it is optional

```
public class Cat
{
    public virtual string Sound => "Meow";
}

public class HappyCat : Cat
{
    public override string Sound => "Purr";
}
```

## Abstract methods
methods can only be defined in abstract classes, do not have implementations, implicitly virtual
### abstract modifier
* Can't have an implementation
* Overriding it is obligatory

# 119. Static classes are always sealed
* We cannot derive from Static classes
* Only contain static methods
* Static methods cannot be overridden

# 120. Extension methods

We can initiate multiline text:
```
var multilineText = @"aaa
bbb
ccc
";
```

Extension methods allow us to seemingly add methods to an existing type without modifying this type's source code.

Extension methods must be in a static class

```
public static class StringExtensions
{
    public static int CountLines(this string input) => input.Split(Environment.NewLine).Length;
}
```

Another example:

if Season is an Enum

```
public static class SeasonExtensions
{
    public static Season Next(this Season season)
    {
        int seasonAsInt = (int)season;
        int nextSeason = (seasonAsInt +1) % 4;
        return (Season)nextSeason;
    }
}
```

# 123 Interface vs abstract classes

## Interface
* Defines the set of operations that the implementing type must provide
* Does not provide any implementations on its own
* Does not contain any data

* Abstraction over behaviour
* Defines what an object can do
* Group of types share behaviour
* Example: bird, kite and plane **fly**
* Sure what it is able to do
* Verb
* Example: ICollection has methods like Add, Contains

* **A class can implement multiple interfaces**

## Abstract class
* Blueprint for derived classes, representing a general category of things
* May provide implementations in non-abstract methods. Can also have abstract methods
* Can contain data

* Abstraction over alikeness
* Defines what an object is
* Group of types share general category of things
* Example: bird, snake and dogs **are** animals
* Sure what it is
* Noun

* **A class cannot inherit from multiple classes**

## Both
* Cannot be instantiated