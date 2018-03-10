Incidents have been reported to last close to 10 minutes each. For each of those criminal incidents, they have the following precise data: 
* The exact location where the crime did occur
* A good approximation of the time when it happened; perhaps within ±5 minutes of the real-time

Sergeant Espargata,has contacted all the different telephone companies whose wireless services cover at least one of those areas. She has requested for each company to provide the list of all mobile devices (telephone numbers) that their systems have detected to be in the areas surrounding those locations where the crimes occurred within a small time interval (not longer than 15 minutes) containing the moment of the particular crime. Sergeant Espargata’s approach is to explore all that data to determine all those numbers that are common to all crime scenes.

An agreement has been made for the names of those companies be kept confidential. Hence, they have identified n companies, and each is given a different pseudonim C0, C1, ... , Cn-1. The crime events are similarly identified as E0, E1, ... , Em-1; where m is the number of crimes under this investigation. Each company is requested to provided m files, hence producing, among all of them, a total of nxm files. Files shall be named in a way that the company generating it, as well as the crime event that it corresponds to, can be extracted from that name. In particular, the file named F_i_j.txt (we shall use Fij for short in the discussion that follows) contains all the telephone numbers that company Ci has generated for the crime event Ej, for 0 ≤ i < n  and 0 ≤ j < m. Some of those files may be empty files because a particular company may not offer coverage on a particular crime location; but it is known that, for any target location, at least one of the companies has full coverage in the area. Those that are not empty contain all the phone numbers that their systems have registered as being in the surrounding area of a particular crime location, in a radius of 1 mile, and at a time that falls within ±12hour from the time when the particular incident occurred.

The problem at hand is a problem of finding unions and intersections of sets. 

The solutions suggested by P1 and P2, are both based on the following scheme or general algorithm to construct the final set T: 

`T --> T0`
`for j in 1, ..., m-1 do`
     `for (each x in T) do`
           `if (x not in j)remove x from T`
`return T`

The solutions by P3 and P4 are based on the following idea: 
Count the number of occurrences of each element in the multiset T0+T1+... + Tm-1. Those elements whose count (frequency) is equal to m are the elements of T.

The differences between the two solutions by P3 and P4 is in the way in which the elements in the multiset are counted. 

**To choose the one that gives the best performance in terms of execution time: the one that executes faster. **

Implement a Java application that includes the following: 
1. An implementation of each of the four strategies to solve the problem. Those implementations will be part of the same Eclipse project and they all share whatever code is possible to share without altering the essential features of each proposed solution. 
2. An implementation of an experimentation framework which allows to empirically test each of the four solutions and get execution time data that will eventually be used to decide which of the four is a faster solution. This will be also part of the same Eclipse project. 



