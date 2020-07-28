# Alternation

## Description
Represents an alternation of regular expression parts

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Length`](wiki#length)<br>Number of elements in regular expression | `get` |
| `List`&lt;[`RegularExpression`](commondataregex-RegularExpression)&gt; | [`Parts`](wiki#parts) | `get` |
| `bool` | [`Solved`](wiki#solved)<br>True if equation solved | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`RegularExpression`](commondataregex-RegularExpression) | [`Simplify`](wiki#simplify)(`CancellationToken` ct) |
| `bool` | [`Substitute`](wiki#substitute)(`int` from, [`RegularExpression`](commondataregex-RegularExpression) substitution)<br>Substitutes equation |
| `string` | [`ToString`](wiki#tostring)() |

## Details
### Summary
Represents an alternation of regular expression parts

### Inheritance
 - [
`ICanSimplify`
](commondataregex-ICanSimplify)
 - [
`RegularExpression`
](commondataregex-RegularExpression)

### Constructors
#### Alternation
```csharp
public Alternation(IEnumerable<RegularExpression> parts)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;[`RegularExpression`](commondataregex-RegularExpression)&gt; | parts | Parts to alternate between |

##### Summary
Default constructor

### Methods
#### ToString
```csharp
public override string ToString()
```

#### Substitute
```csharp
public override bool Substitute(int from, RegularExpression substitution)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | from | Number of state |
| [`RegularExpression`](commondataregex-RegularExpression) | substitution | Substitution `from` state |

##### Summary
Substitutes equation

##### Returns
True if the state was `from` searched state

#### Simplify
```csharp
public virtual RegularExpression Simplify(CancellationToken ct)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | ct |   |

### Properties
#### Length
```csharp
public override int Length { get }
```
##### Summary
Number of elements in regular expression

#### Solved
```csharp
public override bool Solved { get }
```
##### Summary
True if equation solved

#### Parts
```csharp
public List Parts { get }
```
