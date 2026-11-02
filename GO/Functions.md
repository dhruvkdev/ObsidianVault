```go
package main

import "fmt"

func main() {
	result := adder(5, 8)
	fmt.Println("Result is: ", result)

	proRes, myMsg := proAdder(5, 8, 7, 4, 6, 9)
	fmt.Println("Pro Result is:", proRes)
	fmt.Println("Pro Message is:", myMsg)
}

func adder (val1 int, val2 int) int {
	return val1 + val2
}

func proAdder (values ...int) (int, string){
	total := 0
	for _, val := range(values){
		total += val
	}
	return total, "Hello"
}
```

```output
$ go run 13functions
Result is:  13
Pro Result is: 39
Pro Message is: Hello
```

