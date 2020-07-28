# Partition

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Elements`](wiki#elements) | `get` |
| `int` | [`First`](wiki#first) | `get` |
| `int` | [`Location`](wiki#location) | `get` |
| `int` | [`Past`](wiki#past) | `get` |
| `int` | [`SetCount`](wiki#setcount) | `get` `set` |
| `int` | [`SetOf`](wiki#setof) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Mark`](wiki#mark)(`int` element, `Int32[]&` marked, `List` touched, `Int32&` touchedCount) |
| `void` | [`Split`](wiki#split)(`Int32[]&` marked, `IReadOnlyList`&lt;`int`&gt; touched, `Int32&` touchedCount) |

## Details
### Methods
#### Mark
```csharp
public void Mark(int element, Int32[]& marked, List touched, Int32& touchedCount)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | element |   |
| `Int32[]&` | marked |   |
| `List` | touched |   |
| `Int32&` | touchedCount |   |

#### Split
```csharp
public void Split(Int32[]& marked, IReadOnlyList<int> touched, Int32& touchedCount)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Int32[]&` | marked |   |
| `IReadOnlyList`&lt;`int`&gt; | touched |   |
| `Int32&` | touchedCount |   |

### Properties
#### Elements
```csharp
public int Elements { get }
```

#### Location
```csharp
public int Location { get }
```

#### SetOf
```csharp
public int SetOf { get }
```

#### First
```csharp
public int First { get }
```

#### Past
```csharp
public int Past { get }
```

#### SetCount
```csharp
public int SetCount { get; set }
```
