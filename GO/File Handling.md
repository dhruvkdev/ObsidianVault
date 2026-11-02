```go
package main

import (
	"fmt"
	"io"
	"os"
)

func main() {
	content := "This needs to go down in a text file. Hehe"

	file, err := os.Create("./myfile.txt")

	if err != nil {
		panic(err)
	}
	length, err := io.WriteString(file, content)

	if err != nil {
		panic(err)
	}
	fmt.Println("The length of the file is:", length)
	defer file.Close()
	readFile("./myfile.txt")
}

func readFile(fileName string) {
	dataByte, err := os.ReadFile(fileName)
	if err != nil {
		panic(err)
	}
	fmt.Println("The data is:", string(dataByte))
}

```

```output
$ go run 15filehandling
The length of the file is: 42
The data is: This needs to go down in a text file. Hehe
```
