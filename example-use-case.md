# Example use case

In this page we address the following question:

> What problem does a `collection` solve? In what situation is it useful to use a `collection`?

We will do so by presenting a simple example problem, and discussing how it can be addressed by using a `collection`. Here we will not discuss any implementation detail, but rather focus on the high-level features of a `collection`-based design.

If you already know about `collection`s, and want to learn how to use them, you can go directly to [[Basic tutorial|basic-tutorial]] or look at one of the examples available.

## The scenario

The users of an online community want to organize themselves into three groups with different permission levels:

 * **`admin`**: users in this group can read and write documents, and update the permission level of other users (`admin`s included).
 * **`readwrite`**: users in this group can read and write documents.
 * **`readonly`**: users in this group can only read documents.

A server is available for users to store and retrieve data. However, the server is managed by a third party that the users don't trust. Indeed, they will assume that, if it will have the opportunity to do so, the server **will** maliciously alter the table of permession levels in order, e.g., to gain control of the community.