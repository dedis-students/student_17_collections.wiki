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
 * A set of `values...` determined by the `Field`s of the `collection`. See [[Values and navigation]] for further information about values on internal nodes.

The `label` of an internal node is computed by hashing together:

 * The boolean value `false`, signifying that the node is not a leaf.
 * Its `values`.
 * The `label` of its left child.
 * The `label` of its right child.

See [[Values and navigation]] for information on how the `values` of an internal node are computed, given the `Field`s of a `collection`, from the `values` of its children.

### Leaf

A **leaf** has no children, and it stores one `Record` in the form of an association `key -> values...`.

Its members include:

 * A `label`.
 * The `key` of the association.
 * The `values...` corresponding to `key`.

The `label` of a leaf is computed by hashing together:

 * The boolean value `true`, signifying that the node is a leaf.
 * Its `key`.
 * Its `values`.

### Placeholder leaf

A **placeholder leaf** has no children and it stores no `Record`. A placeholder leaf is just a special type of leaf, where `key` is an empty string and `values` always form an empty set. Note how the `label` of a placeholder leaf is always a constant.

### Unknown

An **unknown node** has no children and no member except for a `label`. It represents one or more nodes whose content is not stored by the `collection`. An unknown node can be obtained:

 * From an internal node, by dropping its values and all the nodes that are under it.
 * From a leaf, by dropping its key and its values.
 * From a placeholder leaf, by dropping its (empty) key and values.

An unknown node can be securely restored to being either an internal node, a leaf or a placeholder leaf using a **node dump** (see [[Proofs]] for more information).

## Paths

As we said in the previous section, a `Record` is stored in a leaf in a Merkle tree. As we discuss in more in depth [[Paths]], **where** leaves are placed in the tree is of critical importance to their retrieval and manipulation. Indeed, given a set of *provable `Records`* (see [[Collection as a black box]]), the tree representing them should be uniquely determined. 

In order to do so, we define a **path** as a sequence of adjacent nodes in a tree that starts from the root and ends in a leaf. It is easy to see that a *path* can be easily encoded in the bits of a binary string: starting from the root, we can translate `0` to `navigate to the left child` and `1` to `navigate to the right child` until we reach a leaf.

Paths enable us to uniquely determine where a leaf storing a `Record` should be placed:

 * A leaf storing an association `key -> values...` always lies on the *path* defined by the bit expansion of the hash of `key` (**and `key` alone**).
 * An internal node cannot have as children:
   * A leaf and a placeholder leaf.
   * Two placeholder leaves.

In [[Paths]] we discuss more in depth why the two rules above uniquely position every key within each tree. Intuitively, the first rule allows us to navigate to the `Record` storing an association by computing the hash of its key and traversing the tree accordingly. The second rule ensures that the tree is maximally compact, i.e., that the tree minimizes the total number of nodes.

## Examples

### Full tree

Let us consider an example scenario, where we want to store in a `collection` with one `Data` field (see [[Basic tutorial]] for more information) the following associations: `cat -> four`, `spider -> eight`, `chicken -> two`, `ant -> six` and `snake -> zero`.

We can then compute the hash of each key, and translate it to a path:

|Key       | Hash (hex) | Hash (bin)              | Path                  |
|----------|------------|-------------------------|-----------------------|
|`cat`     | `c7580f..` | `1100 0011 0101 1000..` | ⇘⇘⇙⇙ ⇙⇙⇘⇘ ⇙⇘⇙⇘ ⇘⇙⇙⇙.. |
|`spider`  | `09d063..` | `0000 1001 1101 0000..` | ⇙⇙⇙⇙ ⇘⇙⇙⇘ ⇘⇘⇙⇘ ⇙⇙⇙⇙.. |
|`chicken` | `33cd78..` | `0011 0011 1100 1101..` | ⇙⇙⇘⇘ ⇙⇙⇘⇘ ⇘⇘⇙⇙ ⇘⇘⇙⇘.. |
|`ant`     | `3a236f..` | `0011 1010 0010 0011..` | ⇙⇙⇘⇘ ⇘⇙⇘⇙ ⇙⇙⇘⇙ ⇙⇙⇘⇘.. |
|`snake`   | `6d717f..` | `0110 1101 0111 0001..` | ⇙⇘⇘⇙ ⇘⇘⇙⇘ ⇙⇘⇘⇘ ⇙⇙⇙⇘.. |

**Remark: the hashes in the table might not correspond to actual hashes in the code: the topology of the tree could therefore be different in a real `collection`. This is to be intended just as an example.**

If we apply the rules defined in the previous section by placing each `Record`-storing leaf on the path defined by the hash of its key and minimizing the size of the tree, we obtain the following topology:

![tree](https://github.com/dedis/student_17_collections/blob/develop/assets/images/tree.png "Collection tree")

In the image above, internal nodes are represented in blue, leaves are represented in green, and placeholder leaves are represented in yellow. In this example is no unknown node. Values in internal nodes have been omitted for simplicity (`Data` values in internal nodes are always empty, see [[Fields]]). 

Note how:

 * Placeholder leaves are used to ensure that internal nodes always have exactly two children.
 * A placeholder leaf is never a sibling of a leaf or a placeholder leaf.
 * Each association is stored in a leaf that lies on a path determined by the bit expansion of the hash of its key.

### Sharding by pruning

As we have seen in [[Collection as a black box]] and [[Basic tutorial]], while its *state* (which we now know to be the label of the root of its Merkle tree) uniquely defines its set of *provable `Record`s*, a `collection` is free to store an arbitrary subset of them.

This is achieved using *unknown nodes*. As we have seen before, an *unknown node* can be obtained by removing values, keys and descendants from a node, retaining only its label. While this obviously results in a loss of information (some `Record`s might no longer be accessible by the `collection`), the consistency of the Merkle tree is preserved.

Following from the previous example, a `collection` willing to store only the associations for `cat` and `snake` can replace node `(2, 0)` with an unknown node:

![unknown](https://github.com/dedis/student_17_collections/blob/develop/assets/images/unknown.png "A tree with unknown node")

In the image above, unknown nodes are represented in red. Note how all the labels that are still present are left unchanged (`Hroot` and `H[2][0]` among them). The above tree:

 * Has the same set of *provable `Record`s* as before.
 * Can correctly navigate to (and prove, see [[Proofs]]) the `Record`s for `cat` and `snake`.
 * Cannot navigate to any node under `(2, 0)`, and in particular to the leaves storing the `Record`s for `spider`, `chicken` and `ant`. In the code, an attempt to navigate through an *unknown node* results in the error `Record lies in an unknown subtree.` (that we have encountered in [[Basic tutorial]]).