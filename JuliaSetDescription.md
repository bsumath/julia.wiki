**JULIA SETS OF FUNCTIONS AND SEMIGROUPS**

In this page we describe the methods used to create the OUTPUT SETS when

-   SET TYPE = JULIA and PROCESS TYPE = RANDOM
-   SET TYPE = JULIA and PROCESS TYPE = FULL

**1. SET TYPE = JULIA and PROCESS TYPE = RANDOM**

**A1. Single Function Iteration Algorithm (when only one INPUT FUNCTION is selected):**

**I.** Call

-   the selected INPUT FUNCTION by the name F(z)

-   the (complex number) SEED VALUE by the name z<sub>0</sub>

-   the number of POINTS TO PLOT by the name N

-   the number of SKIPS by the name S
     

**II.** Find a complex number z<sub>1</sub> such that F(z<sub>1</sub>)=z<sub>0</sub> (this involves finding an inverse image under the map F(z) - if more than one inverse image exists, then one of these is randomly chosen to be z<sub>1</sub>). Then, likewise find z<sub>2</sub> such that F(z<sub>2</sub>)=z<sub>1</sub>. Iterate this process N+S times to get a sequence of complex numbers z<sub>0</sub>, z<sub>1</sub>,..., z<sub>N+S</sub> such that F(z<sub>n</sub>)=z<sub>n-1</sub>.
**III.** The set of points {z<sub>S+1</sub>, z<sub>S+2</sub>,..., z<sub>N+S</sub>}, formed by skipping the first S points of the sequence, is called the **(Approximate) Julia set of F(z)**.  It is this set which is created as an OUTPUT SET and labeled with the map which generated it.  For N and S large we get better approximations to the actual Julia set of F(z).
 

**B1. Multiple Function (Semigroup) Algorithm (when multiple INPUT FUNCTIONS are selected):**

We follow the above algorithm **A1**, but with a slight change.  Call the selected INPUT FUNCTIONS by the names G<sub>1</sub>,..., G<sub>k</sub> and change item II above as follows. Starting with z<sub>0</sub> we randomly choose a map F<sub>1</sub> from G<sub>0</sub>, ..., G<sub>k</sub> and then calculate z<sub>1</sub> such that F<sub>1</sub>(z<sub>1</sub>)=z<sub>0</sub>.  Then randomly choose a map F<sub>2</sub> from G<sub>1</sub>, ..., G<sub>k</sub> and then calculate z<sub>2</sub> such that F<sub>2</sub>(z<sub>2</sub>)=z<sub>1</sub> . Iterate this process N+S times to get a sequence of complex numbers z<sub>0</sub>, z<sub>1</sub>, ..., z<sub>N+S</sub>.  The set of points {z<sub>S+1</sub>, z<sub>S+2</sub>,..., z<sub>N+S</sub>}, formed by skipping the first S points of the sequence, is called the **(Approximate) Julia set of the semigroup &lt;G<sub>1</sub>,...,G<sub>k</sub>&gt;** (acting in parallel).  In the right window the OUTPUT SET is labeled the **COMPOSITE JULIA SET**.

Note:  When multiple INPUT FUNCTIONS are selected, in addition to the COMPOSITE JULIA SET generated using algorithm B1, an OUTPUT SET will be automatically generated for each INPUT FUNCTION using algorithm A1.

**2. SET TYPE = JULIA and PROCESS TYPE = FULL**

**A2. Single Function Iteration Algorithm (when only one INPUT FUNCTION is selected):**

**I.** Call

-   the selected INPUT FUNCTION by the name F(z)

-   the (complex number) SEED VALUE by the name z<sub>0</sub>

-   the number of POINTS TO PLOT by the name N

-   the number of SKIPS by the name S (this is not relevant for this process type)
     

**II.** Find F<sup>-1</sup>({z<sub>0</sub>}), the set of **ALL** complex numbers w such that F(w)=z<sub>0</sub> (this involves finding an inverse image under the map F(z)). Then find F<sup>-2</sup>({z<sub>0</sub>}) = F<sup>-1</sup>(F<sup>-1</sup>({z<sub>0</sub>})), the set of **ALL** complex numbers w such that F<sup>2</sup>(w)=z<sub>0</sub>. Continue this process until the set
F<sup>-j</sup>({z<sub>0</sub>}) = F<sup>-1</sup>(...(F<sup>-1</sup>({z<sub>0</sub>}))) has at least N points. 

Note that if F(z) has degree 1, then all sets of the form F<sup>-j</sup>({z<sub>0</sub>}) will have only one point.  In this case the program is set to simply terminate with j=N.
**III.** The set of points F<sup>-j</sup>({z<sub>0</sub>}) is called the **(Approximate) Julia set of F(z)**.  It is this set which is created as an OUTPUT SET and labeled with the map which generated it.  For N large we get better approximations to the actual Julia set of F(z).
 

**B2. Multiple Function (Semigroup) Algorithm (when multiple INPUT FUNCTIONS are selected):**

We follow the above algorithm **A2**, but with a slight change.  Call the selected INPUT FUNCTIONS by the names G<sub>1</sub>,..., G<sub>k</sub> and change item II above as follows. Calculate the set J<sub>1</sub>=G<sub>1</sub><sup>-1</sup>({z<sub>0</sub>})
∪
...
∪G<sub>k</sub><sup>-1</sup>({z<sub>0</sub>}).  Then calculate the set J<sub>2</sub>=G<sub>1</sub><sup>-1</sup>({J<sub>1</sub>})
∪
...
∪G<sub>k</sub><sup>-1</sup>({J<sub>1</sub>}).  Continue this process until the set J<sub>j</sub>=G<sub>1</sub><sup>-1</sup>({J<sub>j-1</sub>})
∪
...
∪G<sub>k</sub><sup>-1</sup>({J<sub>j-1</sub>}) has at least N points. 
If multiple INPUT FUNCTIONS are selected, then the sets J<sub>j</sub> will necessarily grow in size.  Although this is not mathematically true (e.g., if each of the multiple input functions is of degree one and fixes the seed value), the computer will regard the repeated points calculated as distinct points in the set and therefore the size of the sets J<sub>j</sub> will grow.  

The set of points J<sub>j</sub> is called the **(Approximate) Julia set of the semigroup &lt;G<sub>1</sub>,...,G<sub>k</sub>&gt;** (acting in parallel).  In the right window the OUTPUT SET is labeled the **COMPOSITE JULIA SET**.

Note:  When multiple INPUT FUNCTIONS are selected, in addition to the COMPOSITE JULIA SET generated using algorithm B2, an OUTPUT SET will be automatically generated for each INPUT FUNCTION using algorithm A2.

 

 

 

 
