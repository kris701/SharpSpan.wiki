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

This is being done 50 times to get a good average, where after the speed values are displayed. The whole test code is as follows:

     long SharpSpanSpeed = 0;
     long OtherMethodSpeed = 0;
     for (int j = 0; j < 50; j++)
     {
         List<int> NewList = new List<int>();
         Random NewRand = new Random();
         for (int i = 0; i < 9999; i++)
         {
              NewList.Add(NewRand.Next());
         }

         var Watch = System.Diagnostics.Stopwatch.StartNew();

         // SharpSpan Method Here

         Watch.Stop();

         SharpSpanSpeed += Watch.ElapsedTicks;

         Watch = System.Diagnostics.Stopwatch.StartNew();

         // Other Method Here

         Watch.Stop();

         OtherMethodSpeed += Watch.ElapsedTicks;
     }

     SharpSpanSpeed = SharpSpanSpeed / 50;
     OtherMethodSpeed = OtherMethodSpeed / 50;

     Console.WriteLine("Done! Took " + SharpSpanSpeed + " ticks for SharpSpan Method");
     Console.WriteLine("Done! Took " + OtherMethodSpeed + " ticks for Other Method");

     Console.ReadKey();