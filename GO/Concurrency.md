---
tags:
  - programming/go
  - concurrency
  - backend
  - golang
aliases:
  - Go Concurrency Guide
---
> [!NOTE] Core Philosophy
> 
> Go's concurrency model is built upon **CSP** (_Communicating Sequential Processes_).
> 
> As the Go proverb famously states:
> 
> > _“Do not communicate by sharing memory; instead, share memory by communicating.”_

## 1. The Go Concurrency Model & Runtime Scheduler

Go handles concurrency using an **M:N scheduler** (often called the **GMP Model**):

- **G (Goroutine):** Represents a goroutine, containing its stack, instruction pointer, and essential status. It is lightweight—starting at just $\sim 2\text{KB}$ of memory (compared to OS threads which typically take $\sim 1\text{MB}$).
    
- **M (Machine):** Represents an OS thread managed by the operating system kernel.
    
- **P (Processor):** Represents a logical resource (or context) required to execute Go code. The number of $P$'s is typically equal to `GOMAXPROCS` (usually the number of CPU cores).
    

The scheduler multiplexes $M$ goroutines across $N$ OS threads efficiently using **work-stealing algorithms**.

## 2. Goroutines

A goroutine is a lightweight thread of execution managed by the Go runtime. To run a function concurrently, simply prepend the `go` keyword to a function or method call:


```go
package main

import (
	"fmt"
	"time"
)

func sayHello(name string) {
	fmt.Printf("Hello, %s!\n", name)
}

func main() {
	// Spawns a new goroutine asynchronously
	go sayHello("Golang")

	// Main goroutine continues immediately
	fmt.Println("Main function execution")
	
	// Quick sleep to let the background goroutine finish (not best practice!)
	time.Sleep(100 * time.Millisecond)
}
```

> [!WARNING] Lifespan Warning
> 
> When the `main()` function terminates, **all active goroutines are abruptly terminated** regardless of whether they finished their work. Proper synchronization (`sync.WaitGroup` or channels) must always be used.

## 3. WaitGroups (`sync.WaitGroup`)

A `sync.WaitGroup` waits for a collection of goroutines to finish executing. It maintains an internal counter:

- `Add(n)`: Increments the counter by `n`.
    
- `Done()`: Decrements the counter by 1 (typically called via `defer`).
    
- `Wait()`: Blocks execution until the counter reaches zero.
    

### Example Usage


```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func worker(id int, wg *sync.WaitGroup) {
	// Ensure Done is always called, even if panics occur
	defer wg.Done()

	fmt.Printf("Worker %d starting\n", id)
	time.Sleep(time.Second) // Simulate network/disk I/O
	fmt.Printf("Worker %d done\n", id)
}

func main() {
	var wg sync.WaitGroup

	for i := 1; i <= 3; i++ {
		wg.Add(1) // Increment counter before launching goroutine
		go worker(i, &wg) // Always pass WaitGroup as a pointer!
	}

	// Block until all workers call Done()
	wg.Wait()
	fmt.Println("All workers completed. Exiting main.")
}
```

## 4. Race Conditions & The Go Race Detector

### What is a Race Condition?

A race condition occurs when two or more goroutines access the same memory location concurrently, and at least one of those accesses is a write, without explicit synchronization.

### Unsynchronized Data Race Example

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	counter := 0

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter++ // DATA RACE: Read, modify, write occur non-atomically
		}()
	}

	wg.Wait()
	fmt.Printf("Final Counter Value: %d (Expected: 1000)\n", counter)
}
```

_Running this code will yield unpredictable results less than `1000` due to interleaving thread operations._

### Detecting Races

Go includes a built-in **Race Detector** powered by ThreadSanitizer. Run or test your code with the `-race` flag:

Bash

```
go run -race main.go
go test -race ./...
```

## 5. Mutexes (`sync.Mutex` & `sync.RWMutex`)

When you must share state across goroutines (memory sharing), use a Mutual Exclusion Lock (**Mutex**) to serialize access to critical sections.

### `sync.Mutex`

- `Lock()`: Acquires the exclusive lock. If locked by another goroutine, execution blocks.
    
- `Unlock()`: Releases the lock.
    

### Using Mutex to Fix Data Races


```go
package main

import (
	"fmt"
	"sync"
)

type SafeCounter struct {
	mu    sync.Mutex
	value int
}

func (c *SafeCounter) Increment() {
	c.mu.Lock()         // Acquire exclusive access
	defer c.mu.Unlock() // Guarantee release on exit
	c.value++
}

func (c *SafeCounter) Value() int {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.value
}

func main() {
	var wg sync.WaitGroup
	counter := SafeCounter{}

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter.Increment()
		}()
	}

	wg.Wait()
	fmt.Printf("Safe Final Counter Value: %d\n", counter.Value())
}
```

### `sync.RWMutex` (Read/Write Mutex)

Optimized for data structures with frequent reads and infrequent writes:

- `RLock()` / `RUnlock()`: Allows multiple concurrent readers. Blocks if a writer holds the lock.
    
- `Lock()` / `Unlock()`: Exclusive access for writers. Blocks all readers and other writers.
    

## 6. Channels

Channels are typed conduits through which you can send and receive values with the channel operator, `<-`.

### Unbuffered vs. Buffered Channels

|**Feature**|**Unbuffered Channels (make(chan T))**|**Buffered Channels (make(chan T, capacity))**|
|---|---|---|
|**Synchronicity**|Synchronous (synchronizes sender and receiver).|Asynchronous up to capacity limit.|
|**Blocking Behavior**|Sends block until a receiver is ready; receives block until a sender is ready.|Sends block only when buffer is full; receives block when buffer is empty.|
|**Use Case**|Signaling, handoffs, strict synchronization.|Rate limiting, worker pools, decoupling producers/consumers.|

### Channel Code Examples

```go
package main

import "fmt"

func main() {
	// 1. Unbuffered Channel
	ch := make(chan string)

	go func() {
		ch <- "Ping from goroutine" // Blocks until receiver reads
	}()

	msg := <-ch // Blocks until sender writes
	fmt.Println(msg)

	// 2. Buffered Channel (Capacity of 2)
	bufCh := make(chan int, 2)
	bufCh <- 10
	bufCh <- 20
	// bufCh <- 30 // Would deadlock if sent here without a receiver (buffer full)

	fmt.Println(<-bufCh)
	fmt.Println(<-bufCh)
}
```

### Directional Channels

You can restrict channels to be send-only or receive-only to enforce architectural safety in function signatures:


```go
// chan<- string means values can ONLY be sent into this channel
func producer(ch chan<- string) {
	ch <- "data payload"
}

// <-chan string means values can ONLY be received from this channel
func consumer(ch <-chan string) {
	val := <-ch
	fmt.Println(val)
}

func main() {
	ch := make(chan string)
	go producer(ch)
	consumer(ch)
}
```

### Closing Channels & Range Loops

- **Rule:** Only the sender should close a channel, never the receiver.
    
- Reading from a closed channel immediately returns the zero value of the type and `false` for the comma-ok idiom.
    


```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)
	ch <- 1
	ch <- 2
	ch <- 3
	close(ch) // Signal that no more values will be sent

	// Iterate over channel until closed
	for val := range ch {
		fmt.Println(val)
	}

	// Comma-ok idiom check
	v, ok := <-ch
	fmt.Printf("Value: %v, Open: %v\n", v, ok)
}
```

### The `select` Statement

The `select` statement lets a goroutine wait on multiple channel operations. It resembles a switch statement tailored for channels.


```go
package main

import (
	"fmt"
	"time"
)

func main() {
	ch1 := make(chan string)
	ch2 := make(chan string)

	go func() {
		time.Sleep(500 * time.Millisecond)
		ch1 <- "result from service A"
	}()

	go func() {
		time.Sleep(200 * time.Millisecond)
		ch2 <- "result from service B"
	}()

	// Select whichever channel responds first
	select {
	case res1 := <-ch1:
		fmt.Println("Received:", res1)
	case res2 := <-ch2:
		fmt.Println("Received:", res2)
	case <-time.After(1 * time.Second): // Timeout handler
		fmt.Println("Operation timed out")
	}
}
```

> [!TIP] Non-Blocking Select
> 
> Adding a `default` case to a `select` statement makes the check non-blocking. If no channels are ready, the default branch executes immediately.

## 7. Quick Reference Cheatsheet

- **Spawn Goroutine:** `go funcName()`
    
- **Wait for Goroutines:** Use `sync.WaitGroup` (`Add`, `Done`, `Wait`).
    
- **Prevent Data Races:** Run code with `go run -race`. Protect shared variables with `sync.Mutex`.
    
- **Communicate Between Goroutines:** Use channels (`make(chan Type)`).
    
- **Multiplex Operations:** Use the `select` statement with channels and timeouts.