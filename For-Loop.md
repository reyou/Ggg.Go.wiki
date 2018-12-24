* https://www.callicoder.com/golang-control-flow/#for-loop  

* Golang **has only one looping statement** - the for loop.
* Go **doesn’t have a while loop** because we can easily represent a while loop using for.

```
package main
import "fmt"

func main() {
	for i := 0; i < 10; i++ {
		fmt.Printf("%d ", i)
	}
}
```
```
# Output
0 1 2 3 4 5 6 7 8 9 
```
### Omitting the initialization statement
```
package main
import "fmt"

func main() {
    i := 2
    for ;i <= 10; i += 2 {
        fmt.Printf("%d ", i)
    }
}
```
```
# Output
2 4 6 8 10 
```
### Omitting the increment statement
```
package main
import "fmt"

func main() {
    i := 2
    for ;i <= 20; {
        fmt.Printf("%d ", i)
        i *= 2
    }
}
```
```
# Output
2 4 8 16
```

### infinite loop
Finally, You can also omit the condition from the for loop in Golang. This will give you an infinite loop -

```
package main

func main() {
	// Infinite Loop
	for {
	}
}
```