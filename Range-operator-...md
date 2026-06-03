* The .. operator specifies the start and end of a range of indices as its operands.
* The left-hand operand is an inclusive start of a range.
* The right-hand operand is an exclusive end of a range.
* Either of the operands can be an index from the start or from the end of a sequence, as the following example shows:
```
int[] numbers = [0, 10, 20, 30, 40, 50];
int start = 1;
int amountToTake = 3;
int[] subset = numbers[start..(start + amountToTake)];
Display(subset);  // output: 10 20 30

int margin = 1;
int[] inner = numbers[margin..^margin];
Display(inner);  // output: 10 20 30 40

string line = "one two three";
int amountToTakeFromEnd = 5;
Range endIndices = ^amountToTakeFromEnd..^0;
string end = line[endIndices];
Console.WriteLine(end);  // output: three

void Display<T>(IEnumerable<T> xs) => Console.WriteLine(string.Join(" ", xs));
```
* As the preceding example shows, expression a..b is of the [System.Range](https://learn.microsoft.com/en-us/dotnet/api/system.range) type.
* In expression a..b, the results of a and b must be implicitly convertible to [Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32) or [Index](https://learn.microsoft.com/en-us/dotnet/api/system.index).
* Implicit conversions from int to Index throw an [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception) when the value is negative.
* You can omit any of the operands of the .. operator to obtain an open-ended range:
  * a.. is equivalent to a..^0
  * ..b is equivalent to 0..b
  *  .. is equivalent to 0..^0
````
int[] numbers = [0, 10, 20, 30, 40, 50];
int amountToDrop = numbers.Length / 2;

int[] rightHalf = numbers[amountToDrop..];
Display(rightHalf);  // output: 30 40 50

int[] leftHalf = numbers[..^amountToDrop];
Display(leftHalf);  // output: 0 10 20

int[] all = numbers[..];
Display(all);  // output: 0 10 20 30 40 50

void Display<T>(IEnumerable<T> xs) => Console.WriteLine(string.Join(" ", xs));
````
* The following table shows various ways to express collection ranges:

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=fr style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


Range operator expression | Description
-- | --
.. | All   values in the collection.
..end | Values from the start to the end exclusively.
start.. | Values from the start inclusively to the   end.
start..end | Values from the start inclusively to the end exclusively.
^start.. | Values from the start inclusively to the   end counting from the end.
..^end | Values from the start to the end exclusively counting   from the end.
start..^end | Values from start inclusively to end exclusively counting   from the end.
^start..^end | Values from start inclusively to end exclusively both   counting from the end.



</div>

<!--EndFragment-->
</body>

</html>

* The following example demonstrates the effect of using all the ranges presented in the preceding table:
````
int[] oneThroughTen =
[
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
];

Write(oneThroughTen, ..);
Write(oneThroughTen, ..3);
Write(oneThroughTen, 2..);
Write(oneThroughTen, 3..5);
Write(oneThroughTen, ^2..);
Write(oneThroughTen, ..^3);
Write(oneThroughTen, 3..^4);
Write(oneThroughTen, ^4..^2);

static void Write(int[] values, Range range) =>
    Console.WriteLine($"{range}:\t{string.Join(", ", values[range])}");
// Sample output:
//      0..^0:      1, 2, 3, 4, 5, 6, 7, 8, 9, 10
//      0..3:       1, 2, 3
//      2..^0:      3, 4, 5, 6, 7, 8, 9, 10
//      3..5:       4, 5
//      ^2..^0:     9, 10
//      0..^3:      1, 2, 3, 4, 5, 6, 7
//      3..^4:      4, 5, 6
//      ^4..^2:     7, 8
````
À partir de l’adresse <https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-operators--and->