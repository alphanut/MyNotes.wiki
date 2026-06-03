* Index and range operators can be used with a type that is _countable_. A _countable_ type is a type that has an int property named either Count or Length with an accessible get accessor. [Collection expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions) also rely on countable types.
* The ^ operator indicates the element position from the end of a sequence. For a sequence of length length, ^n points to the element with offset length - n from the start of a sequence. For example, ^1 points to the last element of a sequence and ^length points to the first element of a sequence.

````
int[] xs = [0, 10, 20, 30, 40];
int last = xs[^1];
Console.WriteLine(last);  // output: 40

List<string> lines = ["one", "two", "three", "four"];
string prelast = lines[^2];
Console.WriteLine(prelast);  // output: three

string word = "Twenty";
Index toFirst = ^word.Length;
char first = word[toFirst];
Console.WriteLine(first);  // output: T
````
* As the preceding example shows, expression ^e is of the [System.Index](https://learn.microsoft.com/en-us/dotnet/api/system.index) type. In expression ^e, the result of e must be implicitly convertible to int.
* You can also use the ^ operator with the [range operator](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#range-operator-) to create a range of indices. For more information, see [Indices and ranges](https://learn.microsoft.com/en-us/dotnet/csharp/tutorials/ranges-indexes).
* Beginning with C# 13, the Index from the end operator can be used in an object initializer.

À partir de l’adresse <https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-operators--and->