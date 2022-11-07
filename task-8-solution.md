Used solutions table:

person | KWIC | Queens
-- | -- | --
Zhurbey Sergey | 2. Main/Subroutine with stepwise refinement | 4. Implicit invocation (event-driven)
Sesegma Tsydypova | 3. Pipes & Filters | 1. ADT
Mahmoud | 1. ADT | 2. Main/Subroutine with stepwise refinement



1) _in which case it is easier to change the implementation algorithm in each of the modules?_  
_ADT_ and _Implicit invocation_, as there are interfaces that incapsulate methods which can be easily changed

2) _In which solution it is easier (= seemingly less effort) to change data representation?_  
It's hard to see correlation between this criteria and chosen approach, but it's rather _ADT_ as it has well formed classes

3) _In which solution it is easier to add additional functions to the modules?_  
_Stepwise refinment_, as we don't need to manage complicated structures and just add new functions and change interfaces of existing ones

4) _which solution is seemingly more performant?_  
**task 1**:  
We consider that n is the number of chars in a string and m is the size of the index(context around the keyword). In this case solutions complexities are:  
Zhurbey Sergey: O(n\*m)  
Sesegma Tsydypova: O(n\*m + n\*logn)  
**task 2**:  
Zhurbey Sergey: Exponential - algorithm finds all solutions for given n  
Sesegma Tsydypova: O(n) - algorithm finds exactly one solution for given n  

5) _If you are asked to implement a similar program, which of the solutions would you reuse?_  
**task 1**: In this task it's easier to use _stepwise refinment_ method to distinguish atomic functions as there are no complex data structures. Another good option is _ADT_  
**task 2**: For this task good options are _Pipes & Filters_ and _Implicit Invocation_ as algorithms are more complex and these aproaches fix the interfaces between different modules

