* Boolean Type
    * Boolean can be either true or false
    * Booleans play an important role in programming, we can have an expression and evaluate it to true or false and then make a decision based off of the condition. They feed into conditional logic and switch statements, and if statements and control flow: sequential, conditional and iterative.
    * We can compare things and get a boolean as a return.
        * We can use operators to do comparison
            * ==, <, >, <=, etc
                * Double equal sign is for equality comparison
                * Single equal sign is for assignment
                    * But, both are considered operators

* Numeric Types
    * Integers and Floating Point numbers
        * Integers do not have decimals, floating point decimals do. Integers are whole numbers. Floating point numbers are known as real numbers.
    * If you need to specify precision of bits, you can use very precise types of data points. But in general, you can use int and float64.
    * Any number you use in go is a literal number, or a constant.
    * You cannot declare a variable as an int and then assign it a floating number.
    * There are uints and just ints
        * Ints can go from negative to positive
        * Ints can only be positive numbers.
            * 8 bits we can only assign numbers from 0 to 255 for uint and -128 to 127 for int
        * Int is either 32 or 64 bits, they are implementation specific sizes. When you compile the program to run on a processor it will optimize how to use int for the processor you are using
    * All numeric types are distinct except
        * Byte which is an alias for uint8
        * Rune which is an alias for int32

* String
    * You can create strings with double quotes or with backticks
    * A string value is a sequence of bytes, a slice of bytes. 
        * A byte is a type, so you can use conversion to convert the string to a slice of byte
    * A utf-8 code point is 1 to 4 bytes and corresponds to characters. Characters can be represented by the same code points. Code points are represented in hex (base 16).
        * Each code point is referred to as a rune, an alias for int32
    * String made of slice of bytes and we can print out the slice of bytes. 