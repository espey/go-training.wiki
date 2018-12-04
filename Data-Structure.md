Data structures allow us to group different values together. The values can be of the same type or of a different type (struct). 
* Arrays
    * An array is a building block of Go
    * Arrays are zero based indexed
    * You can get the length of arrays using the len function
        * We don’t really use arrays in Go
            * Arrays are useful when planning the detailed layout of memory but are primarily a building block of slices. In go we don’t really use arrays, we use slices instead. Go is about ease of programming so  make it easy and slices make things easier.
            * Array is numbered sequence of elements of a single type. The number of elements is the length and the length is part of the type. So if the length changes so does the type. Arrays are a building block and we will use slices mainly within our code.