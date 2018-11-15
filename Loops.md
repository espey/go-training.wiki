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