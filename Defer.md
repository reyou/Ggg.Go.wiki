Deferred function calls are **pushed onto a stack**. When a function returns, its deferred calls are executed
in **last-in-first-out order**.

```
package main

import "fmt"

func main() {
	fmt.Println("counting")

	for i := 0; i < 10; i++ {
		fmt.Println("Adding into stack:", i)
		defer fmt.Println("Processing:", i)
	}

	fmt.Println("done")
}
```
```
counting
Adding into stack: 0
Adding into stack: 1
Adding into stack: 2
Adding into stack: 3
Adding into stack: 4
Adding into stack: 5
Adding into stack: 6
Adding into stack: 7
Adding into stack: 8
Adding into stack: 9
done
Processing: 9
Processing: 8
Processing: 7
Processing: 6
Processing: 5
Processing: 4
Processing: 3
Processing: 2
Processing: 1
Processing: 0
```