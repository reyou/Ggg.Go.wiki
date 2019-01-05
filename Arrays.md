### Slices
you may find it's generally better to create slices using make  or a slice literal, rather than creating an array and using a slice operator on it. 
With make  and with slice literals, you never have to work with the underlying array.

```
package main

import "fmt"

func main() {
	notes := []string{"do", "re", "mi", "fa", "so", "la", "ti"}
	fmt.Println(notes[3], notes[6], notes[0])
	primes := []int{2, 3, 5, 7, 11}
	fmt.Println(primes[0], primes[2], primes[4])	
}
```
***
### Example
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