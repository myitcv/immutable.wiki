`immutableGen` is an [untyped Go generator](https://github.com/myitcv/gogenerate/wiki/Go-Generate-Notes) that generates immutable struct, slice and map types from templates. All such generated types "implement" a common immutable "interface" as well as providing functions and methods specific to the type (struct, map or slice). 

_Note we quoted use of the terms "implement" and "interface"; as you will see below, the "interface" described is Go interface presented as if the language, and interfaces in particular, supported [generics](https://en.wikipedia.org/wiki/Generic_programming). The authors are quite comfortable with the lack of generics in the language, we instead use this technique as a succinct way of documenting the behaviour of `immutableGen`_

## The common immutable "interface"

Immutable struct, slice and map types all implement the following "interface":

```go
type Immutable<T> interface {
    // Mutable indicates whether the receiver is mutable or not
    Mutable() bool
    
    // AsMutable returns a mutable copy of the receiver in case 
    // the receiver is immutable, or the receiver in case it is already
    // mutable
    AsMutable() *T

    // AsImmutable is used to mark the receiver as immutable. In the case
    // the receiver is already mutable, 
    // the receiver is immutable, or the receiver in case it is already
    // mutable
    AsImmutable(prev *T) *T

    WithMutable(func (t *T)) *T
    WithImmutable(func (t *T)) *T
}
```