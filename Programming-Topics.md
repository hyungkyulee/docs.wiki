```c#
```

## About C# (source : exercism)
**C# ** is a multi-paradigm, statically-typed programming language with object-oriented, declarative, functional, generic, lazy, integrated querying features and type inference.

**Statically-typed **means that identifiers have a type set at compile time--like those in Java, C++ or Haskell--instead of holding data of any type like those in Python, Ruby or JavaScript.

**Object-oriented ** means that C# provides imperative class-based objects with features such as single inheritance, interfaces and encapsulation.

**Declarative ** means programming what is to be done, as opposed to how it is done (a.k.a imperative programming) (which is an implementation detail which can distract from the domain or business logic).

**Functional ** means that functions are first-class data types that can be passed as arguments to and returned from other functions.

**Generic** means that algorithms are written in terms of types to-be-specified-later that are then instantiated, when needed, for the specific types provided as parameters.

**Lazy** (a.k.a "deferred execution") means that the compiler will put off evaluating an item until required. This lets one safely do weird stuff like operating on an infinite list--the language will only create the list up to the last value needed.

**Integrated Querying** means the language feature called LINQ "Language-Integrated Query", which enables lazy querying directly within the language, not only its own objects but, also, external data sources through formats such as XML, JSON, SQL, NoSQL DBs and event streams.

**Type inference** means that the compiler will often figure out the type of an identifier by itself so you don't have to specify it. Scala and F# both do this.

**Syntax** is similar to that of other C-style languages such as C, C++ and Java.

**.NET** is the managed environment within which C# runs, so you get access to the entire .NET ecosystem, including all packages on nuget.org. .NET used to be Windows-only but, with the release of .NET Core -- as well as Mono -- you can also use C# on Mac, Linux or Unix-based systems and on mobile platforms too.

**C#** also has features, amongst others, to make programming with multiple threads/processors, parallelisation, asynchrony, unmanaged code in a managed environment and language interoperability easier. It is developed and maintained by Microsoft, who provides the official documentation.

### OOP
#### Relationship
 - Collaboration : instance of non-related class can be used in another class to perform operation.
   For example, a domain class instance(e.g. Customer data) can be initialised and handed over to a repository class method (e.g, save) to do an operation.
 - Composition : it's called a 'has a' relation, and a class has a class property inside. (e.g. Customer class can have a Address class property)
 - 4 main pillars 
   - Abstraction : a group of related properties, methods, and other members are treated as a single unit or object.
   - Encapsulation : information hiding of the unnecessary details from type consumers
   - Inheritance : the ability to create new classes based on an existing class.
   - Polymorphism : have multiple classes that can be used interchangeably, even though each class implements the same properties or methods in different ways

#### Class Technic
 - List type property should initialised by constructor to avoid a null reference. 
 - base constructor can be initialised with a defined constructor with default parameter of the defined constructor and 'this'.
   e.g.
   ```c#
   public class Customer
   {
     public int CustomerId {get; private set;}
     public List<Address> AddressList {get;set;}

     public Customer(): this(0)
     {
     }
     
     public Customer(int cutstomerId)
     {
       CustomerId = customerId;
       AddressList = new List<Address>();
     }

   }
   ```
 - 


### Design Patterns
#### SOLID
 - Single Responsibility
 - Open/Close
 - Liskof Substitution
   - Objects of a superclass shall be replaceable with objects of its subclasses without breaking the application.
   - Interface can play a role to support this principle because an implementation of a specification of interface can be replaced without breaking a business logic.
   - e.g. Repository Interface to bind with the various database contexts.

 - Interface Segregation
 - Dependency Inversion

#### Factory Pattern
 - Factory 
   - we create object without exposing the creation logic to the client and refer to newly created object using a common interface.
   - In class-based programming, the factory method pattern is a creational pattern that uses factory methods to deal with the problem of creating objects without having to specify the exact class of the object that will be created.
   - Two main benefits
     1) have a builder class (or provider or wrapper) : if the class has many parameter, the factory class is useful to do the same instance creation repeatedly.
     2) manage easily a variation of different business logics : e.g. class CaculatorFactory() -> class PriceCalc() : ICalc or class SpecialOfferCalc() : ICalc
   - Factory class will return an interface of the related classes according to the business logic

#### Functional Programming
 - a programming paradigm
 - functional code tends to more concise, more predictable, and easier to test (But, more dense and impenetrable to new commers)
 - FP is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects.
 - declarative (expresses the logic of a computation without describing its control flow) rather than imperative (stateful)
 - Contrast with object oriented programming, where application state is usually shared and colocated with methods in objects
 - related meanings
   - Pure functions
   - Function composition
   - Avoid shared state
   - Avoid mutating state
   - Avoid side effects

 - where we are using functional programming??
   - function call in function
   - foreach : procedural vs map: functional
   - LINQ, Lambda, reaction function, etc

 - functional language : pascal, F#, LISP, etc

#### Declarative vs Imperative
With imperative programming, you tell the compiler what you want to happen, step by step.
For example, let's start with this collection, and choose the odd numbers:
```c#
List<int> results = new List<int>();
foreach(var num in collection)
{
    if (num % 2 != 0)
          results.Add(num);
}
```

With declarative programming, on the other hand, you write code that describes what you want, but not necessarily how to get it (declare your desired results, but not the step-by-step):
```c#
var results = collection.Where( num => num % 2 != 0);
```

Python example
```python
# Declarative
small_nums = [x for x in range(20) if x < 5]

# Imperative
small_nums = []
for i in range(20):
    if i < 5:
        small_nums.append(i)
```

### Scope
#### Access Modifiers
(* ref: https://www.dotnetbull.com/2013/10/public-protected-private-internal-access-modifier-in-c.html)
```text
                           Inside Assembly       |         Outside Assembly
                   with Inheritance | with Type  |  with Inheritance | with Type
public                    O               O      |         O               O
private                   X               X      |         X               X
protected                 O               X      |         O               X
internal                  O               O      |         X               X
protected internal        O               O      |         O               X
```

#### Security
 - which security approach is working on API between client machine and cloud server.

#### Multithread
 - how to protect multithreading?

#### email detection method



#### RESTful API
APIs built on the REST architecture, need to meet the follows:
 - A client-server architecture made up of clients, servers, and resources, with requests managed through HTTP.
 - Stateless client-server communication, meaning no client information is stored between get requests and each request is separate and unconnected.
 - Cacheable data that streamlines client-server interactions.
 - A uniform interface between components so that information is transferred in a standard form. This requires that:
   - resources requested are identifiable and separate from the representations sent to the client.
   - resources can be manipulated by the client via the representation they receive because the representation contains enough information to do so.
   - self-descriptive messages returned to the client have enough information to describe how the client should process it.
   - hypertext/hypermedia is available, meaning that after accessing a resource the client should be able to use hyperlinks to find all other currently available actions they can take.
 - A layered system that organizes each type of server (those responsible for security, load-balancing, etc.) involved the retrieval of requested information into hierarchies, invisible to the client.
 - Code-on-demand (optional): the ability to send executable code from the server to the client when requested, extending client functionality. 

 * Though the REST API has these criteria to conform to, it is still considered easier to use than a prescribed protocol like SOAP (Simple Object Access Protocol), which has specific requirements like XML messaging, and built-in security and transaction compliance that make it slower and heavier. In contrast, REST is a set of guidelines that can be implemented as needed, making REST APIs faster and more lightweight, with increased scalablity—perfect for Internet of Things (IoT) and mobile app development. 
 
#### React Lifecycle

#### Higher Order Function (HOF)
a higher-order function is a function that :
 - takes one or more functions as arguments (i.e. procedural parameters)
 - returns a function as its result.

```js
function repeat(n, fn, interval) {
    for (let i = 0; i < n; i = interval(i)) {
        fn(i);
    }
}
repeat(100, console.log, i => i === 0 ? ++i : i+i); // 0 1 2 4 8 16 32 64
```

```js
function fillArray(n, fn) {
    let array = [];
    for (let i = 0; i < n; i++) {
        array.push(fn(i));
    }
    return array;
}
const array = fillArray(7, (i) => `item${i}`);
console.log(array); // [ 'item0', 'item1', 'item2', 'item3', 'item4', 'item5', 'item6' ]
```

* Lambda function is an example of HOF, and HOF can extend to HOC(Higher Order Components in React)

#### Dependency Injection (DI)
dependency injection is a technique in which an object receives other objects that it depends on. These other objects are called dependencies. In the typical "using" relationship the receiving object is called a client and the passed (that is, "injected") object is called a service. The code that passes the service to the client can be many kinds of things and is called the injector. Instead of the client specifying which service it will use, the injector tells the client what service to use. The "injection" refers to the passing of a dependency (a service) into the object (a client) that would use it.

#### What'a the benefits of Modern Javascript


#### Generics
A technique for defining a data type using a variable.
Benefits :
 - can write a generalised resuable code with any data-type
 - can keep type-safe
* But, should not using 'generic' without reason because it will cause a confusion of readibility.

Usages :
 - in a class signature ```c# public class Duck<T> ```
 - in a method signature ```c# public T GetValue<T>(string sql, T defaultValue) ```
 -> any types on calling 
    ```c# 
    var duck1 = new Duck<bool>(); 
    var duck2 = new Duck<decimal>(); 
    ``` 

Generics can be constraint with Where keyword

#### Generic List
Array vs Generic List
 - strongly typed vs strongly typed
 - fixed length vs expandable
 - no add or remove vs add, insert, remove
 - multi-dimensional vs one-dimensional

Syntax : List<T> 
 - eg) List<string>, List<int>, ...

Usages
 - initialise ```c# var addressOptions = new List<string>(); ```
 - populating 
   ```c# 
   addressOptions.Add("door"); 
   addressOptions.Add("street"); 
   addressOptions.Insert(1, "address2"); 
   ```
 - removing ```c# addressOptions.Remove("address2") ```
 * remove will find and only remove the first item of items.
 - 

## SQL
### MSSQL Query
e.g. SQL Table Name : Users

#### Select
SELECT * from [a DbSet object]
```c#
DbSet<Users> db = new UserDbContext();
var users = db.Users.ToList();  
var users = db.Users.AsEnumerable();  => IEnumerable<User> (* client side memory operation)
var users = from user in db.Users     => IQueryable<User> (* server side memory operation)
  where user.UserId > 2
  select user;
```
 * 2types of Linq : 1) Query syntax, 2) method syntax.

```c#
var user = db.Users.First(u => u.Name == "Tom");
// Selectl
```


#### Insert
INSERT INTO [a DbSet object](param, param)
VALUES(param, param)
```c#
DbSet<Users> db = new UserDbContext();
db.Users.Add(new User {
  UserId = 2;
  UserName = "Tom";
});
db.SaveChanges(); // to commit
```

#### Update
UPDATE [a DbSet object] SET param='xxx' WHERE param='yyy'
```c#
DbSet<Users> db = new UserDbContext();
var user = new User {
  UserId = 2;
  UserName = "James";
};
db.Entity(user).State = EntityState.Modified;
db.SaveChanges(); // to commit
```

#### DELETE
DELETE FROM [a DbSet object] WHERE param='xxx'
e.g. DELETE FROM User WHERE UserId = 2;
```c#
DbSet<Users> db = new UserDbContext();
var user = new User { UserId = 2 };
db.Users.Remove(user);
db.SaveChanges();
```

## ReatJS
### Component Lifecycle
[Mount]
constructor()
static getDerivedStateFromProps()
render()
componentDidMount()

[Updating]
static getDerivedStateFromProps()
shouldComponentUpdate()
render()
getSnapshotBeforeUpdate()
componentDidUpdate()

[Unmount]
componentWillUnmount()

[Error Handling]
static getDerivedStateFromError()
componentDidCatch()

