/*Update depends on progress */
## Module I Main structure
Not so difficult. The main problem is the process sequence, output parameters' deal&pass and exception handling.
But because the following modules are still coding, this module is unfinished and will be the last one completed. And more bug may involve.
## Module II File Analysis
1. The first core code occurs in the part "Open the specified folder and show it's content". By referring code from CSDN with some change, this part works.
2. The second is selecting, searching and opening the file by "r". In this part, a fatal problem occurred: because of the usage of "do-while" cycle, the first file is skipped mandatorily. It means when put in "1", the function will return the second file. Because the folder only contains two files, this part still needs further testing.
3. The full path will return to the main console after the function. 
## Module III File read and Data loading
1. This part is much more complex than Module II. 
2. The first problem is the read process of the "p line". It contained information about the number of clauses and the units. In other words, these decide the size of the matrix. 
3. The second fatal problem is the memset function invalid randomly. By testing, when the matrix's size reaches a level(at least smaller than two function test file), the memset function may invalid randomly. Like this:

> 0 0 0 0 0 0 0 0<br>
> 62235 0 0 177348 0 0 0 0<br>

etc. 

So in order to avoid this unknown problem, I had to manually initialize memory. Like this:

```
for(i=0;i<clauses;i++)
{
    ... ...
    for(j=0;j<units;j++)
        {
        matrix[i][j]=0;
        }
    ... ...
}
```
The problem solved Inexplicably. Maybe I made some mistake when malloc the memory? Only God knows.
4. This fatal problem occurred with the problem(bug)2. The memory conflicted while writing flag in the matrix. Maybe it came because of the misuse of the pointer to reach the address.
The problem disappeared when using labels to reach the place to write in the flag. So maybe it's necessary to review the knowledge of the double pointer...
---
Now all the modules above have been debugged and secured about their safety, integrity and stability. The next step is the core module - DPLL module. It's sure that more problem will appear... which may take lots of time and patient. Good luck to me.
2019/01/31
---
## Log in 2/1
When it goes to the core module, DPLL module, things go difficult. The biggest problem now is how to start. Today I write the scan single clause function. And... Really troublesome.<br>
I came up with some incomplete steps, in order to avoid forgetting, I'd better write down now.
```
Root;
scan single and save in node until no single clause left;
Assign first unassigned unit as 1;//Temporily
Search this unit and Remove pos clause and neg unit;//Perform a column main sequence traversal here
scan Single until...
```
Wait, how to distinguish REMOVE and DELETE?
An idea is when remove, assign all data in this clause in 255.
And delete, just Assign this unit into 0.
So, let's continue.
```
...
until all the matrix is 255 OR A clause is all 0.
```
---
## Log in 2/2
Today try to analysis the Core part again. Of course, it's difficult.<br>
But some progress seems to happen. Here is the computer-like process of the example sentence.<br>
> ¬1∨2, ¬3∨4, ¬5∨¬6, 6∨¬5∨¬2
- Single clause's operation means assign all the Line 255
- Assignment's operation means to assign the Lines related to the pos unit 255 and assign neg unit 0.

1. Push root into the stack.
2. Pop root and do nothing.//If it's necessary?
3. scan_single failed(no single clause)
4. Create TWO assignment node 1=T/1=F
5. Push 1=F, then push 1=T
6. Pop and operate

7. Scan success 
8. Create A single node 2=T
9. Push, pop and operate//Or, operate directly?

10. Scan failed
11. Create TWO assignment node 3=T/3=F
12. Push 3=F, then push 3=T
13. Pop and operate

14. Scan success
15. Create A single node 4=T
16. Push, pop, operate

17. Scan failed
18. Create TWO assignment node 5=T/5=F
19. Push 5=F, then push 5=T
20. Pop and operate

21. Scan success
22. Create A single node 6=T
23. Push, pop, operate

24. At this time the solution space is full(TTTTF).
25. Check: 00000Line found

26. Pop Assignment Node 5=F
27. Operate
28. All the matrix assigned 255.
29. Return success
30. End

It seems clear when the procession ends. But there are still some problems exist:
- When to scan and find 0000 Line?
- When to scan and find 255 Matrix?
- How to reverse the matrix situation when Another brunch has been loaded? Or save A copy of matrix?
- How to judge the solution space is good enough to return? Especially in this sentence, when 255 matrix appears, the solution space is still incomplete.
Obviously, these questions are hard to solve. But whatever, let's call it today.
## Log in 2/7
It seems that things have some interesting changes. Suggested to use a link list with three-pointers, one to up, two to down. Maybe I need to adjust my data structure design.
<br>
Write two basic functions: to detect if the matrix comes to the end and to operate the matrix. It's clear that the parent pointer should be used in the data structure. And the matrix should be contained in the struct. That's what I get today via the communication.
## Log in 2/14
In these days I thought about the process of DPLL. Today I started the third version of this.
The complete page will be updated once it passes the light test.
## Log in 2/18
The DPLL has finished. Debugging...
## Log in 2/20
It seems the program uses too large space. So maybe I need to change the structure of the structure of the matrix.
I think it should be like this:

0|1|2|...|
|---|---|---|---|
flag|data|data...|

So, the first digit in each row should be used as a flag to show if this clause was removed. It may decrease the This may reduce the number of operations matrix and avoid abusing the memory.
Let's do this!
## Log in 2/25
Finish solving a lot of bugs including Memory access conflict and so on.
Still processing...
## Log in 2/26
Today Improved the program, make sure it takes less time than before, from 50%, even 80%. Though the solution may be not the same, it works.
Tonight try to clear how to translate sodoku to sat.
## Log in 2/28
Finished sudoku yesterday. It seemed complicated but finally made it. But now there are some problems exist. So it still needs a further fix before writing the report.
Details will update in SUDOKU page.