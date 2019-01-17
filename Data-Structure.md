Data structures allow us to group different values together. The values can be of the same type or of a different type (struct). 
* Arrays
    * An array is a building block of Go
    * Arrays are zero based indexed
    * You can get the length of arrays using the len function
        * We don’t really use arrays in Go
            * Arrays are useful when planning the detailed layout of memory but are primarily a building block of slices. In go we don’t really use arrays, we use slices instead. Go is about ease of programming so  make it easy and slices make things easier.
            * Array is numbered sequence of elements of a single type. The number of elements is the length and the length is part of the type. So if the length changes so does the type. Arrays are a building block and we will use slices mainly within our code.


* Maps are key value store
    * Allow you to store some value based on a key, they allow super fast lookup
        * store phone numbers
            * key = first name, value = phone number
    * They are an unordered list
    * If you enter a key and there is no value stored for it, it will print out 0 value — this is problematic if you are programming, and you are writing a function with a key, you may think that the value for that key is indeed 0 — but this could be false, as the key could just not exist. 
        * there is a way to check for that, you can ask for if the value exists in the map (the identifier to check for this value is called the comma ok idiom).
    * map[string]int{} = the entire type
        * string is the key (goes between the braces)
        * int is the value
            * The entire thing including the stuff in the {} is the composite literal

* Struct — aggregates together values of different types (a composite data structure). A data structure (struct) which allows composition of values of different types. Aggregate data type.
    * looks like an object, or a class — you create something and then create instances of it. A good approximation for an object or a class. You are creating a value of type.
        * Example - the value of type person would be assigned to p1 and p2 in struct.go example program
    * Allow you to aggregate values of different types
    * Structs can be called composite data types, aggregate data types, or complex data types
