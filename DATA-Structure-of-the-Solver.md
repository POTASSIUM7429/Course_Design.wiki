Taking into account specific requirements, there are 2 structures available for the solver. Here is two solutions' description.
### Necessary Operation
* Create chart
* Destroy chart
* Create clause
* Remove clause
* Search and remove the unit
* Detect if the chart&clause empty

---
### Chain structure
Since the number of arguments and the number of clauses in each CNF formula may be different, the length of clauses in the same instance may also be different. A basic processing method is that the clauses are represented as a linked list composed of words, and the entire formula is subordinated. a linked list of sentences.
![Chain structure](https://s2.ax1x.com/2019/01/27/kuswQI.png)
---
### Matrix(√)
- Use a matrix to store CNF document.
- Size: (Number of clauses)*(Number of the unit)
- Identification Solution: -1=false 0=not exist 1=true
- Root pointer points to the Matrix[0][0]

