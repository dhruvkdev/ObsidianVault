How to marshal Go data structures (structs/slices) into formatted JSON using `encoding/json` and customize JSON key mapping using struct tags.

## Key Concepts & Methods

- **`json.MarshalIndent(v, prefix, indent)`**: Encodes Go data structures into a pretty-printed, indented JSON byte slice (`[]byte`).
    
- **Struct Tags**:
    
    - **`json:"custom_name"`**: Renames the field in the generated JSON output.
        
    - **`json:"-"`**: Completely excludes the field from encoding (ideal for sensitive fields like passwords).
        
    - **`json:",omitempty"`**: Omits the field from JSON if its value is empty, zero, or `nil`.
        
    - **No Tag**: Uses the exported Go struct field name by default.

```go

package main  
  
import (  
    "encoding/json"  
    "fmt")  
  
type course struct {  
    Name     string `json:"course_name"`  
    Price    int `json:"price"`  
    Password string `json:"-"`  
    Platform string  
    Tags     []string `json:"tags,omitempty"`  
}  
  
func main() {  
  
    EncodeJSON()  
}  
  
func EncodeJSON() {  
    lcoCourses := []course{  
       {"ReactJS Full Course", 299, "abc123", "Youtube", []string{"web-dev", "ui"}},  
       {"MERN Full Course", 299, "bcd123", "Youtube", nil},  
       {"PostgreSQL  Full Course", 299, "hit123", "Youtube", []string{"backend", "database"}},  
    }  
    finalJSON, err := json.MarshalIndent(lcoCourses, "", "\t")  
    if err != nil {  
       panic(err)  
    }  
    fmt.Printf("%s\n", finalJSON)  
}
```

```output
PS D:\golang\mygolang-lco\19json> go run main.go  
[  
        {  
                "course_name": "ReactJS Full Course",  
                "price": 299,  
                "Platform": "Youtube",  
                "tags": [  
                        "web-dev",  
                        "ui"  
                ]  
        },  
        {  
                "course_name": "MERN Full Course",  
                "price": 299,  
                "Platform": "Youtube"  
        },  
        {  
                "course_name": "PostgreSQL  Full Course",  
                "price": 299,  
                "Platform": "Youtube",  
                "tags": [  
                        "backend",  
                        "database"  
                ]  
        }  
]
```


# Go: JSON Decoding & Unmarshaling

## Overview

How to validate and decode JSON data in Go using `encoding/json`, parsing it either into strongly typed structs or dynamic maps (`map[string]interface{}`).

## Key Concepts & Methods

- **`json.Valid(data)`**: Checks if a byte slice contains syntactically valid JSON before attempting to parse it.
    
- **`json.Unmarshal(data, &v)`**: Parses JSON-encoded data and stores it in the pointer variable `v`.
    
- **Decoding into Structs**: Automatically maps JSON keys to struct fields using defined `json` tags.
    
- **Decoding into Generic Maps (`map[string]interface{}`)**:
    
    - Useful for handling dynamic, untyped, or unknown JSON structures.
        
    - Allows looping through keys, values, and inspecting data types using `%T`.

```go
func DecodeJSON() {  
    jsonData := []byte(`  
       {                "course_name": "ReactJS Full Course",                "price": 299,                "Platform": "Youtube",                "tags": ["web-dev","ui"]        }    `)  
    var lcoCourses course  
  
    checkValid := json.Valid(jsonData)  
  
    if checkValid {  
       fmt.Println("JSON Valid")  
       json.Unmarshal(jsonData, &lcoCourses)  
       fmt.Printf("%#v\n", lcoCourses)  
  
       var myOldCourse map[string]interface{}  
       json.Unmarshal(jsonData, &myOldCourse)  
       for k, v := range myOldCourse {  
          fmt.Printf("Key is %v, Value is %v, and the Type is: %T\n", k, v, v)  
       }  
    } else {  
       fmt.Println("JSON Not Valid")  
    }  
  
}
```

```output

PS D:\golang\mygolang-lco\19json> go run main.go  
JSON Valid  
main.course{Name:"ReactJS Full Course", Price:299, Password:"", Platform:"Youtube", Tags:[]string{"web-dev", "ui"}}  
Key is course_name, Value is ReactJS Full Course, and the Type is: string  
Key is price, Value is 299, and the Type is: float64  
Key is Platform, Value is Youtube, and the Type is: string  
Key is tags, Value is [web-dev ui], and the Type is: []interface {}
```

