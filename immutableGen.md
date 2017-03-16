`immutableGen` is an [untyped Go generator](https://github.com/myitcv/gogenerate/wiki/Go-Generate-Notes) that generates immutable struct, slice and map types from templates. All such generated types "implement" a common immutable "interface" as well as providing functions and methods specific to the type (struct, map or slice). 

_Note we quoted use of the terms "implement" and "interface"; as you will see below, the "interface" described is a Go interface presented as if the language, and interfaces in particular, supported [generics](https://en.wikipedia.org/wiki/Generic_programming). The authors are quite comfortable with the lack of generics in the language, we instead use this technique as a succinct way of documenting the behaviour of `immutableGen`_

## The common immutable "interface"

Immutable struct, slice and map types all "implement" the following "interface":

```go
type Immutable<T> interface {

    // Mutable indicates whether the receiver is mutable or not
    Mutable() bool
    
    // AsMutable returns a mutable copy of the receiver in case 
    // the receiver is immutable, or the receiver in case it is already
    // mutable
    AsMutable() *T

    // AsImmutable is used to mark the receiver as immutable. The receiver
    // is marked immutable based on whether prev is immutable or not; in
    // case prev is immutable (or nil is provided), then the receiver is 
    // marked immutable. Otherwise the receiver is left in its current state.
    // In either case the receiver is returned
    AsImmutable(prev *T) *T

    // WithMutable returns the receiver if the receiver is mutable after
    // calling the provided anonymous function on it.
    // If the receiver is immutable, an immutable copy of the receiver is
    // returned also after calling the provided function on it.
    WithMutable(func (t *T)) *T

    // 
    WithImmutable(func (t *T)) *T

}
```

## Immutable structs

Taking the following as a simple example:

```go
type _Imm_Banana struct {
	Name string
        Ccy *core.Ccy
}
```

For each field in this template, with name `N` and type `X`, the generated immutable struct "implements" the following interface:

```go
type ImmutableStructField<T, X> interface {
    
    // N returns the property.
    N()

    // SetN returns a mutable instance of T if the receiver is mutable
    // with the property set to x.
    // If the receiver is immutable, Set returns an immutable copy
    // with the updated property. 
    SetN(x X) *T
}
```

## Immutable slices

```go
type ImmutableSlice<T, V> interface {

    // NewT returns an immutable slice containing the provided elements.
    NewT(s ...V) *T

    // NewTLen returns an immutable slice with length l.
    NewTLen(l int) *T

    // Len returns the length of the immutable slice.
    Len() int
 
    // Get returns the value at index i from the immutable slice.
    Get(i int) V

    // Set returns a mutable slice including the new entry for
    // value v at index i if the receiver is mutable.
    // If there already is an entry at index i, this is overwritten.
    // If the receiver is immutable, Set returns an immutable copy
    // of the receiver with the new entry included. 
    Set(i int, v V) *T

    // Range .....
    // Safe to use in for .. : range, but also as variadic to append
    Range() []V

    // Append returns a mutable slice including all values v
    // appended if the receiver is mutable.
    // If the receiver is immutable, Append returns an 
    // immutable copy of the receiver with the new entries appended. 
    Append(v ...V) *T

    // AppendSlice returns a mutable slice including all entries
    // of v appended if the receiver is mutable. 
    // If the receiver is immutable, AppendSlice returns an 
    // immutable copy of the receiver with the new entries appended. 
    AppendSlice(v T) *T

    // ToSlice returns a regular slice copy of the immutable slice
    ToSlice() []V
}
```


## Immutable maps

```go
type ImmutableMap<T, K, V> interface {

    // NewT returns an immutable map with capacity 0
    // if there are no arguments. 
    // Where inits is non-empty, the initialisation of the immutable
    // map has the effect of applying each of the anonymous 
    // functions supplied to the immutable map in sequence
    // before returning it.
    NewT (inits ...func(m *T)) *T

    // NewTMapCap returns an immutable map with
    // capacity l.
    NewTMapCap(l int) *T

    // Len returns the length of the underlying map.
    Len() int

    // Get returns the value for k if it is in the immutable map,
    // as well as true to signify that it is.
    // if k is not in the map, Get will return (nil, false).
    Get(k *K) (V, bool)

    // Set returns a mutable map including the new entry
    // for key k and value v if the receiver is mutable.
    // If the map already has an entry for k, this is overwritten.
    // If the receiver is immutable, Set returns an immutable
    // copy of the receiver with the new entry for key k and
    // value v included.
    Set(k *K, v *V) *T

    // Del returns an immutable map with the the entry for k removed
    // if it existed in the map.
    // If there is no entry for k, the receiver is returned without
    // changing its mutability.
    // If there is an entry and the receiver is mutable, Del returns
    // the receiver with entry v for key k removed.
    // If there is an entry and the receiver is immutable, Del
    // returns an immutable copy of the receiver with with entry
    //  v for key k removed.
    Del(k *K) *T

    // Range 
    Range() map[K]V

    // ToMap returns a regular map copy of the immutable Map
    ToMap() map[K]V
}
```

## Best practice

Please see https://dev-int.modelogiq.com/common/x/blob/master/g/example/example.go