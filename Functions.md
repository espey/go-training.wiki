Functions
* The basis of functions is modularity, it is all about being modular. Functions will take code and break it up into chunks, pacakges do a similar thing, exmaple the crypto package). When code is organized in chunks, it is easier to read and figure out the flow of things.
* Functions start with the word func (a Go keyword) and it can contain a receiver, an identifier and a returns. It then has the code that it will run. Functions do not need to have receivers, identifiers or returns.
* When you call a function — you can specify what arguments you pass into it. When you define a function ou create paramaters.
  * Know the difference between parameters and arguments — we define func with parameters (if any) and we call our func and pass in arguments (if any).
* Basic function format: func (r receiver — this is optional) identifier(parameters(s)) (return(s)) {code}
* Variadic parameter — When you create a function which takes an unlimited number of arguments. It uses the lexical element operator (…T) to signify the variadic parameter (the T represents some type)
* If a function is variadic with final parameter p of type …T then within the function, the type of p is equivalent to type []T — you must pass in the variadic parameter as the last parameter when you use them.