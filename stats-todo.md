**Statistics estimation for*:*

* [ ] Table scan (TableScanNode)
* Projection (ProjectNode)
  * Skeleton for pluggin in calculators for scalar expressions
  * Stats for scalar expression
    * symbol alias
    * constant
    * numeric arithmetic
      * plus
      * minus
      * divide
      * multiply
      * negation
    * cast T1 -> T2
      * define supported casts and implemnt
  * coalesce
* Values (ValuesNode)
* Filter (FilterNode)
  * Skeleton for filtering stats based on boolean expression
    * symbol = constant
    * symbol <> constant
    * symbol {<,>,<=,>=} constant
    * symbol between constant and constant
    * symbol in (V, W, Z)
    * symbol is null
    * symbol is not null
    * symbol like constant pattern
    * symbol1 = symbol2
    * false
    * true
    * null
    * symbol1 <> symbol2
    * symbol1 < symbol2
    * expr1 AND expr2 
    * expr1 OR expr2
    * NOT expr
* Windowing function (WindowNode)
* Windowing function row number (RowNumberNode)
* TopNRowNumberNode
* Limit (LimitNode)
* (DistinctLimitNode)
* Limit with ordering (TopNNode)
* Order By (SortNode)
* Read from remote source (RemoteSourceNode)
* Join (JoinNode)
  * Cross
  * Inner
  * Right
  * Left
  * Full
  * Outer
  * Anti
* Semi Join 
* Index Join
* Build Index 
* Unnest 
* ExchangeNode
* Union 
* Intersect 
* EnforceSingleRowNode
* GroupIdNode
* ApplyNode
* AssignUniqueId

General tasks:
* NDV trimming while traversing the plan
* Add NDV checking support to StatisticsAssertion
