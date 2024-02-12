# GenericSymbolWithSyntax.TypeArguments Field

## Definition

Represents the type arguments for this [Symbol](GenericSymbolWithSyntax.Symbol).

````C#
public readonly ImmutableArray<ITypeSymbol> TypeArguments
````

### Field Value

[ImmutableArray](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray)<[ITypeSymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.itypesymbol)>

## Remarks

If [IsClosedTypeOrMethod](GenericSymbolWithSyntax.IsClosedTypeOrMethod) is `false`, then one or more of these type arguments is an [ITypeParameterSymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.itypeparametersymbol) or an open generic type. Otherwise, these values represent the closed type arguments.
