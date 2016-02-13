Entering, Editing, Deleting, or Cloning Input Functions
=======================================================
 
How to enter and input function manually
----------------------------------------
INPUT FUNCTIONS can be added manually by clicking on the ADD FUNCTION icon [[images/addformula.png]] 
(or by or by going to FILE -&gt; ADD FUNCTION).  From here you can select a FUNCTION TYPE 
([[for allowable map types|Allowable Maps]]), click NEXT, and then enter the m-value 
(iterate value - see example below) and the coefficients.  NOTE:  All complex coefficients will be 
entered as ordered pairs. Thus 3+5i is written {3,5}.  After clicking FINISH the newly entered 
function will appear in the list in the left window.

### The m-value determines the ITERATE to be used
When an INPUT FUNCTION is entered, the user must also input the m-value, a positive integer used to 
denote which iterate of the given map is to be used.  **Whenever this map is called by the program, 
it will always take into account this iterate m-value. ** A value m=1 should be used if you do not 
wish a higher iterate to be used. 

### Example
Entering the map {1,0}z<sup>2</sup> + {0,1}, m=2 will indicate the second iterate of the map 
z<sup>2</sup> + i thus producing the map

z → (z<sup>2</sup> + i)<sup>2</sup> +i. 

We will refer to this situation by saying that the map f(z)=z<sup>2</sup> + i is the **sub-generator 
function** for the INPUT FUNCTION (**generator function)** G(z)=(z<sup>2</sup> + i)<sup>2</sup> +i 
where m=2.  That is, G(z) is equal to the 2nd iterate of f(z).

Polar Coordinate Coefficients
-----------------------------
By Checking the box next to "Coefficient Values Use Polar Coordinates" your input will be 
interpreted to be in polar coordinates (r,θ).  When you click "OK" all your coefficients will be 
converted into the corresponding Euclidean coordinates via x = r cos θ and y = r sin θ.  Note that 
you may enter in multiples of PI and fractions of PI as long as your input is of the form a\*PI 
where a is a number (and PI is spelled with two capital letters).

**YOU CAN EDIT, DELETE, OR CLONE AN EXISTING INPUT FUNCTION BY RIGHT CLICKING ON IT AND SELECTING 
YOUR CHOICE OF OPTION. YOU CAN DELETE MULTIPLE INPUT FUNCTIONS AT ONCE BY SELECTING MULTIPLE INPUT 
FUNCTIONS, RIGHT CLICKING, AND THEN CHOOSING THE "DELETE SELECTED ITEMS" OPTION.**
