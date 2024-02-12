# GenericSymbolWithSyntaxTree.GetBranches(ISymbol, CancellationToken) Method

## Definition

Returns a collection of all branches in the tree that match the given symbol.

````C#
public IEnumerable<GenericSymbolWithSyntax> GetBranchesBySymbol(ISymbol symbol, CancellationToken cancellationToken)
````

## Remarks

If `symbol` is an open generic symbol, this method will discover all branches that match `symbol` after type substitutions. For example, if `symbol` is the [original symbol definition](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.isymbol.originaldefinition), this method will discover all branches that share the same original symbol.

If `symbol` is a closed generic symbol, then the returned collection will only represent those syntax nodes which reference this closed symbol.

## Parameters

**`symbol`** [ISymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.isymbol)<br/>
The generic symbol to find in the tree.

**`cancellationToken`** [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken)<br/>
The [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) that will be observed while searching the tree.

## Returns

[IEnumerable](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<[GenericSymbolWithSyntax](GenericSymbolWithSyntax)>

A flattened collection of all branches in the tree that match `symbol`, regardless of the syntax node. The returned collection will only contain closed generic symbols.
