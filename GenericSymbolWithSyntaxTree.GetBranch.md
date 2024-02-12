# GenericSymbolWithSyntaxTree.GetBranch(GenericSymbolWithSyntax, CancellationToken) Method

## Definition

Returns a collection which represents the closed generic symbols associated with the given symbol and syntax node.

````C#
public IEnumerable<GenericSymbolWithSyntax> GetBranch(GenericSymbolWithSyntax symbolWithSyntax, CancellationToken cancellationToken)
````

### Parameters

**`symbolWithSyntax`** [GenericSymbolWithSyntax](GenericSymbolWithSyntax)<br/>
The generic symbol and syntax node to find in the tree.

**`cancellationToken`** [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken)<br/>
The [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) that will be observed while searching the tree.

### Returns

[IEnumerable](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<[GenericSymbolWithSyntax](GenericSymbolWithSyntax)>

A collection representing the closed generic symbols associated with the given symbol after type substitution. Each item in the returned collection represents the same syntax node as `symbolWithSyntax`.
