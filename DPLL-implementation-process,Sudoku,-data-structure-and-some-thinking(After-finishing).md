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

- So the assignment program is non-0 style

  

## Non-recursive implementation of DPLL

---
After multiple reconstructions, a solution close to the optimal solution is obtained.
I will explain by a picture with Some entries.
![Process.png](https://s2.ax1x.com/2019/02/25/kIlt41.png)

1. In order to free when backtracking. P.S. Incoming pointer is not allowed to free. Copy and redirect to operate and free. P.P.S. The incoming struct is destroyed when finishing this function and can't be released for no reason. So THIS struct has to copy to reuse in revise part.

2. Operation Process: 

   1.  Scan the focused column;
   2.  If equal to a single clause's unit's value,  operate REMOVE process.
   3.  If the opposite, operate DELETE process.
   4.  If 0, skip.

   - REMOVE: Assign the flag digit as 1(REMOVED)
   - DELETE: Assign the focus unit's digit  0

3. How to select the focus unit?

   1. In normal mode, just simply select the first unassigned unit.
   2. In revise mode, Count the units with the most POSITIVE unit counts, and select the most one. 

4. See 2.2

   - What needs to be mentioned is, here I plan to prepare for the negative node and push to the stack and assign and operate the positive node.

5. The judgement stage will output 3 values:

   1. If all flag digit is 1, which means all the clauses have been removed. It means the matrix has been solved. In this stage, polish the solution(assign the rest of the 0 in the solution area as1(default)), calculate the time cost, check and output the related information.
   2. If any clause doesn't have a unit(NOT removed BUT deleted), it means this matrix can't be satisfied under this solution. And now it's the time to operate BACKTRACK. If the stack is empty, it means backtrack is unavailable, so just output no solution(Of course, maybe it just because of some technical and logical mistakes). If the stack is available, operate the following actions.
   3. Otherwise, it means that the matrix does not trigger any throw conditions. Just keep cycling.

6. Reset track flag in order to prevent logical disorder caused by flag disorder.

7. In this stage, we need to receive the nodes thrown from the stack, which means we need to focus on this node - inevitably, the memory pointed to by the original node will be released and the pointer will be redirected. This is  Why do you need to copy a matrix before? Because the storage space pointed to by the pointer passed in as a parameter cannot be released or re-malloced.

And if you are still not clear about the matrix in the data structure or the other items, here is a hand-drawn picture may help.

![data structure.png](https://s2.ax1x.com/2019/02/28/k7LOxK.png)

And the next is the sudoku part.

## SUDOKU

---

Before stating that, I have to admit that I made the wrong spelling when I coded this part at the first time. Soduku, what's this?

### Rules of  the Sudoku

As everyone knows, Sudoku has the following rules:(cited from this website:https://www.kristanix.com/sudokuepic/sudoku-rules.php)

> The goal of Sudoku is simple: **fill in the numbers 1-9 exactly once in every row, column, and 3x3 region**.

So we make use of this rule to generate available sudoku.

### The generating of the Sudoku

Simply, Just use random number and check function to generate available sudoku.

1. Select a number to fill in the cell, simply, re-selecting another one after finishing filling one number completely.
2. Use rand() and srand() to set a random number to locate.
3. Attempt to fill; if failed (judged by check function), reuse rand() to generate another location.
4. Until all the cells have been filled.

Note: Because the seed of the function rand() is the time between 1,1,1970, Accurate to second. So the seed can't change in a second. So I add a payload which adds by the times the random function operated.

### Digging holes

Because the only solution is not required, We can simplify the process on a large scale. Just digging holes randomly, if one cell has been dug, just re-select another one. The payload Strategy is still the same.

### Sudoku 2 CNF

#### What's each unit means?

For convenience, define the following arguments:

1. A total of 1000 units(0-999);

2. ONLY use 111-999 unit;

3. The position of the first two representative units in Sudoku: The first one is the Row and the second is the second.

4. And the third one stands for the value-if the cell in Sudoku assign the value ,this cell is 1,and others are -1.<br>Just Like this:

   | NO.     | i     | j        | k          |
   | ------- | ----- | -------- | ---------- |
   | MEANING | i row | j column | value is k |

   > Attention: location in Sudoku is 0-style,and the unit is non-0 style. Maybe it will save about 100 space if the unit uses 0-style?

#### How to arrange these units?

Here is the core part. How should we allocate clauses?

1. Allocate KNOWN CELL: if any cell is known after digging, allocate a single clause and Specify a value.

   e.g.	If the cell (0,0) is known as 1,  the corresponding clause should be 111 0(0 is the end sign from the rule of the cnf data)

2. After allocating known cell, we have to secure those unknown cells **HAVE** a value **EACH**. So allocate a clause contains 9 related positive units is necessary.

   e.g.	For cell (2,3), it should be 341,342,343,344,345,346,347,348,349,0

   **Attention!**  location in Sudoku is 0-style, and the unit is non-0 style.

3. We also need to prove each unknown cell has **ONLY** one value. So here it is:

   e.g.	For cell (2,3),it should be the following:

   ```
   -341 -342 0
   -341 -343 0
   ...
   -341 -349 0
   -342 -343 0//To avoid repetition
   ...
   -342 -349 0
   ...
   ...
   -348 -349 0
   ```

4. Now is the Row Rule. We need to keep each row has **ONE** and **ONLY** one each number.

   e.g.	For Row 3(Number: 2), it should be:

   ```
   -211 -221 0
   -212 -222 0
   ...
   -219 -229 0
   -211 -231 0
   ...
   -219 -239 0
   ...
   ...
   -219 -299 0
   ...
   ...
   ...
   -289 -299 0
   ```

5. The column should be the same.

6. Finally is the Region. It seems more complex. But you have to know its centre. Here is an example.

   e.g.	For Region1(0,0 to 2,2), it goes like this:

   ```
   -111 -121 0
   ...
   -119 -129 0
   ...
   -119 -339 0
   ...
   ...
   -329 -339 0
   ```

   > It's clear that there are some repeated clauses. For sure it should be removed to save space and time. However,  there are some bugs occurred for no reason. To save time, finally, I abandoned fixing it.

   Finally, we finishing translating dig matrix to the standard cnf data structure.

   #### The following

   After loading data into the struct, just throw it to the DPLL module to solve. Normally it may take about 3mins to solve, and the revised algorithm seems can save half of it. Don't be nervous, it must have a solution-unless your algorithm is wrong.

   And ... what? When the solution appears, just use the rule mentioned before to translate it into the visible square. It is much easier than the parts before.

   

   

