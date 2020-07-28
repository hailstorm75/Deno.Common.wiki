# PatternGenerator

## Description
Generator of patterns for a set of strings

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`RegularExpression`](commondataregex-RegularExpression) | [`FindPattern`](wiki#findpattern)(`CancellationToken` ct)<br>Finds pattern based on ... |
| [`PatternGenerator`](commondata-PatternGenerator) | [`LoadStrings`](wiki#loadstrings)(`IEnumerable`&lt;`string`&gt; strings)<br>Load `strings` to generate from |
| `void` | [`add_OperationChanged`](wiki#addoperationchanged)(`EventHandler`&lt;`OperationArgs`&gt; value) |
| `void` | [`remove_OperationChanged`](wiki#removeoperationchanged)(`EventHandler`&lt;`OperationArgs`&gt; value) |

#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`OnOperationChanged`](wiki#onoperationchanged)(`OperationTypes` type) |

## Details
### Summary
Generator of patterns for a set of strings

### Constructors
#### PatternGenerator
```csharp
public PatternGenerator()
```
##### Summary
Default constructor

### Methods
#### LoadStrings
```csharp
public PatternGenerator LoadStrings(IEnumerable<string> strings)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`string`&gt; | strings | Set of strings to analyze |

##### Summary
Load `strings` to generate from

#### FindPattern
```csharp
public RegularExpression FindPattern(CancellationToken ct)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | ct |   |

##### Summary
Finds pattern based on [PatternGenerator](commondata-PatternGenerator).Strings

##### Returns
RegEx

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException |  |
| ArgumentException |  |

#### add_OperationChanged
```csharp
public void add_OperationChanged(EventHandler<OperationArgs> value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `EventHandler`&lt;`OperationArgs`&gt; | value |   |

#### remove_OperationChanged
```csharp
public void remove_OperationChanged(EventHandler<OperationArgs> value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `EventHandler`&lt;`OperationArgs`&gt; | value |   |

#### OnOperationChanged
```csharp
protected virtual void OnOperationChanged(OperationTypes type)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `OperationTypes` | type |   |

### Events
#### OperationChanged
```csharp
public event EventHandler OperationChanged
```
