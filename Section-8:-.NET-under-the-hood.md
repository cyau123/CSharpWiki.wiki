# 225. Common Intermediate Language (CIL)
Just in time compilation
* Compiles CIL (Common Intermediate Language) into binary code at runtime
* A piece of code is only compiled to the binary code right before it is used for the first time
* Specific to the machine the program runs on
* Does not necessarily compile all code

# 226. Common Language Runtime (CLR)

The CLR stands between the Operating system and the Application. It is a runtime environment manages the execution of .NET applications
* JIL
* Memory management
* Error handling
* Thread management
* many more

# 227. Memory of a program. The stack and the heap
The memory is divided into Stack and Heap
## Stack
* One per thread
* Small (1-4 MB)
* No gaps between data
* Automatic removal

## Heap
* One per app
* Large
* Can be fragmented
* Cleaned up by the GC

Stack has a better performance than the heap

# 229. Value types vs reference types
## Value types 
* Value semantics
* Derived from System.ValueType
* Simple build-in types (int, decimal, DateTime, bool)
* All structs (decimal, DateTime)

* int a = 5;
* a stores the value

* Data got stored in a **Stack**

## Reference types
* Reference semantics
* Derived from System.Obect
* Build-in classes (List<T>, object, array)
* All classes

* var listA = new List<int>();
* listA stores the reference

* Reference got stored in a **Stack** -> point to the Data stored in the **Heap**

# 230. Value types vs reference types - practical tips
Change accessors to **init** to make it immutable
```
struct Person
{
  public string Name {get; init;}
}
```
Using immutable types is one of the rules of functional programming

# 231. "ref" keyword
When we want to make change to the reference not the copy of the value,
use **ref** keyword
```
int number = 5;
AddOneToNumber(ref number);
void AddOneToNumber(ref int number)
{
   ++number;
}
```
If do not use ref, we are only make changes to the copy of the value (that is passed to the method)

Note: The variable we pass as a ref parameter must be initialised earlier

# 232. Using "ref" with reference types
Reference types store the address 

# 234. Boxing and unboxing
Boxing is when we assign a value type to an instance of reference type

`object boxedNumber = number;`
Boxing can be done implicitly as it will always work

Unboxing is converting the boxed value back to the value type

# 235. Boxing and unboxing - performance cost
ArrayList {1,2} will need to box everything because ArrayList is List of objects,
so can use List<int>

# 237. Garbage Collector - memory fragmentation and defragmentation
Defragmentation - Moving objects in memory to create **bigger block of free memory**

Triggers of Garbage Collector:

* When the operating system informs the CLR that it has little free memory left
* When the amount of memory occupied by objects on the heap surpasses a given threshold
* When the GC.Collect method is called

# 239. Garbage Collector - generations of objects
Object have 0,1,2 generations
Object from generation 0 that survived the collection gets promoted to generation 1 
LOH (larger than 85000 bytes) usually are not short-lived
Large Object Heap (LOH) will be pinned in the heap, because the more heavy it is, the harder it is to find a large enough chunk of memory to fit in

# 240. Memory leaks
* A memory leak is a situation when some piece of memory is not being **cleaned up, even when the object is no longer in use**
* One of the most common sources of memory leaks in .NET is related to **events**
* Memory leak can also be caused by **static field**

Example:

```
if (someCondtion)
{
 var someClassInstance = new SomeClass();
}

public class SomeClass
{
   private static List<SomeClass> _allExistingInstances = new List<SomeClass>();
   public static int CountOfInstance => _allExistingInstances .Count;
   public SomeClass()
   {
      _allExistingInstances .Add(this);
   }
}
```

Even the if statement has finished, the instance will not be removed from memory as it is still referenced by the static list

# 241. Finalizers
We should never use destructors,
we don't get a guarantee that a destructor will be executed

A destructor will be translated to a method called Finalize (we cannot call the Finalize method, only the GC can call)

`destructor ~Person() {}`

But we cannot say when the GC will run, no guarantee GC.Collect() will happen immediately, or not all object will have the code inside the destructor ran

# 242. Dispose method - introduction
if we not close a file after open it, the next it s open will throw an error

The cleanuo of unmanaged resources is done with the Dispose method

# 243. Dispose method - writing to a file using StreamWriter
StreamWriter
buffers the text (remembers it but does not write it toa file immediate;y

streamWriter.Flush(); (clear the buffer

# 244. Dispose method - reading from a file using StreamReader
removed buffer of the stream reader
`streamreader.DiscardBufferedDate();`



moves the reader to the beginning of the file

`streamReader.BaseStream.Seek(0, SeekOrigin.Begin);`

# 245. Dispose method - implementation
old syntax:

using (var write = new FileWriter(filePath)

{

writer.Writeline("fdsgd")

}

is the syntactic sugar (make it easier to read or write)

of a



try {writer.Write()} finally {}

Starting with C#8

just
using var reader = new FileWriter(filePAth);

read.ReadLineNumber(3);

it will call the Dispose method at the end of the block

# 247. Reading CSV files
the @"C:\USers\Math"
@ will take all things inside the quotes literally

var rows = new List<string[]>();

while(!streamReader.EndOfStream)

{

var streamReader.ReadLine().Split(separator);

rows.Add(cellsInTow)

}

# 248. Assignment - CSV Processing Improvements - Description and requirements
called twice the tes method, ecause the first time is for the just in time compiler, for the code to compile

GC.GetTomtalMemory(true)

perform garbage collect, and se how much memory is in used in byye

# 252. Assignment - CSV Processing Improvements - Reducing the number of boxings
each time an int, decmal or a bool is put into this dictionary, it is boxed

a bool takes one byte, a boxed bool takes 5 or 9 bytes

because the reference itself occupies 4 or 8 bytes
btw, why a bool takes a whole byte, one byte is the smallest anoubt of memory the processor can address
