This page is a follow-up of [[Merkle trees]], providing additional information on the design choice behind the organization of the leaves in a `collection` Merkle tree. The content of this page is not necessary to understand the general design principles of `collection`s, and should be read for design review purposes.

For more information on how Merkle trees are used to implement a `collection`, see [[Merkle trees]]. For a quick introduction on how to use `collection`s, see Basic tutorial.

## Unstructured Merkle tree

In [[Merkle trees]], we discussed how `collection`s store `Record`s on the leaves of a Merkle tree. In order to better explain the choice to force each `Record` along a path determined by the bit expansion of the hash of its key, we will describe a strawman solution that doesn't implement any path forcing and discuss its shortcomings.

Here we use the same example as in [[Merkle trees]], where we want to store the associations `cat -> four`, `spider -> eight`, `chicken -> two`, `ant -> six` and `snake -> zero`. Using a basic Merkle tree approach, we could store each `Record` in a leaf of a balanced, unstructured Merkle tree as follows:

![naivetree](https://github.com/dedis/student_17_collections/blob/develop/assets/images/naivetree.png "Naive Merkle tree approach")

Now, consider an example scenario where:

 * Alice has a full copy of the above `collection`.
 * Bob only has a `verifier`, i.e., it only knows the label of the root of the tree stored by Alice.

Bob can query Alice for a `Record`. Assume, for example, he can ask for the `Record` associated to the key `ant`. As in a classical Merkle tree paradigm, Alice can send the following **Merkle proof** (for more details, see [[Proofs]]):

```
[
   (H[1][0], H[1][1]), 
   (H[2][0], H[2][1]), 
   (H[3][2], H[3][3]), 
   (K[3], V[3])
]
```