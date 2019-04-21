### Int FindHighestNumberFast

Namespace: SharpSpan.Lists

**Call:** `YourList.FindHighestNumberFast()`

**Return:** `Int`

Finds the highest number in a list and returns it.

## Performance

**LINQ Equivalent:** `YourList.Max(x => Math.Abs(x))`

**Test Method:** [Standard List Test Method](https://github.com/kris701/SharpSpan/wiki/Test-Methods#list-test-methods)

**SharpSpan Method:** `Number = list.FindHighestNumberFast()`

**Other Method:** `Number = list.NewList.Max();`

**SharpSpan Method Performance:** 400 Ticks

**Other Method Performance:** 630 Ticks

