# GenericSymbolWithSyntaxTree Class

## Definition

Represents a collection of closed generic symbols for use with an incremental source generator.

````C#
public sealed class GenericSymbolWithSyntaxTree
````

## Methods

| | |
|----|----|
| [FromIncrementalGeneratorInitializationContext(IncrementalGeneratorInitializationContext)](GenericSymbolWithSyntaxTree.FromIncrementalGeneratorInitializationContext) | Creates a new tree from an incremental generator initialization context. |
| [GetBranch(GenericSymbolWithSyntax, CancellationToken)](GenericSymbolWithSyntaxTree.GetBranch) | Returns a collection which represents the closed generic symbols associated with the given symbol and syntax node. |
| [GetBranchesBySymbol(ISymbol, CancellationToken)](GenericSymbolWithSyntaxTree.GetBranches) | Returns a collection of all branches in the tree that match the given symbol. |
