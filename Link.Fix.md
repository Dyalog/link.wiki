This function allows you to add a function, operator, or scripted object to the link, adding its representation in the linked directory. Use this function instead of `⎕FIX` or `⎕FX` to maintain synchronisation.

#### Arguments

- vector of character vectors representing the source code of the item to be defined

#### Options

- parent namespace for the item that is being defined

   > Normally, one can use `⎕FIX` or `⎕FX` inside the target namespace, e.g. `myns.⎕FIX 'avg←{sum←+⌿⍵' 'sum÷≢⍵}'` but since `Link.Fix` exists only as `⎕SE.Link.Fix` then the target namespace must be explicitly specified.

#### Result