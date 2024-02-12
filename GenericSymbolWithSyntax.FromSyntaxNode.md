# GenericSymbolWithSyntax.FromSyntaxNode(SyntaxNode, SemanticModel, CancellationToken) Method

## Definition

Gets a new instance representing the given syntax node and its associated generic symbol.

````C#
public static GenericSymbolWithSyntax? FromSyntaxNode(SyntaxNode syntaxNode, SemanticModel semanticModel, CancellationToken cancellationToken)
````

### Parameters

**`syntaxNode`** [SyntaxNode](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.syntaxnode)<br/>
The syntax node to associate with a generic symbol

**`semanticModel`** [SemanticModel](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.semanticmodel)<br/>
The [SemanticModel](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.semanticmodel) used to get a [symbolic reference](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.isymbol) to `syntaxNode`.

**`cancellationToken`** [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken)<br/>
The [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) that will be observed while retrieving symbolic info from the `semanticModel`.

### Returns

[GenericSymbolWithSyntax](GenericSymbolWithSyntax)?

`null`, if `semanticModel` does not resolve `syntaxNode` to a generic symbol or the symbol is the [original symbol definition](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.isymbol.originaldefinition); otherwise, the new instance.
