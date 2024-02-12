# GenericSymbolWithSyntaxTree.FromIncrementalGeneratorInitializationContext(IncrementalGeneratorInitializationContext)

## Definition

Creates a new tree from an incremental generator initialization context.

````C#
public static IncrementalValueProvider<GenericSymbolWithSyntaxTree> FromIncrementalGeneratorInitializationContext(IncrementalGeneratorInitializationContext context)
````

### Parameters

**`context`** [IncrementalGeneratorInitializationContext](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.incrementalgeneratorinitializationcontext)<br/>
The context used to create the new tree.

### Returns

[IncrementalValueProvider](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.incrementalvalueprovider-1)<[GenericSymbolWithSyntaxTree](GenericSymbolWithSyntaxTree)>

An [IncrementalValueProvider](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.incrementalvalueprovider-1)<[GenericSymbolWithSyntaxTree](GenericSymbolWithSyntaxTree)> which provides the newly created tree.
