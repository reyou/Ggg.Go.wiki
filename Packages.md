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