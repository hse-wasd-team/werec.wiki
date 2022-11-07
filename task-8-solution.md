<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Used solutions table:

person | KWIC | Queens
-- | -- | --
Zhurbey Sergey | 2. Main/Subroutine with stepwise refinement | 4. Implicit invocation (event-driven)
Sesegma Tsydypova | 3. Pipes & Filters | 1. ADT
Mahmoud | 1. ADT | 2. Main/Subroutine with stepwise refinement



1) _in which case it is easier to change the implementation algorithm in each of the modules?_
_ADT_ and _Implicit invocation_, as there are interfaces that incapsulates method which can be easily changed

2) _In which solution it is easier (= seemingly less effort) to change data representation?_  
_ADT_, since implementation is hidden from execution point

3) _In which solution it is easier to add additional functions to the modules?_  
_Stepwise refinment_, as we don't need to manage complicated structures and just add new functions and change interfaces of existing ones

4) _which solution is seemingly more performant?_  
**task 1**:  
We consider that n is the number of chars in a string and m is the size of the index(context around the keyword). In this case solutions complexities are:  
Zhurbey: O(n*m)  
Sesegma: O(n*m + n\*logn)  

**task 2**:  
Zhurbey: Exponential - algorithms finds all solutions for given n  
Sesegma: O(n) - algorithm finds exactly one solution for given n  

5) _If you are asked to implement a similar program, which of the solutions would you reuse?_  
**task 1**: In this task it's easier to use _stepwise refinment_ method to distinguish atomic functions and there are no complex data structures. Another good option is _ADT_  
**task 2**: For this task good options are _Pipes & Filters_ and _Implicit Invocation_ as algorithms are more complex and these aproaches fix the interfaces between different modules

