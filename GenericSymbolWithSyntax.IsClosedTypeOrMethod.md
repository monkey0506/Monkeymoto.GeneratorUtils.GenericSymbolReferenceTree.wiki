# GenericSymbolWithSyntax.IsClosedTypeOrMethod Field

## Definition

Represents whether [Symbol](GenericSymbolWithSyntax.Symbol) is a closed generic type or closed generic method.

````C#
public readonly bool IsClosedTypeOrMethod
````

### Field Value

[bool](https://learn.microsoft.com/en-us/dotnet/api/system.boolean)

## Returns

[bool](https://learn.microsoft.com/en-us/dotnet/api/system.boolean)

`true` if [Symbol](GenericSymbolWithSyntax.Symbol) has no unsubstituted type arguments; otherwise, `false`.
