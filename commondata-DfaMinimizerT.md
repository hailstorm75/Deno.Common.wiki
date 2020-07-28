# DfaMinimizer&lt;T&gt;

## Description
Minimizes ...

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Tuple` | [`GetAutomataInfo`](wiki#getautomatainfo)(`CancellationToken` ct)<br>Retrieves information about the minimized automata |
| `IEnumerable` | [`GetTransitions`](wiki#gettransitions)(`CancellationToken` ct)<br>Retrieve minimized transitions |
| `string` | [`ToString`](wiki#tostring)()<br>Generates string representation of DFA information and its transitions |

#### Public Static methods
| Returns | Name |
| --- | --- |
| [`DfaMinimizer`](commondata-DfaMinimizerT) | [`Minimize`](wiki#minimize)([`Trie`](commondata-Trie) trie, `CancellationToken` ct)<br>Minimizes given `trie` |

## Details
### Summary
Minimizes [BaseDfa&lt;T&gt;](commondata-BaseDfaT) instances

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Type of input symbols. <br> Must match the type of ... | `IComparable`<br>`IComparable`&lt;`T`&gt;<br>`IEquatable`&lt;`T`&gt; |

### Methods
#### GetTransitions
```csharp
public IEnumerable GetTransitions(CancellationToken ct)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | ct |   |

##### Summary
Retrieve minimized transitions

##### Returns
Transitions

#### GetAutomataInfo
```csharp
public Tuple GetAutomataInfo(CancellationToken ct)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | ct |   |

##### Summary
Retrieves information about the minimized automata

##### Remarks
 1. State count
 2. Transition count
 3. Initial state
 4. Final state count

##### Returns
Information

##### Exceptions
| Name | Description |
| --- | --- |
| OperationCanceledException |  |

#### ToString
```csharp
public override string ToString()
```
##### Summary
Generates string representation of DFA information and its transitions

#### Minimize
```csharp
public static DfaMinimizer Minimize(Trie trie, CancellationToken ct)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Trie`](commondata-Trie) | trie | Trie to minimize |
| `CancellationToken` | ct | Cancellation token |

##### Summary
Minimizes given `trie`

##### Exceptions
| Name | Description |
| --- | --- |
| OperationCanceledException |  |
