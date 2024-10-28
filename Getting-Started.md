# Getting Started with Ore

Welcome to **Ore**, a lightweight and flexible Dependency Injection (DI) container for Go. This guide will walk you through the steps to get started with Ore and demonstrate how to use it in your Go applications.

## Installation

To begin using Ore, you need to install the package. Open your terminal and run the following command:

```bash
go get -u github.com/firasdarwish/ore
```

This command will download and install the Ore package, making it ready for use in your Go projects.

## Importing Ore

Once the installation is complete, you can import Ore into your Go code:

```go
import "github.com/firasdarwish/ore"
```

Now, you're ready to leverage the power of Ore in your project.

## Basic Usage

### 1. **Registering Components:**

Before using Ore to manage dependencies, you need to register your components. Components can be interfaces and their corresponding implementations.

```go
// Example Service
type MyService interface {
    DoSomething()
}

// Implementation
type MyServiceImpl struct{}

func (m *MyServiceImpl) DoSomething() {
    // Implementation logic here
}

// Register the Service
ore.RegisterLazyFunc[MyService](ore.Singleton, func(ctx context.Context) (MyService, context.Context) {
    return &MyServiceImpl{}, ctx
})
```

In this example, we register `MyServiceImpl` as a singleton. You can register different lifetimes such as `ore.Singleton`, `ore.Transient`, or `ore.Scoped` based on your application's needs.

### 2. **Retrieving Components:**

Once registered, you can retrieve your components from the Ore container.

```go
// Retrieve the Service
myService, ctx := ore.Get[MyService](context.Background())
myService.DoSomething()
```

### 3. **Complete Example:**

Here is a complete example that demonstrates the basic usage of Ore:

```go
package main

import (
	"context"
	"fmt"
	"github.com/firasdarwish/ore"
)

// Example Service
type MyService interface {
	DoSomething()
}

// Implementation
type MyServiceImpl struct{}

func (m *MyServiceImpl) DoSomething() {
	fmt.Println("Doing something!")
}

func main() {
	// Register the Service
	ore.RegisterLazyFunc[MyService](ore.Singleton, func(ctx context.Context) (MyService, context.Context) {
		return &MyServiceImpl{}, ctx
	})

	// Retrieve the Service
	myService, ctx := ore.Get[MyService](context.Background())
	myService.DoSomething()
}
```

## Conclusion

With these simple steps, you've successfully started using Ore for dependency injection in your Go project. Explore the documentation and examples to unlock the full potential of Ore for managing dependencies, promoting modularity, and building scalable and maintainable Go applications.