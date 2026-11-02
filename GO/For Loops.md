```go
package main

import "fmt"

func main() {
	days := []string{"Sunday", "Tuesday", "Wednesday", "Friday", "Saturday"}

	for d := 0; d < len(days); d++ {
		fmt.Println(days[d])
	}
	fmt.Printf("------------\n")
	for i := range(days){
		fmt.Println(days[i])
	}
	fmt.Printf("------------\n")

	for index, day := range(days){
		fmt.Printf("Index is: %v, Day is %v\n", index, day)
	}
}
```

```output
$ go run forloops
Sunday
Tuesday
Wednesday
Friday
Saturday
------------
Sunday
Tuesday
Wednesday
Friday
Saturday
------------
Index is: 0, Day is Sunday
Index is: 1, Day is Tuesday
Index is: 2, Day is Wednesday
Index is: 3, Day is Friday
Index is: 4, Day is Saturday
```

