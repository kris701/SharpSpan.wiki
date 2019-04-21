### Int FindLowestNumberFast

Namespace: SharpSpan.Lists

**Call:** `YourList.FindLowestNumberFast()`

**Return:** `Int`

Finds the lowest number in a list and returns it.

## Performance

**LINQ Equivalent:** `YourList.Min(x=> Math.Abs(x))`

**Test Method:** [Standard List Test Method](https://github.com/kris701/SharpSpan/wiki/Test-Methods#list-test-methods)

**SharpSpan Method:** `Number = list.FindLowestNumberFast()`

**Other Method:** `Number = NewList.Min(x => Math.Abs(x));`

**SharpSpan Method Performance:** 400 Ticks

**Other Method Performance:** 1100 Ticks

