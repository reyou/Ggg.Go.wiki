### methods pointer receiver
```
package main

import "fmt"

// MyType qqq
type MyType string

func (m MyType) method() {
	fmt.Println("Method with value receiver")
}

func (m *MyType) pointerMethod() {
	fmt.Println("Method with pointer receiver")
}

func main() {
	value := MyType("a value")
	pointer := &value
	value.method()
	value.pointerMethod()
	pointer.pointerMethod()
}
```
```
API server listening at: 127.0.0.1:39842
Method with value receiver
Method with pointer receiver
Method with pointer receiver
```
***

### methods

```
package main

import "fmt"

// MyType qqq
type MyType string

// MethodWithParameters qq
func (m MyType) MethodWithParameters(number int, flag bool) {
	fmt.Println(m)
	fmt.Println(number)
	fmt.Println(flag)
}

// WithReturn qqq
func (m MyType) WithReturn() int {
	return len(m)
}

func (m MyType) unexportedMethod() {
	fmt.Println("This is not exported.")
}

func main() {
	value := MyType("MyType Value")
	value.MethodWithParameters(4, true)
	fmt.Println(value.WithReturn())
	value.unexportedMethod()
}
```
```
API server listening at: 127.0.0.1:2251
MyType Value
4
true
12
This is not exported.
```
***


### multiple return values

```
// multiple return values
package main

import (
	"fmt"
	"math"
)

func floatParts(number float64) (integerPart int, fractionalPart float64) {
	wholeNumber := math.Floor(number)
	return int(wholeNumber), number - wholeNumber
}

func main() {
	cans, remainder := floatParts(1.26)
	fmt.Println(cans, remainder)
}
```