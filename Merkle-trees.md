In this page we focus on how `Record`s in the form of *key / value* associations are stored by a `collection`, discuss how `Record`s can be retrieved, and describe how **sharding** is performed. 

In order to improve readability and modularity, we will **not** delve in the choices that motivated this design. You will find links to in-depth pages motivating each design choice as the various components of this data structure are introduced.

For more introductory information about `collection`s in general, please refer to [[Collection as a black box]]. For an overview on how to use the `collections` library, please go to [[Basic tutorial]].

## Overview

As we said in [[Collection as a black box]], a `collection` is a set of `Record`s in the form of *key / value* associations, with the property that if `record1 = [key1 -> values1...]` and `record2 = [key2 -> values2...]` are in the same `collection`, then `key1 != key2`.

A `collection` stores `Record`s as follows:

 * A `Record` is stored in an object that includes a `key` and zero or more `values`, depending on the `Field`s of the `collection` (see, e.g., [[Basic tutorial]] for more information).
 * Each `Record` is stored on a distinct leaf of a [Merkle tree](https://en.wikipedia.org/wiki/Merkle_tree). 
 * The leaf storing a `Record` `[key -> values...]` lies on a **path** determined by the bit expansion of the hash of **`key`**, and **independent of `values`**.
 * A `Record` for `key` is retrieved and manipulated by traversing the tree along the *path* determined by `key` until a leaf is encountered.
 * The *state* of a `collection` is the **label** of the **root** of its corresponding Merkle tree.

## Types of node

The tree storing a `collection` is made by four types of **nodes**: **internal**, **leaf**, **placeholder leaf** and **unknown**, that we describe here. Each node has a **label**, whose value is given by the hash of a set of values determined by the type of the node.

### Internal

An **internal node** has always **exactly** two children (namely, a *left* and a *right* one). The **root** is always an internal node. An internal node does not store any `Record`.

Its members include:

 * A `label`.
 * A set of `values...` determined by the `Field`s of the `collection`.

The `label` of an internal node is computed by hashing together:

 * A boolean value `false`, signifying that the node is not a leaf.
 * Its `values`.
 * The `label` of its left child.
 * The `label` of its right child.