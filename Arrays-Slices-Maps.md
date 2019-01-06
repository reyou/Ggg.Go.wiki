The  `for  ...  range`  loop processes map `key/value pairs` in **random order**. If you need a
specific order, you'll need to **handle that yourself**.
***

### Sorting
```
package main

import (
	"fmt"
	"sort"
)

func main() {
	grades := map[string]float64{"Alma": 74.2, "Rohit": 86.5, "Carl": 59.7}
	names := []string{}
	gradeList := []float64{}
	for name, grade := range grades {
		names = append(names, name)
		gradeList = append(gradeList, grade)
	}
	sort.Strings(names)
	sort.Float64s(gradeList)
	for _, name := range names {
		fmt.Printf("%s has a grade of %0.1f%%\n", name, grades[name])
	}
	for _, grade := range gradeList {
		fmt.Printf("Grade %0.1f%%\n", grade)
	}

}
```
```
Alma has a grade of 74.2%
Carl has a grade of 59.7%
Rohit has a grade of 86.5%
Grade 59.7%
Grade 74.2%
Grade 86.5%
```
### Maps For-each Loop

```
package main

import (
	"fmt"
	"log"
	"strconv"

	"./datafile"
)

func p(input string) {
	fmt.Println(input)
}
func main() {
	lines, err := datafile.GetStrings("votes.txt")
	if err != nil {
		log.Fatal(err)
	}

	counts := map[string]int{}
	counter := 0
	for _, line := range lines {
		counter++
		fmt.Println("main counter:", counter)
		p("checking for main line: " + line)
		_, ok := counts[line]
		if ok {
			counts[line]++
		} else {
			counts[line] = 1
		}
	}
	fmt.Println("\nPrinting Names")
	for key, value := range counts {
		fmt.Printf("\n%s: %s", key, strconv.Itoa(value))
	}
	fmt.Println("\n\n*******Only Names**********")
	for name := range counts {
		fmt.Println(name)
	}
	fmt.Println("\n\n*******Only Values**********")
	for _, value := range counts {
		fmt.Println(value)
	}
}
```
```
Printing Names
Amber Graham: 3
Brian Martin: 2
*******Only Names**********
Amber Graham
Brian Martin
*******Only Values**********
2
3
```
### Maps

```
package main

import "fmt"

func status(name string) {
	grades := map[string]float64{"Alma": 0, "Rohit": 86.5}
	grade, ok := grades[name]
	if ok == true {
		if grade < 60 {
			fmt.Printf("%s is failing!\n", name)
		} else {
			fmt.Printf("%s is passing.\n", name)
		}
	} else {
		fmt.Printf("%s is not registered.\n", name)
	}

}
func main() {
	status("Alma")
	status("Carl")
	status("Rohit")
}
```
```
Alma is failing!
Carl is not registered.
Rohit is passing.
```
***
So all we need to do is add an ellipsis following the  numbers  slice in our call to  average ...

```
package main

import (
	"fmt"
	"log"
	"os"
	"strconv"
)

func main() {
	arguments := os.Args[1:]
	if len(arguments) == 0 {
		arguments = []string{"0", "50", "100"}
	}
	numbers := []float64{}
	for _, argument := range arguments {
		number, err := strconv.ParseFloat(argument, 64)
		if err != nil {
			log.Fatal(err)
		}
		numbers = append(numbers, number)
	}
	fmt.Printf("Average: %0.2f\n", average(numbers...))
}

func average(numbers ...float64) float64 {
	var sum float64
	for _, number := range numbers {
		sum += number
	}
	return sum / float64(len(numbers))
}
```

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