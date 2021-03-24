
#### cli to run
```bash
> go run [filename]
```

#### Variable usage

basic type : int, string, bool
aggregate type : array, list, etc
interface type : func, 

```go
var (
  firstName, lastName string
)

// initialisation
var (
  firstName   = "John"
  lastName    = "Moe"
  age         = 23
)

// direct declaration
func main() {
  firstName, lastName, age := "John", "Moe", 23
}
```