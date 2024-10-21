# DependencyInjectionToolkit

Welcome to the DependencyInjectionToolkit Wiki! This toolkit simplifies the use of dependency injection and factory patterns in .NET applications.

## Table of Contents
- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

# Overview

DependencyInjectionToolkit is a .NET library that simplifies the use of dependency injection and factory patterns in your code. It offers helpers that allow you to register and create services with different implementations and scopes easily.

## Features
- Simplified service registration
- Support for multiple implementations
- Scoped, transient, and singleton lifetimes
- Integration with .NET Standard 2.0 and .NET 6

# Installation

To install DependencyInjectionToolkit, you can use the NuGet Package Manager or the .NET CLI.

## NuGet Package Manager

```bash
Install-Package DependencyInjectionToolkit -Version 2.1.0
```

## .NET CLI

```bash
dotnet add package DependencyInjectionToolkit --version 2.1.0
```

# Usage

## Usage

To use DependencyInjectionToolkit, follow these steps:

1. **Mark the classes that you want to register as services with the AddService attribute**. You can specify the lifetime (Transient, Scoped, or Singleton) and the interfaces that the class implements as parameters. For example:

```cshape
using DependencyInjectionToolkit.DependencyInjection.Register.Service;
// This will register the TestServiceB class as a scoped service that implements the ITestService interface 
[AddService(FactoryScope.Scope)] 
public class TestServiceB : ITestService 
{ 
    public void DoSomething() 
    { 
        Console.WriteLine("TestServiceB did something"); 
    } 
}
```

2. **Use the ServiceRegistry class to scan your assembly for classes with the AddService attribute and register them as services in the IServiceCollection**. For example:

```cshape
using DependencyInjectionToolkit.DependencyInjection; 
using Microsoft.Extensions.DependencyInjection;
var services = new ServiceCollection(); 
services.Initialize(); // This is an extension method that will register all the services marked with AddService attribute
```

3. **Registering services using AddFactory method**.

```cshape
// Create an IServiceCollection 
var services = new ServiceCollection();
// Initialize the factory 
services services.Initialize();
// Add a service of type SomeInterface with the implementation type SomeImplementation using a scoped lifetime 
services.AddFactory<SomeInterface, SomeImplementation>(FactoryScope.Scope);
// Add another service of type SomeInterface with the implementation type AnotherImplementation using a scoped lifetime 
services.AddFactory<SomeInterface, AnotherImplementation>(FactoryScope.Scope);
// Add a service of type AnotherClass using a transient lifetime 
services.AddFactory(FactoryScope.Transient);
```

4. **Use the Factory<T> class to create instances of the service type T with a specific implementation type**. You can resolve the factory from the service provider and call its Create<I> method, where I is the implementation type. For example:

```cshape
using DependencyInjectionToolkit.DependencyInjection.Factory; using Microsoft.Extensions.DependencyInjection;
var serviceProvider = services.BuildServiceProvider(); 
var factory = serviceProvider.GetRequiredService<IFactory>(); 
var service = factory.Create();
// This will create an instance of TestServiceB class that implements ITestService interface 
service.DoSomething();
```

5. **Use the registered services without using factories if you don't need to create instances with different implementations at runtime**. You can simply resolve or inject them using their interface types. For example:

```cshape
using Microsoft.Extensions.DependencyInjection;
var serviceProvider = services.BuildServiceProvider(); 
var service = serviceProvider.GetRequiredService(); // This will resolve an instance of TestServiceB class that implements ITestService interface 
service.DoSomething();
```
Or you can inject an instance of TestServiceB class into your classes using constructor injection. For example:

```cshape
public class Test 
{ 
    private readonly ITestService _service;
    public Test(ITestService service)
    {
        _service = service; // This will inject an instance of TestServiceB class that implements ITestService interface
    }
        
    public void Execute()
    {
        _service.DoSomething();
    }
}
```

### Real-World Example

Here is a complete example based on the provided context:

```cshape
using System; 
using DependencyInjectionToolkit.DependencyInjection; 
using DependencyInjectionToolkit.DependencyInjection.Factory; 
using DependencyInjectionToolkit.DependencyInjection.Register.Service; 
using Microsoft.Extensions.DependencyInjection;
namespace ConsoleTest 
{ 
    public interface ITestService 
    { 
        void DoSomething(); 
    }
    [AddService(FactoryScope.Scope)]
    public class TestServiceB : ITestService
    {
        public void DoSomething()
        {
            Console.WriteLine("TestServiceB did something");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            var services = new ServiceCollection();

            // Initialize the factory services
            services.Initialize();

            Console.WriteLine("Start");

            var serviceProvider = services.BuildServiceProvider();

            var factory = serviceProvider.GetRequiredService<IFactory<ITestService>>();
            var serviceB = factory.Create<TestServiceB>();
            serviceB.DoSomething();
        }
    }
}
```

# Contributing

We welcome contributions to the DependencyInjectionToolkit project!

## How to Contribute
1. Fork the repository
2. Create a new branch (`git checkout -b feature-branch`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some feature'`)
5. Push to the branch (`git push origin feature-branch`)
6. Open a Pull Request

## Code of Conduct
Please read our [Code of Conduct](https://github.com/bugzyGeek/DependencyInjection.Toolkit/blob/main/CODE_OF_CONDUCT.md) before contributing.

# License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/bugzyGeek/DependencyInjection.Toolkit/blob/master/LICENSE.txt) file for details.
