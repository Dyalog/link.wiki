Normally, Link takes care of naming files for you. If case codes is on (default is off), each file name will have a case code (see below). However, if you have a BeforeWrite hook, Link will prompt your hook for a file name. If so, and case codes is on, your hook may want to add a case code to the generated file name. To make this easy, use this function to append a case code to any text. Note that this function has no side-effects; it doesn't touch any file or require that a file exists with the given name.

### What is a "case code"?
A reverse binary indication of the letter cases in the main part of the name, encoded in octal. For example

`HelloWorld` has the uppercase indication  
`1000010000` which when reversed is  
`0000100001` which is binary for  
<code>           33<sub>10</sub></code> which in octal is  
<code>           41<sub>8</sub></code> so the full name including case code is  
`HelloWorld-41`

#### Arguments

- name

#### Result

- name with case code