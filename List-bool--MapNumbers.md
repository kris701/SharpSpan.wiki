### List<bool> MapNumbers

Namespace: SharpSpan.Lists

**Call:** `YourList.MapNumbers(MapMode mapmode, int value)`

**Return:** `List<bool>`

Makes a new list, from the sender list, and fills it with bools that correspond to the selected MapMode.

**MapModes**

`IsOdd`
`IsEven`
`IsGreaterThan`
`IsGreaterThanOrEqual`
`IsLessThan`
`IsLessThanOrEqual`
`IsEqual`
`IsNotEqual`

**Example**

With a list of [1,2,3,4] if you called the function MapNumbers(MapMode.IsOdd), you will get a list containing this: [True, False, True, False]

## Performance

**LINQ Equivalent:** `YourList.Select(x => x % 2 == 0).ToList();`

**Test Method:** [Standard List Test Method](https://github.com/kris701/SharpSpan/wiki/Test-Methods#list-test-methods)

**SharpSpan Method:** `Number = list.MapNumbers(MapMode IsEven)`

**Other Method:** `Number = list.Select(x => x % 2 == 0).ToList();`

**SharpSpan Method Performance:** 1060 Ticks

**Other Method Performance:** 1100 Ticks

*Note: It should be said that if you take only one iteration SharpSpan method runs at a 4292 Ticks and the other runs as 33100 Ticks*
