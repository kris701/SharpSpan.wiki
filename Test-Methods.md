# Test Methods

## List Test Methods

List tests is done with a variable list size (normally 9999), with random numbers in them. The random numbers are being made as follows:

    List<int> NewList = new List<int>();
    Random NewRand = new Random();
    for (int i = 0; i < 9999; i++)
    {
        NewList.Add(NewRand.Next());
    }

The method of testing the speed is as follows:

    var Watch = System.Diagnostics.Stopwatch.StartNew();

    //Code to test here

    Watch.Stop();

    Console.WriteLine("Done! Took " + Watch.ElapsedTicks + " ticks");