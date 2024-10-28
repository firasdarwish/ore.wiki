# Using Initializer (Anonymous Function) in Ore

**Ore** introduces the concept of an `Initializer`, an anonymous function that defines how to create and initialize a component. This guide will walk you through the various ways of using an `Initializer` to register and instantiate components in your Go applications within the Dependency Injection (DI) container.

## What is an `Initializer`?

An `Initializer` is an anonymous function with the signature `(context.Context) (T, context.Context)`, where `T` is the type of the component to be initialized. It allows you to define how to create and return instances of a specific type.

### Example:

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

// Implementation using an anonymous function (Initializer)
type MyServiceImpl struct{}

func (m *MyServiceImpl) DoSomething() {
	fmt.Println("Doing something!")
}

func main() {
	// Register using an anonymous function (Initializer)
	ore.RegisterLazyFunc[MyService](ore.Singleton, func(ctx context.Context) (MyService, context.Context) {
		return &MyServiceImpl{}, ctx
	})

	// Retrieve the Service
	myService, ctx := ore.Get[MyService](context.Background())
	myService.DoSomething()
}
```

In this example, the `RegisterLazyFunc` method is used to register an anonymous function that creates and returns an instance of `MyService` when the service is requested.

## Ways to Use `Initializer`

### 1. Lazy Initialization

Lazy initialization allows the component to be created and registered only when it is requested.

```go
ore.RegisterLazyFunc[MyService](ore.Singleton, func(ctx context.Context) (MyService, context.Context) {
    return &MyServiceImpl{}, ctx
})


ore.RegisterLazyFunc[MyService](ore.Scoped, func(ctx context.Context) (MyService, context.Context) {
    return &MyServiceImpl{}, ctx
})



ore.RegisterLazyFunc[MyService](ore.Transient, func(ctx context.Context) (MyService, context.Context) {
    return &MyServiceImpl{}, ctx
})
```


In this case, the `MyService` instance will be created once per scope _(context.Context)_ and reused within that scope.

## Combining `Initializer` with Other Features

### 1. Lazy Initialization with Context

You can use lazy initialization with a context to create components only when needed.

```go
ore.RegisterLazyFunc[MyService](ore.Singleton, func(ctx context.Context) (MyService, context.Context) {
    return &MyServiceImpl{}, ctx
})


myService, ctx := ore.Get[MyService](context.Background())

myService, ctx = ore.Get[MyService](ctx)

myService, ctx = ore.Get[MyService](ctx)
```

### 2. Keyed Services with `Initializer`

For scenarios where you have multiple implementations of the same interface, you can use keyed services with `Initializer`.

```go
ore.RegisterLazyFunc[MyService](ore.Singleton, func(ctx context.Context) (MyService, context.Context) {
    return &MyServiceImpl{}, ctx
}, "myServiceKey")
```

Retrieve using the key:

```go
myService, ctx := ore.Get[MyService](context.Background(), "myServiceKey")
```

## Conclusion

Using `Initializer` provides a flexible and concise way to define the creation and initialization of components within the Ore DI container. Whether you need eager or lazy initialization, or scoped instances, `Initializer` allows you to design your components' lifecycles based on your application's specific requirements. Explore these techniques and choose the one that aligns with your design principles and application needs.