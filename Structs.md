### ANONYMOUS STRUCT FIELDS

![](https://i.imgur.com/KJYUawY.png)

### SETTING UP A STRUCT WITHIN ANOTHER STRUCT

![](https://i.imgur.com/nb7jttx.png)

### Packages, Exporting Structs

```
package magazine

// Subscriber is magazine subscriber
type Subscriber struct {
	Name   string
	Rate   float64
	Active bool
}
```

![](https://i.imgur.com/Le4JhqD.png)

**using pointers** ensures that only one copy of each struct needs to be kept in memory, while still allowing the program to work as normal.

```
package main

import "fmt"

type subscriber struct {
	name   string
	rate   float64
	active bool
}

func printInfo(s *subscriber) {
	fmt.Println("Name:", s.name)
	fmt.Println("Montly rate:", s.rate)
	fmt.Println("Active?:", s.active)
}

func defaultSubscriber(name string) *subscriber {
	var s subscriber
	s.name = name
	s.rate = 5.99
	s.active = true
	return &s
}

func applyDiscount(s *subscriber) {
	s.rate = 4.99
}

func main() {
	subscriber1 := defaultSubscriber("Aman Singh")
	applyDiscount(subscriber1)
	printInfo(subscriber1)

	subscriber2 := defaultSubscriber("Beth Ryan")
	printInfo(subscriber2)
}
```
```
Name: Aman Singh
Montly rate: 4.99
Active?: true
Name: Beth Ryan
Montly rate: 5.99
Active?: true
```

