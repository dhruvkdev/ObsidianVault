- There is no inheritance in golang.
- There is no concept of super or parent in golang.
The philosophy of golang is, if some code is written on the screen, you should be able to understand that right away.
```go
package main

import "fmt"

func main() {
	fmt.Println("Hello to Go Structs.")
	dhruv := User{"Dhruv", "dhruv@go.dev", true, 20} // Make sure to use curly braces here.
	fmt.Println(dhruv)
	fmt.Printf("Details are: %+v\n", dhruv)
	fmt.Printf("Name is: %v \n", dhruv.Name)
}

type User struct {
	Name   string // UpperCase variable name means public.
	Email  string
	Status bool
	Age    int
}
```

