This function allows you to remove an item from the link, removing its representation in the linked directory. Use this function instead of `⎕EX` or `)ERASE` to maintain synchronisation.

#### Arguments

- items

#### Result

- Simple Boolean vector with one element per name in Y.

   >The value of an element of the result is 1 if the corresponding name is now available for use.  This does not necessarily mean that the existing value was erased for that name.  A value of  0 is returned for an ill-formed name or for a distinguished name in the argument.


