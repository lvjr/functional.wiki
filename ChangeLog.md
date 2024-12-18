# 2024-12-18: Version 2024C

- rename `\colorFromSpec` as `\funColor`
- go around `l3debug` limitations (#20)

# 2024-12-14: Version 2024B

- add `\colorFromSpec` for `xcolor` package
- fix `check-declarations` errors (#20)

# 2024-02-16: Version 2024A

- fix undefined prop error with latest l3kernel

# 2023-01-07: Version 2023A

- remove `\UpperCamelCase` functions (#9)

# 2022-06-18: Version 2022H

- add functions `\evalWhole` and `\evalNone` (#10)

# 2022-05-22: Version 2022G

- change naming scheme from `\UpperCamelCase` to `\lowerCamelCase` (#9)
- rename `\Return` as `\prgReturn`
- rename `\Print` as `\prgPrint`
- rename `\Do` as `\prgDo`
- rename `\Name` as `\expName`
- rename `\Value` as `\expValue`
- rename `\Expand` as `\expWhole`

# 2022-05-14: Version 2022F

- add module `Regex`
- add `\PrgSetEqFunction` for creating function aliases
- add `\Print` function for printing contents to the input stream
- add `\PrgRunOneArgCode`, `\PrgRunTwoArgCode`, `\PrgRunThreeArgCode`, `\PrgRunFourArgCode`

# 2022-04-29: Version 2022E

- evaluate functions within `Bool`, `Int` and `Fp` expressions (#3)
- update modules `Bool`, `Int` and `Fp`
- add modules `Token`, `Text` and `File`
- add `\Do` function for evaluating a list of functions

# 2022-04-15: Version 2022D

- update module `Bool`
- add module `Legacy`
- replace `\Result` with `\Return` and deprecate `\Result` command
- define `\FooIfBarT` and `\FooIfBarF` with `\PrgNewConditional`

# 2022-04-01: Version 2022C

- update modules `Use`, `Tl`, `Str`, `Clist`
  - rename `\ExpNot` as `\UnExpand`
  - rename `\ExpValue` as `\OnlyValue`
  - rename `\TlReplaceOnce` as `\TlVarReplaceOnce`
  - rename `\TlReplaceAll` as `\TlVarReplaceAll`
  - rename `\TlRemoveOnce` as `\TlVarRemoveOnce`
  - rename `\TlRemoveAll` as `\TlVarRemoveAll`
  - rename `\StrReplaceOnce` as `\StrVarReplaceOnce`
  - rename `\StrReplaceAll` as `\StrVarReplaceAll`
  - rename `\StrRemoveOnce` as `\StrVarRemoveOnce`
  - rename `\StrRemoveAll` as `\StrVarRemoveAll`
  - rename `\ClistRemoveDuplicates` as `\ClistVarRemoveDuplicates`
  - rename `\ClistRemoveAll ` as `\ClistVarRemoveAll`
  - rename `\ClistReverse` as `\ClistVarReverse`
- add modules `Seq`, `Prop`, `Quark`
- add command `\Local` for local assignments
- protect `\gResultTl` in calling tracing log function

# 2022-03-19: Version 2022B

- separate modules `Prg` and `Use`
- update modules `Bool`, `Tl`, `Int`
  - rename `\BoolLog` as `\BoolVarLog`
  - rename `\BoolShow` as `\BoolVarShow`
  - rename `\BoolIf` as `\BoolVarIf`
  - rename `\TlLog` as `\TlVarLog`
  - rename `\TlShow` as `\TlVarShow`
  - rename `\TlIfEmpty` as `\TlVarIfEmpty`
  - rename `\TlIfEq` as `\TlVarIfEq`
  - rename `\IntLog` as `\IntVarLog`
  - rename `\IntShow` as `\IntVarShow`
- add modules `Str`, `Fp`, `Dim`, `Clist`
- avoid naming conflict with `xstring` package
- provide commands `\IgnoreSpacesOn` and `\IgnoreSpacesOff`
- fix wrong argtype indexes of nesting functions

# 2022-03-10: Version 2022A

- evaluate functions from inside to outside
- provide `\Functional` command for configurations
- add `scoping` option for making groups inside functions
- add `tracing` option for tracing evaluation of functions
- add modules `Prg`, `Use`, `Bool`, `Tl`, `Int`
