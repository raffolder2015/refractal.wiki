# Kuvina Triangle
the kuvina triangle is a fractal made by [Kuvina](https://www.youtube.com/@Kuvina), explained in the video [How I made my own Fractal](https://www.youtube.com/watch?v=gQyIZWYZwns). it is largely based on pascal's triangle, but it's not exactly the same.  
the normal kuvina triangle uses a modified pascal's triangle: you start with 1 as always, and to find each new number, you sum the **3 above**; this differs from the original pascal's triangle where you sum the 2 above, in a 6-neighbouring grid. then to make the visualization of the fractal, you color each of the numbers mod any n with an associated color.
## variations
then there are the **infinite** amount of variations you can make to this fractal, such as the *bi version*, where you ignore the center one above and only add those on the sides.  
here are a list of other variations you can make to the Kuvina Triangle:
* the *shadow version*, where you add the 2 on the sides and subtract the middle;
* the *bi skew version*, where you add the one on the left and the other in the middle, but ignore the right one;
* the *shadow skew version*, which is not what it sounds like, but you add the left and middle and subtract the right one.  
  
the list could go on and on, and all are available in the Kuvina Triangle generator i made: you can change row 24 to whichever operation you want.
## generator
the normal fractal generator itself takes an argument, which is the modulus to use when generating the fractal. it saves the result to an image file called `triangle.png`, where you can view the beautiful Kuvina Triangle.  
then, there's the ascii version; this is the version you can run on the fullscreen zoomed out windows terminal, where instead of saving the result to an image file, it displays it through ANSI coloring. this program has an additional -n flag, to show the number associated with every pixel (the -n flag breaks the view when the modulus > 10, as it deals incorrectly with 2-digit numbers).