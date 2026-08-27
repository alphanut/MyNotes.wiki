## `std::setw` and `std::setfill`
`std::setw` stands for "set width" and is part of the `<iomanip>` header. It sets the width of the next input or output field on a stream, meaning the next value inserted into or extracted from the stream will occupy at least the specified number of characters.

If the value is shorter than the specified width, the stream will pad it with **spaces** (or another character if `std::setfill` is used). If the value is longer, it will be printed in full without truncation.

The width set by `std::setw` is not sticky; it applies only to the next I/O operation and then resets to zero.
```
#include <iostream>
#include <iomanip>`
int main() {
    int num = 42;
    std::cout << std::setw(6) << num << std::endl; // Output: "    42"
    return 0;
}
```

```
#include <iostream>
#include <iomanip>`
int main() {
    int num = 42;
    std::cout << std::setw(6) << std::setfill('0') << num << std::endl; // Output: "000042"
    return 0;
}
```