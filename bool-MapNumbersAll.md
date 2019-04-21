### bool MapNumbersAll

Namespace: SharpSpan.Lists

**Call:** `YourList.MapNumbersAll(MapMode mapmode, int value)`

**Return:** `bool`

Returns true if all elements in the list satesfy a condition.

**MapModes**

`IsOdd`
`IsEven`
`IsGreaterThan`
`IsGreaterThanOrEqual`
`IsLessThan`
`IsLessThanOrEqual`
`IsEqual`
`IsNotEqual`

## Performance

**LINQ Equivalent:** `YourList.Any(x => x % 2 == 0)`

**Test Method:** [Standard List Test Method](https://github.com/kris701/SharpSpan/wiki/Test-Methods#list-test-methods)

**SharpSpan Method:** `Number = list.MapNumbersAll(MapMode IsEven)`

**Other Method:** `Number = list.Any(x => x % 2 == 0)`

**SharpSpan Method Performance:** 54 Ticks

**Other Method Performance:** 140 Ticks
