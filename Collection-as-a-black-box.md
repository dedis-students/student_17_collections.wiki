In this page we focus on the security properties that a `collection` provides and on some aspects of its performance. We do so without discussing any aspect of their design.

If you plan to use a `collection` in your project, but don't care about how it works, this is the page for you. If you want to learn how the properties described here are provided, you can head over to the pages in the [[Design|Home]] section of this Wiki.

## *State*, `Record`s and `Proof`s

 - A `collection` object stores:
   * An *O(1)* size **state**.
   * A set of **`Record`s** in the form of *key / value* associations.
 - The *state* of a `collection` uniquely determines the set of its **provable `Record`s**.
 - The `Record`s a `collection` stores form an arbitrary subset of its *provable `Record`s*. In particular, we call `verifier` a `collection` that does not (permanently) store any `Record`.
 - A `collection` with state *s* can produce an **(s, r) `Proof`** for every `Record` *r* it stores:
   * An *(s, r)* `Proof` proves that *r* is among the *provable `Record`s* of a `collection` with state *s*.
   * The size of an *(s, r)* `Proof` is *O(log(N))*, *N* being the size of the set of *provable `Record`s* for a collection with state *s*.
   * A `Proof` can be verified without need for any additional information. The time needed to verify a `Proof` is proportional to its size.
   * Provided with a valid *(s, r)* `Proof`, a `collection` with state *s* that does not store *r* can add *r* to its set of stored `Record`s.

## `Update`s

 - A `collection` can alter the `Record`s it stores by adding, removing and changing *key / value* associations. This has also the effect of altering the `collection`'s set of *provable `Record`s*:
   * When a `Record` is added to a `collection`, it is also added to its set of *provable `Record`s*.
   * When a `Record` is removed from a `collection`, it is also removed from its set of *provable `Record`s*.
   * Changing a `Record` *r* to *r'* is equivalent to removing *r* and adding *r'*.
 - Therefore, altering the `Record`s stored by a `collection` **also alters its *state***.
 - One or more *(s, {r0, ..., rp})* `Proof`s can be wrapped in an `Update` object. Provided with an `Update` object, a `collection` can:
   * Verify all the `Proof`s, and, if necessary, use them to extend its storage to include *r0, ..., rp*.
   * Verify that the `Update` is applicable on *r0, ..., rp*. What constitutes a valid `Update` clearly depends on the context where the `collection` is used. Indeed, a ledger can be defined with its set of allowed `Update`s.
   * Apply the `Update` by adding, removing and changing associations, thus altering its *state*.
   * Drop all the associations it is not configured to store. Note that **as long as it retains its *state*, the changes to its set of *provable `Record`s* are permanent!**