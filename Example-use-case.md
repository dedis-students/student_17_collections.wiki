In this page we address the following question:

> What problem does a `collection` solve? In what situation is it useful to use a `collection`?

We will do so by presenting a simple example problem, and discussing how it can be addressed by using a `collection`. Here we will not discuss any implementation detail, but rather focus on the high-level features of a `collection`-based design.

If you already know about `collection`s, and want to learn how to use them, you can head over to [[Basic tutorial]] or look at one of the examples available.

## The scenario

The users of an online community want to organize themselves into three groups with different permission levels:

 * **`admin`**: users in this group can read and write documents, and update the permission level of other users (`admin`s included).
 * **`readwrite`**: users in this group can read and write documents.
 * **`readonly`**: users in this group can only read documents.

A server is available for users to store and retrieve data. However, the server is managed by a third party that the users don't trust. Indeed, they will assume that, if it will have the opportunity to do so, the server **will** maliciously alter the table of permession levels in order, e.g., to gain control of the community.

## The `collection` approach

**Hint**: to better understand this example, it might be useful to first read [[Collection as a black box]].

In order to prevent the untrusted server from maliciously altering their permissions table while still being able to outsource its storage, the users can make use of `collection`s as follows:

 * The untrusted server will store one `collection` for each group.
 * Each `collection` will associate no value to each key. Therefore each `collection` will, in practice, represent a set, just like a `map[string]struct{}` can be used in Go to store a set of `string`s.
 * The set of *provable `Record`s* for each `collection` will represent the set of users in each permission group.
 * Each user will run a `verifier` for each group, permanently storing only a fixed size *state*.
 * `Update`s to each `collection` will be broadcasted by the server to all `verifier`s, that will check them and apply them, thus keeping their *state* in sync with the `collection`s stored on the server.
 * Users will be able to query the server, and use their `verifier`s to check that it provides valid `Proof`s for the requested `Record`s.

## Example usage

The following slides show an example of how the state of the system could evolve in time for a small set of users.

> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/0.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/1.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/2.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/3.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/4.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/5.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/6.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/7.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/8.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/9.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/10.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/11.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/12.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/13.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/14.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/15.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/16.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/17.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/18.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/19.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/20.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/21.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/22.png)
> ***
> ![](https://github.com/dedis/student_17_collections/blob/develop/assets/images/usecase/23.png)
> ***