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
2. The first problem is the read process of the "p line". It contained the information about the number of clauses and the units. In other words, these decide the size of the matrix. 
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
The rest of them will be written tomorrow.<br>
2/1
---
## Log in 2/2

