# Core functions explanation

## Data Destructure

```C++
typedef struct cnfdata
{
	int units;
	int clauses;
	int** matrix;
	int focus_unit;//start at 0,non-0 style
	int* solutions;//start at all 0
}cnf;

```

- units: To save the number of the units

- clauses: To save the number of clauses;

- focus units: To store the current operating unit. Start with 0.

- solutions: To record current solutions. Start with 00000.

- matrix:

   	1. The first column is the flag digit, to show if this clause has been REMOVED.
    2. And the followings are the digits relate to the units. 1=TRUE,-1=FALSE,0=UNEXIST.
    3. So the size of the matrix is clauses*(units+1)

- So the assignment program is the non-0 style

  

## Non-recursive implementation of DPLL

---
After multiple reconstructions, a solution close to the optimal solution is obtained.
I will explain by a picture with Some entries.
![Process.png](https://s2.ax1x.com/2019/02/25/kIlt41.png)

1. In order to free when backtracking. P.S. Incoming pointer is not allowed to free. Copy and redirect to operate and free. P.P.S. The incoming struct is destroyed when finishing this function and can't be released for no reason. So THIS struct has to copy to reuse in revise part.

2. Operation Process: 

   1.  Scan the focused column;
       	2.  If equal to the single clause's unit's value,  operate REMOVE process.
       	3.  If the opposite, operate DELETE process.
       	4.  If 0, skip.

   - REMOVE: Assign the flag digit as 1(REMOVED)
   - DELETE: Assign the focus unit's digit  0

3. How to select the focus unit?

   1. In normal mode, just simply select the first unassigned unit.
   2. In revise mode, Count the units with the most POSITIVE unit counts, and select the most one. 

4. See 2.2

   - What needs to be mentioned is, here I plan to prepare for the negative node and push to the stack, and assign and operate the positive node.

5. The judgement stage will output 3 values:

   1. If all flag digit is 1, which means all the clauses have been removed. It means the matrix has been solved. In this stage, polish the solution(assign the rest of the 0 in the solution area as1(default)), calculate the time cost, check and output the related information.
   2. If any clause doesn't have a unit(NOT removed BUT deleted), it means this matrix can't be satisfied under this solution. And now it's the time to operate BACKTRACK. If the stack is empty, it means backtrack is unavailable, so just output no solution(Of course, maybe it just because of some technical and logical mistakes). If the stack is available, operate the following actions.
   3. Otherwise, it means that the matrix does not trigger any throw conditions. Just keep cycling.

6. Reset track flag in order to prevent logical disorder caused by flag disorder.

7. In this stage, we need to receive the nodes thrown from the stack, which means we need to focus on this node - inevitably, the memory pointed to by the original node will be released and the pointer will be redirected. This is  Why do you need to copy a matrix before? Because the storage space pointed to by the pointer passed in as a parameter cannot be released or re-malloced.

And if you are still not clear about the matrix in the data structure or the other items, here is a hand-drawn picture may help.

![data structure.png](https://s2.ax1x.com/2019/02/28/k7LOxK.png)

And the next is the sudoku part.