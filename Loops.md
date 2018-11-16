* There is no concept of a while loop in go
* You create a loop with the following structure: the word for and then you initialize a variable, then you will have a condition and then you will have a post
  * Initialize
    * Initialize a variable (i := 0)
  * Condition
    * When i is less then or equal to 100
  * Post 
    * You are going to add 1 to i
      * ++ operator will increment the variable by one

Nested Loops
* Outer loop will run as many times as you want and then you will add a loop within the loop.
    * Outer loop can run 10 times
        * It will run one time
            * Inner loop will run 5 times
        * Loop will run 2 times
            * Inner loop will run 5 times
        * etc. etc.

* For Loops (https://golang.org/ref/spec#For_statements)
    * Repeated execution of a block.
    * For is a keyword and is reserved
    * For statement with a single condition:
        * A for statement specifies the repeated execution as long as the boolean condition evaluates too true.
    * For statement with a for clause
        * A for statement with a ForClause is controlled by condition. It may specify an init and a post statement such as an assignment, an increment or decrement statement.
            * Init; condition; post
                * Init is executed once before evaluating the condition
                * Post is executed after each execution of the block (and only if the block was executed).