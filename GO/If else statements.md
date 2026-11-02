```go
package main

import "fmt"

func main() {
	loginCount := 40
	var result string
	if loginCount < 10 {
		result = "Regular User"
	} else if loginCount == 10 {
		result = "Watch Out!"
	} else {
		result = "Monitor heavily!"
	}
	fmt.Println(result)

	if num := 3; num < 10 {
		fmt.Println("Number is less than 10.")
	}else {
		fmt.Println("Number is NOT less than 10.")
	}
}

```


# Switch Case
```go
package main

import (
	"fmt"
	"math/rand"
	"time"
)

func main() {
	rand.Seed(time.Now().UnixNano())
	diceNumber := rand.Intn(6) + 1

	switch diceNumber{
	case 1:
		fmt.Println("It's a one!")
	case 2:
		fmt.Println("It's a two!")
	case 3:
		fmt.Println("It's a 3")
		fallthrough
	case 4:
		fmt.Println("It's a 4.")
	case 5:
		fmt.Println("It's a 5.")
	case 6:
		fmt.Println("It's a 6.")
	default:
		fmt.Println("What was that?!")
	}
}

```

**Fallthrough** : Fallthrough allows the code of the next case to be executed as well without checking the other one's case.

```txt
$ go run 11switchcase
It's a 3
It's a 4.
```

