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
 * Arrays of bytes of fixed size.
 * Slices of bytes of arbirary size.
 * Arrays of slices of bytes of arbitrary size (the number of `Field`s in a `collection` is fixed, while the length of each `value` can vary).

**Remark**: the cryptographic hash function **`SHA256`** is used to compute all the hashes in the `collections` library.

 * Boolean values are hashed as follows:
   + Boolean value `false` is hashed as `uint8(0)`.
   + Boolean value `true` is hashed as `uint8(1)`.
 * An array of bytes of fixed size is hashed as-is.
 * A slice of bytes (`[]byte`) is hashed by:
   + Hashing the 64 bit encoding of its size in **big endian format**.
   + Hashing its content.
 * An array of slices of bytes of arbitrary size is hashed by sequentially hashing each slice in the array. The previous point defines how each slice is hashed.

### Labeling nodes

#### Internal nodes

The `label` of an internal node is computed by hashing in sequence:

 * `uint8(0)` (corresponding to the boolean value `false`).
 * For each `[]byte value` in the internal node:
   + The 64 bit, big endian encoding of `len(value)`.
   + `value`.
 * The label of the left child of the node.
 * The label of the right child of the node.

#### Leaves

The `label` of a leaf is computed by hashing in sequence:

 * `uint8(1)` (corresponding to the boolean value `true`).
 * The 64 bit, big endian encoding of `len(key)`.
 * `key`.
 * For each `[]byte value` in the leaf:
   + The 64 bit, big endian encoding of `len(value)`.
   + `value`.