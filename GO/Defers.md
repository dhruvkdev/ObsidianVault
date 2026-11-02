Whatever is written with defer will be cut out and placed just before the end of the function ends. If there are multiple defers, then it acts as a last in first out.

```go
package main

import "fmt"

func main() {
	defer fmt.Println("World")
	defer fmt.Println("One")
	defer fmt.Println("Two")
	fmt.Println("Hello")
}
```

```output
$ go run 14defers
Hello
Two
One
World

```
