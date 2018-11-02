* Packages
    * We are going to use packages within our program instead of folders. Packages put similar code together, group similar code together.
    * First time looking at a package, the index is helpful — fmt.Println — these has arguments and what the function returns. You can have multiple returns
        * Println returns the number of bytes written and any write error encountered.
        * Func Println(a …interface{}) (n int, err error)
            * (a ..interface{})
                * Means that it takes a variadic parameter
                    * The “..<some type>” is how we signify a variadic parameter
                    * Type “interface{}” = empty interface. Every value is also of type interface{}
                * Parameter interface{} means give me as many args of any type that you’d like
            * (N int, err error)
                * N = the number of bytes written
                * Err = the error code
                    * You can add these to code to return their value as well
                    * You can also throw away a return by using an “_” underscore character.
                * You cannot have unused variables in your code. This is considered code pollution and the compiler will not allow it.
            * This is the notation in go when using a package
                * <package>.Identifier
                    * EX: fmt.Println()
                        * From package fmt I am using the Println func”
    * Help organize our code. Packages contain code that is already written to be used. You call packages within the import 2 the top of your file.
