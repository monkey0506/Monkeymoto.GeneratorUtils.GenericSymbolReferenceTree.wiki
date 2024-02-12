# GenericSymbolWithSyntax Constructors

## Definition

Initializes a new instance of the [GenericSymbolWithSyntax](GenericSymbolWithSyntax) class with the specified symbol and syntax.

## Overloads

| |
|----|
| [GenericSymbolWithSyntax(IMethodSymbol, IdentifierNameSyntax)](#genericsymbolwithsyntaximethodsymbol-identifiernamesyntax) |
| [GenericSymbolWithSyntax(IMethodSymbol, InvocationExpressionSyntax)](#genericsymbolwithsyntaximethodsymbol-invocationexpressionsyntax) |
| [GenericSymbolWithSyntax(INamedTypeSymbol, GenericNameSyntax)](#genericsymbolwithsyntaxinamedtypesymbol-genericnamesyntax) |

## GenericSymbolWithSyntax(IMethodSymbol, IdentifierNameSyntax)

````C#
public GenericSymbolWithSyntax(IMethodSymbol methodSymbol, IdentifierNameSyntax identifierNameSyntax)
````

### Parameters

**`methodSymbol`** [IMethodSymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.imethodsymbol)<br/>
The symbol to associate with `identifierNameSyntax`.

**`identifierNameSyntax`** [IdentifierNameSyntax](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.csharp.syntax.identifiernamesyntax)<br/>
The syntax to associate with `methodSymbol`.

### Exceptions

[ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br/>
`methodSymbol` or `identifierNameSyntax` was `null`.

[ArgumentException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception)<br/>
`methodSymbol` was not a generic method.

## GenericSymbolWithSyntax(IMethodSymbol, InvocationExpressionSyntax)

````C#
public GenericSymbolWithSyntax(IMethodSymbol methodSymbol, InvocationExpressionSyntax invocationExpressionSyntax)
````

### Parameters

**`methodSymbol`** [IMethodSymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.imethodsymbol)<br/>
The symbol to associate with `invocationExpressionSyntax`.

**`invocationExpressionSyntax`** [InvocationExpressionSyntax](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.csharp.syntax.invocationexpressionsyntax)<br/>
The syntax to associate with `methodSymbol`.

### Exceptions

[ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br/>
`methodSymbol` or `invocationExpressionSyntax` was `null`.

[ArgumentException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception)<br/>
`methodSymbol` was not a generic method.

## GenericSymbolWithSyntax(INamedTypeSymbol, GenericNameSyntax)

````C#
public GenericSymbolWithSyntax(INamedTypeSymbol namedTypeSymbol, GenericNameSyntax genericNameSyntax)
````

### Parameters

**`namedTypeSymbol`** [INamedTypeSymbol](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.inamedtypesymbol)<br/>
The symbol to associate with `genericNameSyntax`.

**`genericNameSyntax`** [GenericNameSyntax](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.csharp.syntax.genericnamesyntax)<br/>
The syntax to associate with `namedTypeSymbol`.

### Exceptions

[ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br/>
`namedTypeSymbol` or `genericNameSyntax` was `null`.

[ArgumentException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception)<br/>
`namedTypeSymbol` was not a generic named type.
