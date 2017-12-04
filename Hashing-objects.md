This page is a follow-up of [[Merkle trees]], providing additional information on how labeling of nodes in a Merkle tree is implemented in a `collection`. The content of this page is not necessary to understand the general design principles of `collection`s, and should be read for implementation and code review purposes.

For more information on how Merkle trees are used to implement a `collection`, see [[Merkle trees]]. For a quick introduction on how to use `collection`s, see [[Basic tutorial]].

## Hashing protocol

### Labels

In [[Merkle trees]] we defined three types of node (*internal*, *leaf* and *placeholder leaf*), whose **`label`** is computed by hashing:

 * For an **internal node**, the boolean value `false`, the `values` of the node, and the `label`s of its children.
 * For a **leaf** (a placeholder leaf is just a leaf with empty key and values, see [[Merkle trees]]), the boolean value `true`, the `key` and the `values` of the leaf.

As we discussed in [[Basic tutorial]], each `collection` is created with a set of `Field`s, and each `Record` has a `value` corresponding to each `Field`. As we will see in [[Values]], a `value` is encoded in the Merkle tree as a slice of bytes. The `values` member in a node is therefore of type `[][]byte`.

### Hashing protocol

In order to successfully compute the label of a node, we therefore need a protocol to compute the hash of:

 * Boolean values.
 * Slices of bytes.
 * Fixed-size slices of bytes of arbitrary size (the number of `Field`s in a `collection` is fixed, while the length of each `value` can vary).