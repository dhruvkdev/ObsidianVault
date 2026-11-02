## net/http
Make sure that whether you're reading or writing a request, neither of them is closing that request, you have to manually close the response.

- **Make a GET request:** `http.Get(url)`
    
- **CRITICAL RULE:** _Always_ manually close the response body immediately after checking for errors to prevent resource/memory leaks. The caller is responsible for this.

```go
response, err := http.Get(url)
if err != nil { panic(err) }
defer response.Body.Close() // Must add this!
```


**Read response data:** Extract the body using `io.ReadAll()` and cast the byte slice to a string.


```go
package main

import(
	"fmt"
	"net/http"
	"io"
)

const url = "http://www.google.com"

func main(){
	fmt.Println("Hello Go!")
	response, err := http.Get(url)
	if err != nil {
		panic(err)
	}
	fmt.Printf("The type of the response is: %T\n", response)
	defer response.Body.Close() // It is the caller's responsibility to close the connection.

	dataBytes, err := io.ReadAll(response.Body)

	if err != nil {
		panic(err)
	}
	content := string(dataBytes)
	fmt.Println(content)
}

```


## URL Handling (`net/url`)
- **Parse a URL string:** `result, err := url.Parse(myUrl)`
    
- **Extract components:** Directly access properties like `result.Scheme`, `result.Host`, `result.Path`, `result.Port()`, and `result.RawQuery`.
    
- **Handle Query Parameters:** `result.Query()` automatically parses the raw query string into a map (`map[string][]string`).
    
- **Construct a URL:** Build a URL from scratch using the `&url.URL{}` struct.

```go
package main  
  
import (  
    "fmt"  
    "net/url")  
  
const myUrl = "https://devcompass-646631360771.asia-south2.run.app/analysis?courseName=reactjs&paymentId=Ahiksfdbv25456kcashb"  
  
func main() {  
    fmt.Println("Hello World")  
  
    // Parsing  
    result, _ := url.Parse(myUrl)  
    fmt.Println(result.Scheme)  
    fmt.Println(result.Host)  
    fmt.Println(result.Path)  
    fmt.Println(result.Port())  
    fmt.Println(result.RawQuery)  
  
    qParams := result.Query()  
    fmt.Println(qParams)  
  
    partsOfUrl := &url.URL{  
       Scheme:  "https",  
       Host:    "lco.dev",  
       Path:    "/tutcss",  
       RawPath: "user=hitesh",  
    }  
    fmt.Println(partsOfUrl)  
}
```

```output
Hello World  
https  
devcompass-646631360771.asia-south2.run.app  
/analysis  
  
courseName=reactjs&paymentId=Ahiksfdbv25456kcashb  
map[courseName:[reactjs] paymentId:[Ahiksfdbv25456kcashb]]  
https://lco.dev/tutcss
```


