GO is a compiled language and not a interpreted language like python, or somewhere in between of compiled and interpreted like java.
We get an executable file on the compilation of Go.

It does and does not support Object oriented programming, like we have struct in go but we do not have classes and we do not support overloading, overriding


### How to Run a new Go File?
1) Create a directory named `01hello`
2) Inside the directory, create a new file named `main.go`
3) In the terminal, make sure if you are in `01hello` directory and execute `go mod init hello`
4) in the `main.go`, you can write the go code.
```golang
package main
import "fmt"
func main() {
    fmt.Println("Hello from Dhruv.")
}
```

5) To run the program, execute `go run hello`. This will directly run the program and not build it.

In GO, we can or cannot put semicolons wherever we do in C/C++, because lexer puts the semicolons for us in the program.

