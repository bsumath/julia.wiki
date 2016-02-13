**ATTRACTOR SETS**

In this page we describe the methods used to create the OUTPUT SETS when

1.  [SET TYPE = ATTRACTOR and PROCESS TYPE = RANDOM](#SET%20TYPE%20=%20ATTRACTOR%20and%20PROCESS%20TYPE%20=%20RANDOM) and,
2.  [SET TYPE = ATTRACTOR and PROCESS TYPE = FULL](#SET%20TYPE%20=%20ATTRACTOR%20and%20PROCESS%20TYPE%20=%20FULL)

The COMPOSITE button and the INDIVIDUAL button will do the same thing when only a single INPUT FUNCTION is selected.  When multiple INPUT FUNCTIONS are selected the COMPOSITE button will follow the below algorithm B1 or 2.   When multiple INPUT FUNCTIONS are selected the INDIVIDUAL button will follow the below algorithm A1 or 2 for each selected function individually.  Thus if three INPUT FUNCTIONS are selected, then the INDIVIDUAL button will create three OUTPUT SETS, one for each selected INPUT FUNCTION.

**1. [SET TYPE = ATTRACTOR and PROCESS TYPE = RANDOM]()**

**A1. Single Function Iteration Algorithm (when only one INPUT FUNCTION is selected):**

Note:  Since only one INPUT FUNCTION is selected, there is actually no randomness involved.  In this case, the Attractor set is simply a finite portion of the orbit of z<sub>0</sub>.  Thus this set of options can be used to display the **[Iterates of a Seed Value]()** by setting the number of SKIPS equal to 0. 

> **I.** Call
>
> -   the selected INPUT FUNCTION by the name F(z)
>
> -   the (complex number) SEED VALUE by the name z<sub>0</sub>
>
> -   the number of POINTS TO PLOT by the name N
>
> -   the number of SKIPS by the name S
>      
>
> **II.** Compute the complex numbers z<sub>1</sub> = F(z<sub>0</sub>),  z<sub>2</sub> = F(z<sub>1</sub>), z<sub>3</sub> = F(z<sub>2</sub>), ...  Continue this process N+S times to get a sequence of complex numbers z<sub>0</sub>, z<sub>1</sub>,..., z<sub>N+S</sub> such that F(z<sub>n-1</sub>) = z<sub>n</sub>.
> **III.** The set of points {z<sub>S+1</sub>, z<sub>S+2</sub>,..., z<sub>N+S</sub>}, formed by skipping the first S points of the sequence, is called the **(Approximate) Attractor set of F(z)**.  It is this set which is created as an OUTPUT SET and labeled with the map which generated it.  For N and S large we get better approximations to the actual Attractor set of F(z).
>  

**B1. Multiple Function (IFS) Algorithm (when multiple INPUT FUNCTIONS are selected):**

> We follow the above algorithm, but with a slight change.  Call the selected INPUT FUNCTIONS by the names G<sub>1</sub>,...,G<sub>k</sub> and change item II above as follows. Starting with z<sub>0</sub> we randomly choose a map F<sub>1</sub> from G<sub>0</sub>, ..., G<sub>k</sub> and then calculate z<sub>1</sub> = F<sub>1</sub>(z<sub>0</sub>).  Then randomly choose a map F<sub>2</sub> from G<sub>1</sub>, ..., G<sub>k</sub> and then calculate z<sub>2</sub> = F<sub>2</sub>(z<sub>1</sub>). Iterate this process N+S times to get a sequence of complex numbers z<sub>0</sub>, z<sub>1</sub>, ..., z<sub>N+S</sub>.  The set of points {z<sub>S+1</sub>, z<sub>S+2</sub>,..., z<sub>N+S</sub>}, formed by skipping the first S points of the sequence, is called the **(Approximate) Attractor set of the IFS &lt;G<sub>1</sub>,...,G<sub>k</sub>&gt;** (acting in parallel).  In the right window the OUTPUT SET is labeled the **COMPOSITE ATTRACTOR SET**.
>  

**2. [SET TYPE = ATTRACTOR and PROCESS TYPE = FULL]()**

**This is the same algorithm whether one INPUT FUNCTION or multiple INPUT FUNCTIONS are selected:**

> **I.** Call
>
> -   the selected INPUT FUNCTION by the name F(z)
>
> -   the (complex number) SEED VALUE by the name z<sub>0</sub>
>
> -   the number of POINTS TO PLOT by the name N
>
> -   the number of SKIPS by the name S (this is not relevant for this process type)
>      
>
> **II.** Call the selected INPUT FUNCTIONS by the names G<sub>1</sub>,...,G<sub>k</sub>. Calculate the set A<sub>1</sub>=G<sub>1</sub>({z<sub>0</sub>})
>
> ∪
>
> ...
>
> ∪G<sub>k</sub>({z<sub>0</sub>}).  Then calculate the set A<sub>2</sub>=G<sub>1</sub>(A<sub>1</sub>)
>
> ∪
>
> ...
>
> ∪G<sub>k</sub>(A<sub>1</sub>).  Continue this process until the set A<sub>j</sub>=G<sub>1</sub>(A<sub>j-1</sub>)
>
> ∪
>
> ...
>
> ∪G<sub>k</sub>(A<sub>j-1</sub>) has at least N points. 
> Note that if only one INPUT FUNCTION was selected set, each of the sets A<sub>j</sub> will only have one point.  In this case the program is set to simply terminate with j=N.  If multiple INPUT FUNCTIONS are selected, then the sets A<sub>j</sub> will necessarily grow in size.  Although this is not mathematically true (e.g., if each of the multiple input functions fixes the seed value), the computer will regard the repeated points calculated as distinct points in the set and therefore the size of the sets A<sub>j</sub> will grow.  
>
> The set of points A<sub>j</sub> is called the **(Approximate) Attractor set of the IFS &lt;G<sub>1</sub>,...,G<sub>k</sub>&gt;** (acting in parallel).  In the right window the OUTPUT SET is labeled the **COMPOSITE ATTRACTOR SET**.

 

 

 

 
