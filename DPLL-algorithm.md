> DPLL（Davis-Putnam-Logemann-Loveland）算法是一種完全基於回溯的算法，用於求解連接公式（CNF）中命題邏輯的布爾可滿足性問題;也就是說，解決CNF-SAT問題。
> <br>
> 1962年，Martin Davis，Hilary Putnam，George Logiman和Dona Lovland提出了早期Davis-Putnan算法的改進。 Davis-Putnan算法是戴維斯和普特南於1960年開發的算法。
> <br>
> DPLL是一個高效的程序，40多年來一直是最有效的SAT解決方案，也是許多一階邏輯自動定理證明的基礎。
> <br>
Cite by Wiki Pedia:[wiki pedia](https://zh.wikipedia.org/wiki/DPLL%E7%AE%97%E6%B3%95)
---
## How does it work?
1. If there is a clause only contains one bool unit **a**, just assign _a=1_ and delete all the clause have **a**. (If the clause only contains **!a**, assign a=0 and delete all the clause have **!a**)
and- how to deal with **!a** or an in this rule?<br>
The answer is clear-just **delete this unit** as the opposite must be false. (It seems still works in the following)
The sentence after this operation is equal to the previous one.
2. Chose a unit L and-
    1. Assign L=true, _**delete all the !L unit and the clause contains L**_(it remains question) and operate the first rule and the second one.
    2. Assign L=false, do ...
3. Operate the rule of 1 or 2, until...<br>
    1. If only an empty clause left because of the delete action about the false unit, it proves this solution is unable to establish. Delete this step's solution and backward to the upper layer of judgement.
    2. If there is no clause left in this sentence because all the clauses have true value in this solution and been deleted, this solution is correct.
---
For example:<br>
For a sentence, use DPLL to solve:<br>
> ¬1∨2, ¬3∨4, ¬5∨¬6, 6∨¬5∨¬2
<br>
The following is the processing flow:<br>

![The process](https://s2.ax1x.com/2019/01/26/kn7zsU.png)
<br>
And more intuitive, the process can be shown as a search tree:<br>

![Search Tree](https://s2.ax1x.com/2019/01/26/knHJQf.png)

It's clear to see the search tree is an ordinary binary tree.
(Remove single clause: Single child; Assign and delete units: double children) 
All the process to solve the question is a Traversing process. 
And as they require a non-recursive algorithm to solve (why do they say so? ), it's necessary to clarify what is **backtracking**<br>
---
## BACKTRACKING
> 對於某些計算問題而言，回溯法是一種可以找出所有（或一部分）解的一般性算法，尤其適用於約束滿足問題（在解決約束滿足問題時，我們逐步構造更多的候選解，並且在確定某一部分候選解不可能補全成正確解之後放棄繼續搜索這個部分候選解本身及其可以拓展出的子候選解，轉而測試其他的部分候選解）。
> 在經典的教科書中，八皇后問題展示了回溯法的用例。 （八皇后問題是在標準國際象棋棋盤中尋找八個皇后的所有分佈，使得沒有一個皇后能攻擊到另外一個。）
> 回溯法採用試錯的思想，它嘗試分步的去解決一個問題。在分步解決問題的過程中，當它通過嘗試發現現有的分步答案不能得到有效的正確的解答的時候，它將取消上一步甚至是上幾步的計算，再通過其它的可能的分步解答再次嘗試尋找問題的答案。回溯法通常用最簡單的遞歸方法來實現，在反復重复上述的步驟後可能出現兩種情況：
> 找到一個可能存在的正確的答案
> 在嘗試了所有可能的分步方法後宣告該問題沒有答案
> Citied from Wiki pedia[Wiki site](https://zh.wikipedia.org/wiki/%E5%9B%9E%E6%BA%AF%E6%B3%95)
---
And because search tree in this question is a binary tree, the algorithm destructures of non-recursive backtracking is the following:
1. create a stack bigger than the number of the clause.
2. Push the root into the stack.
3. Pop the root and visit(operate).
4. Push the **right** and the **left** node in order(if do have) 
5. Pop the top of the stack and visit(operate)
6. Loop 4 and 5 until there is no child (leaf node)
7. Pop the top of the stack and visit(operate)
8. Loop...
9. Until stack is empty

And the process can exit in any leaf node, so a stack clean function should be written.
---
## Appendix

There is an interesting blog seems to provide a new view, maybe it can be a reference.
[http://ycchenpub.blogspot.com/2008/10/dpll.html](http://ycchenpub.blogspot.com/2008/10/dpll.html)
---
## Reference
[数据结构与算法（一）：二叉树的非递归遍历](https://zhuanlan.zhihu.com/p/34520483)<br>
[递归转非递归的思路和例子](http://blog.51cto.com/cnn237111/1241956)

