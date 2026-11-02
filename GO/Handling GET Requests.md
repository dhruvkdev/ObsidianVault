
## Key Concepts & Methods

- **`http.Get(url)`**: Sends the GET request and returns a `*http.Response` and an `error`.
    
- **`defer response.Body.Close()`**: **Mandatory.** Closes the response body stream to prevent memory/resource leaks. Always call this immediately after error handling.
    
- **Response Metadata**:
    
    - `response.StatusCode`: Returns the HTTP status code (e.g., `200`).
        
    - `response.ContentLength`: Returns the size of the response content.
        
- **Reading Body Bytes**: `io.ReadAll(response.Body)` reads the entire response stream into a raw byte slice (`[]byte`).
    
- **Efficient String Conversion (`strings.Builder`)**:
    
    - Preferred over direct casting (`string(contents)`) when working with raw bytes to minimize memory allocation overhead.


```go
package main  
  
import (  
    "fmt"  
    "io"    "net/http"    "strings")  
  
func main() {  
    myUrl := "http://localhost:3000/api/get"  
    PerformGetRequest(myUrl)  
}  
func PerformGetRequest(myUrl string) {  
    response, err := http.Get(myUrl)  
    if err != nil {  
       panic(err)  
    }  
    defer response.Body.Close()  
    fmt.Println(response.StatusCode)  
    fmt.Println(response.ContentLength)  
    contents, err := io.ReadAll(response.Body)  
    if err != nil {  
       panic(err)  
    }  
    // fmt.Println(string(contents))  
  
    // Another way to print the content in string format. (Better because you hold the raw bytes with you).    var responseString strings.Builder  
    responseString.Write(contents)  
    fmt.Println(responseString.String())  
}
```
