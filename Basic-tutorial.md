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