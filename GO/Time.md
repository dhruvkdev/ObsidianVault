```go
package main

import (
	"fmt"
	"time"
)

func main() {
	currentTime := time.Now()
	fmt.Println(currentTime)

	fmt.Println(currentTime.Format("01-02-2006 15:04:05 Monday"))

	createdTime := time.Date(2020, time.August, 12, 23, 54, 54, 0, time.UTC)
	fmt.Println(createdTime.Format("01-02-2006 15:04:05 Monday"))
}

```

We need to format time exactly as given, i.e. `01-02-2006 15:04:05 Monday` they must be given as is.