## Arrays
```go
package main

import "fmt"

func main() {
	var fruitList = [4]string{"Apple", "Banana", "Strawberry"}
	fmt.Println(fruitList)
	fmt.Println(len(fruitList))
}
```

## Slices
```go
package main

import (
	"fmt"
	"sort"
)

func main() {

	var scores = make([]int, 4)
	scores[0] = 24
	scores[1] = 43
	scores[2] = 19
	scores[3] = 1
	scores = append(scores, 15, 48, 32)
	fmt.Println(scores)
	sort.Ints(scores)
	fmt.Println(scores)

}
```

```txt
Output:
$ go run main.go
[24 43 19 1 15 48 32]
[1 15 19 24 32 43 48]
```


##### How do we remove any element from the slice with the index?
```go
package main

import (
	"fmt"
	"sort"
)

func main() {

	var scores = make([]int, 4)
	scores[0] = 24
	scores[1] = 43
	scores[2] = 19
	scores[3] = 1
	scores = append(scores, 15, 48, 32)
	fmt.Println(scores)
	sort.Ints(scores)
	fmt.Println(scores)

	var index = 2
	scores = append(scores[:index], scores[index + 1 : ]...)
	fmt.Println(scores)

}
```

```txt
$ go run main.go
[24 43 19 1 15 48 32]
[1 15 19 24 32 43 48]
[1 15 24 32 43 48]
```

## Maps
```go
package main

import(
	"fmt"
)

func main() {
	languages := make(map[string]string)
	languages["JS"] = "JavaScipt"
	languages["PY"] = "Python"
	languages["RB"] = "Ruby"
	
	fmt.Println(languages)
	
	delete(languages, "JS")
	
	fmt.Println(languages)

	// loops in Golang
	for key, value := range languages{
		fmt.Printf("For key %v, value is %v\n", key, value)
	}
}
```

