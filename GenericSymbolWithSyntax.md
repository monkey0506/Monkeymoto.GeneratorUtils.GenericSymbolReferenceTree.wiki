# GenericSymbolWithSyntax Struct

## Definition

Represents a generic [ISymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.isymbol) and an associated [SyntaxNode](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.syntaxnode).

````C#
public readonly struct GenericSymbolWithSyntax
````

## Constructors

| | |
|----|----|
| [GenericSymbolWithSyntax(IMethodSymbol, IdentifierNameSyntax)](GenericSymbolWithSyntax-Constructors#genericsymbolwithsyntaximethodsymbol-identifiernamesyntax) | Initializes a new instance of the **GenericSymbolWithSyntax** class with the specified symbol and syntax. |
| [GenericSymbolWithSyntax(IMethodSymbol, InvocationExpressionSyntax)](GenericSymbolWithSyntax-Constructors#genericsymbolwithsyntaximethodsymbol-invocationexpressionsyntax) | Initializes a new instance of the **GenericSymbolWithSyntax** class with the specified symbol and syntax. |
| [GenericSymbolWithSyntax(INamedTypeSymbol, GenericNameSyntax)](GenericSymbolWithSyntax-Constructors#genericsymbolwithsyntaxinamedtypesymbol-genericnamesyntax) | Initializes a new instance of the **GenericSymbolWithSyntax** class with the specified symbol and syntax. |

## Fields

| | |
|----|----|
| [IsClosedTypeOrMethod](GenericSymbolWithSyntax.IsClosedTypeOrMethod) | Represents whether [Symbol](GenericSymbolWithSyntax.Symbol) is a closed generic type or closed generic method. |
| [Node](GenericSymbolWithSyntax.Node) | Represents the [SyntaxNode](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.syntaxnode) associated with [Symbol](GenericSymbolWithSyntax.Symbol). |
| [Symbol](GenericSymbolWithSyntax.Symbol) | Represents the [ISymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.isymbol) associated with [Node](GenericSymbolWithSyntax.Node). |
| [TypeArguments](GenericSymbolWithSyntax.TypeArguments) | Represents the type arguments for this [Symbol](GenericSymbolWithSyntax.Symbol). |

## Methods

| | |
|----|----|
| [FromSyntaxNode(SyntaxNode, SemanticModel, CancellationToken)](GenericSymbolWithSyntax.FromSyntaxNode) | Gets a new instance representing the given syntax node and its associated generic symbol. |
