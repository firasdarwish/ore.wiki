# Using `Creator[T]` in Ore

**Ore** introduces the concept of `Creator[T]`, an interface designed to facilitate the dynamic creation and initialization of components within the Dependency Injection (DI) container. This guide will walk you through the various ways of using `Creator[T]` to register and instantiate components in your Go applications.

## What is `Creator[T]`?

`Creator[T]` is an interface with a single method: `New(context.Context) (T, context.Context)`. It defines a contract for types that can create and return instances of a specific type `T`.

### Example:

```go
package main

import (
	"context"
	"github.com/firasdarwish/ore"
)

// Example Service
type MyService interface {
	DoSomething()
}

// Implementation using Creator[T]
type MyServiceImpl struct{}

func (m *MyServiceImpl) DoSomething() {
	// Implementation logic here
}

// Creator implementation for MyService
type MyServiceCreator struct{}

// IMPORTANT
func (c *MyServiceCreator) New(ctx context.Context) (MyService, context.Context) {
	return &MyServiceImpl{}, ctx
}

func main() {
	// Register using Creator[T]
	ore.RegisterLazyCreator[MyService](ore.Scoped, &MyServiceCreator{})

	// Retrieve the Service
	myService, ctx := ore.Get[MyService](context.Background())
	myService.DoSomething()
}
```

In this example, `MyServiceCreator` implements `Creator[MyService]`. The `New` method is responsible for creating and returning an instance of `MyService`. The instance of `MyServiceCreator` is then registered with `ore.RegisterEagerCreator[MyService]`, indicating that it should be instantiated eagerly.

## Ways to Use `Creator[T]`

### 1. Lazy Initialization

Lazy initialization allows the component to be created and registered only when it is requested.

```go
ore.RegisterLazyCreator[MyService](ore.Singleton, &MyServiceCreator{})
```

In this example, `ore.Singleton` specifies that only one instance of `MyService` will be created and reused throughout the application.

### 2. Scoped Initialization

Scoped initialization ties the component's lifecycle to a specific context or scope.

```go
ore.RegisterLazyCreator[MyService](ore.Scoped, &MyServiceCreator{})
```

In this case, the `MyService` instance will be created once per scope and reused within that scope.

## Combining `Creator[T]` with Other Features

### 1. Lazy Initialization with Context

You can use lazy initialization with a context to create components only when needed.

```go
ore.RegisterLazyCreator[MyService](ore.Scoped, &MyServiceCreator{})
myService, ctx := ore.Get[MyService](context.Background())
```

### 2. Keyed Services with `Creator[T]`

For scenarios where you have multiple implementations of the same interface, you can use keyed services with `Creator[T]`.

```go
ore.RegisterLazyCreator[MyService](ore.Singleton, &MyServiceCreator{}, "myServiceKey")
```

Retrieve using the key:

```go
myService, ctx := ore.Get[MyService](context.Background(), "myServiceKey")
```

## Conclusion

`Creator[T]` provides a powerful mechanism for flexible and dynamic component creation within the Ore DI container. Whether you need eager or lazy initialization, or scoped instances, `Creator[T]` allows you to design your components' lifecycles based on your application's specific requirements. Explore these techniques and choose the one that aligns with your design principles and application needs.