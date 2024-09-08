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