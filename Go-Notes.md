* Go is a programming language created by Google
    * Rob Pike
    * Kim Thompson
    * Robert Gressemer
        * Helped create the C programming language, Unix operating system, and UTF-8 (worlds most common coding scheme)
* Programming languages were not meeting Google’s needs so they wanted to create a new language.
    * It is the fastest growing language to know, and also the highest paying language to know.
* WHY? In 2005 and 2006, dual core processors became available to consumers. Before that, every programming language was built for a single core. But Go was created to use multiple cores, natively. Go does parallel computing and concurrency design.
    * No programming languages could take advantage of the multiple cores.
        * C, C++, Java were the main languages that production software was written in
    * 2009 the language became open source
    * 2012 the language was released version 1.0 (stable)
* Concurrency and parallelism lead to three goals:
    * Efficient compilation
        * Taking code from programming language into binary
    * Efficient execution
        * Really fast/performant
    * Ease of programming
            * Language should provide first-class support for some sort of concurrency or parallelism. Resource management would be tractable in a concurrent program, garbage collection and safe automatic memory management would be required.
* Go is good for:
    * Web services at scale
        * google is rewriting a lot of their infra with go (youtube is all go!)
    * Good for networking
        * http, tcp, udp
    * concurrency/parallelism
        * Taking advantage of multiple cores
    * Systems
    * automation, command-line tools
    * Crypto
    * Image processing
* Guiding principles of design
    * Java and C++ were the most common languages for writing servers, they require a lot of bookkeeping and repetition.
        * Some people moved toward more dynamic languages like Python, at the cost of efficiency and type safety.
    * Go tries to reduce the amount of typing in both senses of the word. Reduce clutter and complexity.
        * Everything is declared once.
        * Initialization is expressive, automatic and easy to use
        * Syntax is clean and light on keywords
    * Methods can be implemented for any type. Structures represent data while interfaces represent abstraction.
    * Expressive, comprehensible, sophisticated, clean, clear and easy to read!!!
* Companies using go
    * Google, Youtube, Google confidential, Docker, Kubernetes, InfluxDB, Twitter, Apple
* Portable
    * You can code on windows and compile on linux and have a linux executable
* Fast and fun for humans as well as fast and efficient on computers — efficient concurrency and beautiful code
* Go is a procedural, imperative, modular, object-oriented, statically-typed, garbage-collected, compiled programming languages with syntax similar to the C family of languages.
    * Go is procedural — procedures are stitched together to form a program. It is imperative because functions are built out of statements which are phrased as imperative commands.
* Google and Go — google believes programming should be fast, productive, and fun. Go combines the speed of working in dynamic languages like Python with the performance of compiled languages like C and C++. Builds feel instantaneous, and large binaries compile in seconds. Compiled code runs close to the speed of C.
* Companies using go
    * Google, apple, dropbox, docker, flipboard, Heroku
* Go can be used for:
    * Web apps
    * Network servers
    * Mobile apps
    * Machine learning
    * Image processing
    * Load balancers
    * System admin
    * Hardware
    * Scripts
    * Crypto
* Creator of nodejs left to work on Go
* Go is great because it is easy to learn syntax and it also has the constraints of being a compiled language that checks syntax and compiles the code and tells you when you do things wrong. It also is static rather than dynamic so you have to learn about types and values. BEST CHOICE!!!

How to Succeed
* You can tell the future by the seeds you plant today. That wich you sow, that which you will harvest. Every day realize you are cultivating a garden that will give you life. Put in the effort and time to plant a garden and get a good crop. #1 factor for success is grit. Persistence, doing it every day and learning and working the garden and training every day. Work toward the goal every day.
* Angela Duckworth — TED talk
* Time on Task — if you want to get good at programming, you need to set aside time to do it every day. How to focus on making this a priority of your life. Level of fierce dedication and focus. Bill Gates and Warren Buffett said the ability to have this type of focus was their factor for success. 
    * If you want to be successful, get in front of what’s coming and let it hit you.
* 7 habits of highly successful people.
    * Be proactive - do something
    * Begin with an end in mind — learn the Go programming language
    * Put first things first!! — Goal is to learn and get out there and just DO IT
    * Be kind
* It can seem like a long journey to learn to do something. Drop by drop the bucket gets filled. 
    * Outliers book by Malcolm Gladwell — 10 years 4hrs a day, you will become an expert
    * Persistently, patiently you are bound to succeed

Create courses
* Webcam and Camtasia (200)
* OBS Studio

Golang
* You must set up your computer and your code for efficiency and team productivity.
    * Workspace is a convention of Go, and it must be set up a certain way.
    * Must have a folder in any location, any name with 3 folders within it:
        * bin
            * Binary when compiled will be stored here
        * Pkg
            * Archived files will live here (say you have a program that pulls in other code from other packages, when compiled if those packages were not changed the archive will live in the pkg so it does not need to compile them again). Aids in efficient compilation and ease of programming.
        * src
            * Name spacing and package management. 
                * Domain like github.com
                    * Username
                        * Folder with repos
        * `go get`
            * Gets 3rd party packages for you
        * GOPATH
            * Points to your workspace
        * GOROOT
            * Points to the binary install of Go
        * `go version`
            * Prints the version of go
        * `go env`
            * Prints the env variables for go
        * `go help`
            * Go commands and addl help topics
        * `go fmt`
            * Automatically formats code, makes the code look standardized
        * `go fmt ./…`
            * This will format everything in the repo
        * `go run <file>.go`
            * Will run the code and build it and then get rid of any files
        * `go build <file>.go`
            * This will build the executable of the program and put it in the current dir that the command was run. It will report any errors if there are any.
        * `go install <file>.go`
            * Compiles the program (builds it)
            * Names the executable (folder name holding the code) and then will place the executable in the $GOPATH/bin folder, if it is a package it will place it in the $GOPATH/pkg folder
* There is an idiomatic for writing Go code — idioms are patterns of speech that people use. Writing the language has certain patterns of speech. Writing go code is idiomatic, how you speak the language. It is formatted a certain way.
* There are different ways to do certain things with Go code, you have some different ways of writing it where it will work correctly. But there are basic ways to write code and ensure it works.
* Every program needs to have package main and func main(), this will be the entry point and the exit point will be when the program exits the func main() — this is control flow and computer will read code in this manner 
    * Control flow:
        * Sequence
        * Loop/iterative
        * Conditional
    * Control flow is how a computer reads in code. The order in which statements or function calls of imperative program are executed. How the computer reads the code.
* When you leave func main() the program is done, within func main, you can run into loops and conditionals.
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
