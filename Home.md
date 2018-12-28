### FUNCTION PARAMETERS RECEIVE COPIES OF THE ARGUMENTS

**Go is a "pass­by­value" language; function parameters receive a copy  of the**
**arguments from the function call.**

This is fine in most cases. But if you want to pass a variable's value to a function and have it change the value in some way, you'll run into trouble. 

The function **can only change the copy of the value in its parameter**, **not the original**. So any changes you make within the function **won't be visible outside it**!

### Short variable declarations
* Title:	A Tour of Go
  * Url:	https://tour.golang.org/basics/10

Inside a function, the := short assignment statement can be used in place of a var declaration with implicit type.

Outside a function, every statement begins with a keyword (var, func, and so on) and so the := construct is not available.

```
package main

import "fmt"

func main() {
	var i, j int = 1, 2
	k := 3
	c, python, java := true, false, "no!"

	fmt.Println(i, j, k, c, python, java)
}
```

Go is **statically typed**, which means that it knows what the types of your values are
even before your program runs. 

Functions expect their arguments to be of particular types, and their return values have types as well (which may or may not be the same as the argument types).

### Debugging Go code using VS Code · Microsoft/vscode-go Wiki
Url:	https://github.com/Microsoft/vscode-go/wiki/Debugging-Go-code-using-VS-Code

```
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch",
      "type": "go",
      "request": "launch",
      "mode": "auto",
      "program": "${fileDirname}",
      "env": {},
      "args": []
    }
  ]
}
```

### VSCode and Go

![](https://i.imgur.com/GXsQrOT.png)

***

```
Go is a tool for managing Go source code.

Usage:

	go <command> [arguments]

The commands are:

	bug         start a bug report
	build       compile packages and dependencies
	clean       remove object files and cached files
	doc         show documentation for package or symbol
	env         print Go environment information
	fix         update packages to use new APIs
	fmt         gofmt (reformat) package sources
	generate    generate Go files by processing source
	get         download and install packages and dependencies
	install     compile and install packages and dependencies
	list        list packages or modules
	mod         module maintenance
	run         compile and run Go program
	test        test packages
	tool        run specified go tool
	version     print Go version
	vet         report likely mistakes in packages

Use "go help <command>" for more information about a command.

Additional help topics:

	buildmode   build modes
	c           calling between Go and C
	cache       build and test caching
	environment environment variables
	filetype    file types
	go.mod      the go.mod file
	gopath      GOPATH environment variable
	gopath-get  legacy GOPATH go get
	goproxy     module proxy protocol
	importpath  import path syntax
	modules     modules, module versions, and more
	module-get  module-aware go get
	packages    package lists and patterns
	testflag    testing flags
	testfunc    testing functions

Use "go help <topic>" for more information about that topic.
```