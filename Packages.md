### DOCUMENTING YOUR PACKAGES WITH DOC COMMENTS

![](https://i.imgur.com/KPSoGCY.png)

There are a few conventions to follow when adding doc comments:  

* Comments **should be complete sentences**. 
* Package comments **should begin with "Package"** followed by the package name.  
 // Package mypackage enables widget management.  
* Function comments **should begin with the name of the function** they describe.  
 // MyFunction converts widgets to gizmos.  
* You can include **code examples** in your comments by indenting them.  
* Other than indentation for code samples, don't add extra punctuation characters for
 emphasis or formatting. Doc comments will be displayed as plain text, and should be
 formatted that way.

### READING PACKAGE DOCUMENTATION WITH "GO DOC"

You can get a documentation for a package by passing its import path to  go doc . For example, we can get info on the  strconv  package by running  `go doc strconv` 

![](https://i.imgur.com/UBrUO6X.png)

### DOWNLOADING AND INSTALLING PACKAGES WITH "GO GET"

```
$ go get github.com/headfirstgo/greeting
```

You
can use the  greeting ,  dansk , and  deutsch  packages in a program with an  import  statement
like this:

```
import (
       "github.com/headfirstgo/greeting"
       "github.com/headfirstgo/greeting/dansk"
       "github.com/headfirstgo/greeting/deutsch"
)
```

### PUBLISHING PACKAGES

![](https://i.imgur.com/hbC0bqe.png)
![](https://i.imgur.com/L7qWzF3.png)

all the programs that rely on our  keyboard  package should resume working normally.

![](https://i.imgur.com/nGLudYm.png)

### INSTALLING PACKAGES WITH "GO INSTALL"

From a terminal, type  `go install` , followed
by a space, then the import path of the package you want to install ( greeting ). **It doesn't**
**matter what directory you do this from**; the  go  tool will look up the package source code
within your workspace based on its import path.

```
C:\Go\pkg\windows_amd64\greeting
```

![](https://i.imgur.com/ARc96te.png)

*** 

### Nested Packages

![](https://i.imgur.com/1x3LrX2.png)
![](https://i.imgur.com/blRN9b0.png)
```
package main

import "greeting"
import "greeting/deutsch"

func main() {
	greeting.Hello()
	greeting.Hi()
	deutsch.GutenTag()
	deutsch.Hallo()
}
```

### PACKAGE NAMING CONVENTIONS

Developers using a package are going to need to type its name each and every time they
call a function from that package. (Think of  fmt.Printf ,  fmt.Println ,  fmt.Print , etc.) To
make that as painless as possible, there are a few rules package names should follow:

* A package name **should be all lower­case**.
* The name **should be abbreviated** if the meaning is fairly obvious (such as  **fmt**).
* It **should be one word**, if possible. If two words are needed, they **should not be**
**separated by underscores**, and the second word **should not be capitalized**. (The  **strconv**
package is one example.)
* Imported package names **can conflict with local variable names**, so don't use a name
that package users are likely to want to use as well. (For example, if the  strings  package
were named  **string**, no one who imported that package **would be able to name a local**
**variable  string**).

***
Functions whose names begin with a **lower-case** letter are
**unexported**, meaning they can only be used within their own
package. To use a function from a different package, its name
must begin with a **capital letter**, so it’s exported.

```
package greeting

import "fmt"

func Hello() {
	fmt.Println("Hello!")
}

func Hi() {
	fmt.Println("Hi!")
}

```

![](https://i.imgur.com/Y1YZ15S.png)