## Overview

How to send a JSON POST request in Go using `net/http`, package a payload via `strings.NewReader`, and handle the server response.

## Key Concepts & Methods

- **`strings.NewReader()`**: Converts a raw JSON string into an `io.Reader` stream required by the request body parameter.
    
- **`http.Post(url, contentType, body)`**: Sends a POST request.
    
    - **`contentType`**: Explicitly set to `"application/json"`.
        
    - **`body`**: Takes the request payload as an `io.Reader`.
        
- **`defer response.Body.Close()`**: **Mandatory.** Closes the response stream to avoid memory/resource leaks.
    
- **Reading Response**: `io.ReadAll(response.Body)` reads the response byte stream, which can then be converted to a string via `string(contents)`.

```go
func PerformJSONPostRequest(myUrl string) {  
    requestBody := strings.NewReader(`  
       {          
			"name": "dhruv",
            "age": 20
       }
    `)
    response, err := http.Post(myUrl, "application/json", requestBody)  
    if err != nil {  
       panic(err)  
    }  
    defer response.Body.Close()  
    contents, err := io.ReadAll(response.Body)  
    fmt.Println(string(contents))  
}
```

```output
PS D:\golang\mygolang-lco\18server> go run main.go  
{"message":"POST JSON successful","body":{"name":"dhruv","age":20}}
```

