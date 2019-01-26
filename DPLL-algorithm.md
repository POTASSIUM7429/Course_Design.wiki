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

