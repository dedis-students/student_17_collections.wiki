This page provides a quick, hands-on overview on how to use the most basic functionalities of a `collection` in the form of a tutorial.

For more information on the design choices behind a `collection`, please refer to the [[Design|Home]] section of this Wiki. For a complete reference of its API, please refer to the GoDoc *(Work in Progress)*.

##### About code snippets

Multiple code snippets will appear throughout this page. Unless otherwise specified, they are to be intended as different lines of a single `.go` file. This means that objects defined in previous snippets will be used in later ones, and their value is assumed to be retained between snippets.

## Installation

To install this library, open a terminal and use `go get` to install it:

```bash
go get github.com/dedis/student_17_collections
```

Now the library is ready to import:

```go
import collections "github.com/dedis/student_17_collections"
```

(Note that from now on we will use `collections` as name for the package).

## Creating a `collection` and a `verifier`

We start by creating a `collection` and a `verifier` by

```go
my_collection := collections.EmptyCollection()
my_verifier := collections.EmptyVerifier()
```

`EmptyCollection()` and `EmptyVerifier()` return a `collection` and a `verifier`, both with empty set of *provable `Record`s*. Therefore, `my_collection` and `my_verifier` have now the same *state*.

`EmptyCollection()` and `EmptyVerifier()` accept a list of `Field`s. A `Field` defines a type of value. As we have seen in [[Collection as a black box]], a `collection` stores `Record`s in the form of *key / value* associations. The values that a `collection` associates to each key are determined by the `Field`s that are passed to its constructor.

As we have passed no argument to `EmptyCollection()` and `EmptyVerifier()`, `my_collection` and `my_verifier` don't associate any value to their keys. In other words, they behave like a set, not unlike a Go `map[string]struct{}` can be used to implement a set of `string`s.

You can define personalized `Field`s (see [[Custom fields]]), but some are offered out-of-the-box. Let us redefine `my_collection` and `my_verifier` to associate to each key a 64-bit amount of stake and some raw binary data:

```go
my_collection = collections.EmptyCollection(collections.Stake64{}, collections.Data{})
my_verifier = collections.EmptyVerifier(collections.Stake64{}, collections.Data{})
```

## Manipulators

The `Record`s in a `collection` can be altered using four **manipulators**:

 * `Add(key, values...)` to add a new record that associates `key` to `values...`. Note that `values...` **must** have a one-to-one correspondence with the `Field`s we provided in the constructor, so in this case we will have to provide an `uint64` and a `[]byte` (which are the value types for `Stake64` and `Data`, respectively).
 * `Remove(key)` to remove a record with a given `key`.
 * `Set(key, values...)`, which updates all the `values...` associated to a given `key`.
 * `SetField(key, field, value)`, which updates only the value number `field` associated to `key` and sets it to `value`.

In general, one or more manipulator calls will be wrapped into an `Update` object (which also carries proofs: this allows it to be verified and applied also on `collection`s that are not currently storing the records that are being altered, like a `verifier`, see [[Collection as a black box]] for more information).

For now, however, let us directly use the manipulators to add some `Record`s to `my_collection`:

```Go
my_collection.Add([]byte("ant"), uint64(6), []byte("insect")) // Adds an association between key "ant" and values 6 and "insect".
my_collection.Add([]byte("dog"), uint64(4), []byte{}) // Another record with empty data field.

my_collection.Remove([]byte("ant")) // Removes the record for "ant"

my_collection.Set([]byte("dog"), uint64(4), []byte("mammal")) // Note how you need to provide all fields to be set
my_collection.SetField([]byte("dog"), 1, []byte("puppy")) // Sets only the second field, i.e., the Data one.
```

Now `my_collection` contains one record that associates to `[]byte("dog")` the values `uint64(4)` and `[]byte("puppy")`.

### Errors

All manipulators return an `error` if something goes wrong. For example:

```go
err := my_collection.Add([]byte("dog"), uint64(55), []byte("lorem ipsum"))

if err != nil {
	fmt.Println(err)
}
```
Outputs `Key collision.`, since a record with key `[]byte("dog")` already exists in `my_collection`. 

#### Unknown subtrees

An `error` that all manipulators can return is `Applying update to unknown subtree. Proof needed.`. This happens when you try to manipulate a part of a `collection` that is not locally stored. Remember that, while the set of *provable `Record`s* a `collection` can store is uniquely determined by its *state*, a `collection` can store an arbitrary subset of them. In particular, as we said in [[Collection as a black box]], `verifier`s (permanently) store no association, so for example

```go
err = my_verifier.Add([]byte("myrecord"), uint64(65), []byte("This will never work."))

if err != nil {
	fmt.Println(err)
}
```

prints out `Applying update to unknown subtree. Proof needed.`. To manipulate `Record`s that are not stored by a `collection`, you first need to verify a `Proof` for those `Record`s. We will get to that later.

## `Record`s and `Proof`s

Now that we know how to add, remove and update records, we can discuss what makes a `collection` such a useful instrument: `Proof`s.

### `Get()`ting a `Record`

Before understanding `Proof`s, it is important to understand `Record`s. As we said, a `collection` is a *key / value* store. This means that in principle we could use a `collection` as we would use an (unnecessarily slow) Go `map`.

As in any *key / value* store, data can be retrieved from a `collection` by providing a `key`. Let us try to retrieve to `Record`s, one for an existing `key` and one for a non-existing `key`. We can do that by

```Go
dog, dogerr := my_collection.Get([]byte("dog")).Record()
cat, caterr := my_collection.Get([]byte("cat")).Record()
```

Now, **attention!** Here one could expect `dogerr` to be `Nil` and `caterr` to be some `Error` like: `Key not found`. You will notice, however, that *both* errors are `Nil`. 

When fetching a `Record`, not finding any association corresponding to a `key` is not considered an error: in fact, the retrieval process was completed successfully and no association was found. So both of the above calls will return a `Record` object and no error.

To find out if an association was found for keys `dog` and `cat` we can use `Match()`:

```Go
fmt.Println(dog.Match()) // true (found)
fmt.Println(cat.Match()) // false (not found)
```

As in the manipulators case, `Get()` returns an `Error` when a `collection` cannot determine if an association exists for the `key` provided because it is not storing the corresponding `Record`. For example a `verifier`, which does not permanently store any association, when queried as follows:

```Go
_, dogerr = my_verifier.Get([]byte("dog")).Record()
fmt.Println(dogerr)
```

prints out: `Record lies in an unknown subtree.`

#### `Record` getters

Along with `Match()`, a `Record` object offers two getters, namely:

```Go
fmt.Println(dog.Key()) // Byte representation of "dog"

dogvalues, err := dog.Values() // err will be non-Nil only if you ask for Values() and Match() is false.

fmt.Println(dogvalues[0].(uint64)) // 6
fmt.Println(dogvalues[1].([]byte)) // Byte representation of "puppy"
```

**Notice the type assertions**: since each field can be of a different type, `Values()` returns a slice of `interface{}` that need type assertion to be used.

#### `Record`s are assertions

Before moving on to `Proof`s, it is important underline what a `Record` is. 

A `Record` is just a structure that wraps the result of a query on a `collection`. A `Record` object says, for example: "there is an association in this `collection` with key `dog` and values `4` and `puppy`", or: "there is no association in this `collection` with key `cat`". 

You can **trust** that information only because it was generated locally, by a computer that runs your software and has a copy of the `collection` you queried. However, `Record`s cannot be trusted per se: they represent an assertion that should not be trusted, e.g., if generated by an untrusted third party.
