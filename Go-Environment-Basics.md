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