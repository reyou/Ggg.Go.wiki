```
package main

import "fmt"

func main() {
	letters := []string{"a", "b", "c"}
	for i := 0; i < len(letters); i++ {
		fmt.Println(letters[i])
	}
	fmt.Println("")
	for _, letter := range letters {
		fmt.Println(letter)
	}

}
```
***
As always, Go requires that you use every variable you declare. If we stop using the  index
variable from our  for  ...  range  loop, we'll get a compile error:

![](https://i.imgur.com/mlQrdA3.png)

### ZERO VALUES IN ARRAYS
As with variables, when an array is created, **all the values it contains are initialized to**
**the zero value for the type that array holds**. So an array of  int  values is filled with zeros
by default:

![](https://i.imgur.com/jN2HEsL.png)

The zero value for strings, however, is an empty string, so an array of  string  values is
filled with empty strings by default:

![](https://i.imgur.com/oZpuWt4.png)