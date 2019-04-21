Performance increases:

SharpSpan Method | SharpSpan Performance (Ticks) | Other Method | Other Performance (Ticks) | Difference %    |
---------------- | ----------------------------- |------------- |-------------------------- |---------------- |
YourList.FindLowestNumberFast() | 400 | YourList.Min(x=> Math.Abs(x)) | 1100 | +275%
YourList.FindLowestNumberIndexFast() | 390 | YourList.IndexOf(NewList.Min()) | 650 | +166%
YourList.FindHighestNumberFast() | 400 | YourList.Max(x => Math.Abs(x)) | 630 | +157%
YourList.FindHighestNumberIndexFast() | 400 | YourList.IndexOf(NewList.Max()) | 640 | +160%
YourList.MapNumbers(MapMode mapmode, int Value) | 1060 | YourList.Select(x => x % 2 == 0).ToList() | 1100 | +103% ([Note](https://github.com/kris701/SharpSpan/wiki/List-bool--MapNumbers#performance))
YourList.MapNumbersAll(MapMode mapmode, int Value) | 54 | YourList.Any(x => x % 2 == 0) | 140 | +259%