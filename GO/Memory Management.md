Memory allocation and deallocation happens automatically.

### new()
- Allocate memory but no INIT
- you will get a memory address
- zeroed storage

### make()
- Allocate memory and INIT
- you will get a memory address
- non-zeroed storage

Garbage Collection happens automatically.


## Pointers
```go
package main

import "fmt"

func main() {
	// var ptr *int
	myNumber := 23
	ptr := &myNumber
	fmt.Println(ptr)
	fmt.Println(*ptr)

	*ptr <<= 1

	fmt.Println(*ptr)
}

```

