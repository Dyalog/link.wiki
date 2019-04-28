***Link*** is normally loaded into ```⎕SE.Link``` during APL Startup. The functions in this namespace
provide the Link API.

**Option Namespaces:** Most API functions take a primary argument on hte right which varies from function to function, and
an ***option namespace*** on the left.

```apl
options FnName arg
```
where `options` is a namespace with variables named according to the option they set, containing their corresponding values. `arg` is a simple character vector or a two element vector of character vectors, depending on the specific function.

### User commands

The corresponding user commands have the general syntax
```apl
]LINK.CmdName arg1 [arg2] [-name[=value] ...]
```
where `arg2`'s presence depends on the specific command, and `-name` is a flag enabling the specific option and `-name=value` sets the specific option to a specific value. The value of the two options requiring array values (`codeExtensions` and `typeExtensions`) are instead the *name* of a variable containing the need array.

Function                        | Arguments           | Options or Left Argument | Result 
--------------------------------|---------------------|--------------------------|-------
 [Link.Add](Link.Add)           | items               | filename | 
 [Link.Break](Link.Break)       | namespace           | | 
 [Link.CaseCode](Link.CaseCode) | filename            |                                           | case-coded filename 
 [Link.Create](Link.Create)     | namespace directory | source watch [and many more](Link.Create) | 
 [Link.Export](Link.Export)     | namespace directory | | 
 [Link.Expunge](Link.Expunge)   | items               | | 
 [Link.Fix](Link.Fix)           | source              | larg: ns name oldname                     | 
 [Link.GetFileName](Link.GetFileName) | item |        |                                           | filename 
 [Link.GetItemName](Link.GetItemName) | filename      |                                           | itemname 
 [Link.Import](Link.Import)     | namespace directory | | 
 [Link.List](Link.List)         |    [namespace]      | | 
 [Link.Notify](Link.Notify)     | event filename oldfilename | | 
 [Link.Refresh](Link.Refresh)   | namespace           | | 
