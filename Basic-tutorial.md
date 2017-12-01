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

## `Record`s

As we said, a `collection` is a *key / value* store. This means that in principle we could use a `collection` as we would use an (unnecessarily slow) Go `map`.

As in any *key / value* store, data can be retrieved from a `collection` by providing a `key`. Let us try to retrieve to `Record`s, one for an existing `key` and one for a non-existing `key`. We can do that by

```Go
dog, dogerr := my_collection.Get([]byte("dog")).Record()
cat, caterr := my_collection.Get([]byte("cat")).Record()
```

Now, **attention!** Here one could expect `dogerr` to be `nil` and `caterr` to be some `Error` like: `Key not found`. You will notice, however, that *both* errors are `nil`. 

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

### `Record` getters

Along with `Match()`, a `Record` object offers two getters, namely:

```Go
fmt.Println(dog.Key()) // Byte representation of "dog"

dogvalues, err := dog.Values() // err will be non-nil only if you ask for Values() and Match() is false.

fmt.Println(dogvalues[0].(uint64)) // 6
fmt.Println(dogvalues[1].([]byte)) // Byte representation of "puppy"
```

**Notice the type assertions**: since each field can be of a different type, `Values()` returns a slice of `interface{}` that need type assertion to be used.

## `Proof`s

As we have seen in [[Collection as a black box]], a `collection` with state *s* storing a `Record` *r* can produce an *(s, r)* `Proof` that anyone can verify. A `collection` with state *s* that does not store a `Record` *r* can, provided with an *(s, r)* `Proof`, extend the set of `Record`s it stores to include *r*.

In this section we provide an overview on how to use `Proof`s, without any detail on their design. For further information, see [[Proofs]].

### `Get()`ting a `Proof`

Let us start again with an empty `collection` and an empty `verifier`. In this example, we will only have one `Stake64` field to improve readability. You can use what you have learned in the previous sections to generalize to a context with more than one field.

```Go
my_collection = EmptyCollection(Stake64{})
my_verifier = EmptyVerifier(Stake64{})
```

As we said, `my_collection` will store all its *provable `Record`s*, while `my_verifier` will (permanently) store no `Record`. However, the *state* of `my_collection` is identical to that of `my_verifier`, and corresponding to an empty set of *provable `Record`s*. 

Let us now `Get()` our first `Proof`:

```Go
proof, err := collection.Get([]byte("dog")).Proof()
```

Like `Record`s, `Proof`s are valid even if no association is found with the key provided, and like in the `Record` case,

```Go
fmt.Prinltn(proof.Match())
```

prints out `false`.

As we discuss in [[Proofs]], a key feature of `collection`s is that they can prove not only the existence of an association, but also its non-existence. In this case, `proof` proves that no `Record` with key `[]byte("dog")`  exists in the set of *provable `Record`s* that `my_collection` and `my_verifier` share.

### `Verify()`ing a `Proof`

Let us now feed `proof` to `my_verifier`:

```Go
if my_verifier.Verify(proof) {
	fmt.Println("Success!")
}
```

The above prints out `Success!`. `my_verifier` succesfully `Verify()`ed `proof` because:

 * It is consistent (each step of the proof is valid, for more information see [[Proofs]]).
 * It is an *(s, r)* `Proof`, where *s* is the state of *my_verifier*.

Calling `Verify()` on a `Proof` has not only the effect of returning `true` if the `Proof` is valid. It also serves the purpose to (sometimes temporarily) **extend** the knowledge of the `collection` that verifies it. Since it `Verify()`ed `proof`, `my_verifier` now stores the information needed to prove that `dog` is not among its set of *provable `Record`s*. 

Incidentally (see [[Manipulators]] further information) this is just enough information to use the `Add()` manipulator to add a new `Record` to `my_verifier`, with key `dog`.

Let us try this out. If we try:

```Go
proof, err = my_verifier.Get([]byte("dog")).Proof()
```

we get `err == nil`. We can also `Get()` a `Record`:

```Go
dog, dogerr := my_verifier.Get([]byte("dog")).Record()
```

Let us now try to use the same manipulator to `Add()` a record with key `dog` to both `my_collection` and `my_verifier`:

```Go
err = my_collection.Add([]byte("dog"), uint64(4)) // Success..
err = my_verifier.Add([]byte("dog"), uint64(4)) // .. and success!
```

It worked! Since it `Verify()`ed `proof`, `my_verifier` had temporarily stored enough information to be able to manipulate `dog`. `my_verifier` has autonomously recomputed a new *state*, whose set of *provable `Record`s* includes the association `dog -> 4`. 

If we now try:

```Go
proof, err = my_collection.Get([]byte("dog")).Proof()
```

we will successfully get a `proof`, now with `proof.Match() == true`. However, if we try the same on `my_verifier`:

```Go
proof, err = my_verifier.Get([]byte("dog")).Proof()
```

we get again the error `Record lies in an unknown subtree.`. This is due to the fact that a `verifier` is **configured** to not store permanently any `Record`. A `verifier` will *temporarily* store a `Record` only to allow manipulation.

After a manipulator is used on a `collection` (remember, a `verifier` *is* a `collection`), all the `Record`s that the `collection` is not configured to permanently store are **garbage collected**. See [[Scope]] for further information.

**Remark**: garbage collection is not performed if a transaction is ongoing. See [[Transactions]] for further information.

### `Serialize()`ing a `Proof`

As we have seen in [[Collection as a black box]], unlike `Record`s, `Proof`s are designed to be verified, and can be exchanged among non-trusted parties. In order to make it easy to exchange `Proof`s, a `collection` offers a `Serialize()` and a `Deserialize()` method:

```Go
buffer := collection.Serialize(proof) // A []byte that contains a representation of proof. This can be sent over any data channel.
proofagain, deserializeerr := collection.Deserialize(buffer) // It works, and you get proof again in proofagain
```