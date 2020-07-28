# BaseDfa&lt;T&gt;

## Description
Deterministic finite automaton

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IEnumerable`&lt;`int`&gt; | [`FiniteStates`](wiki#finitestates)<br>Accepting states | `get` |
| `int` | [`StateCount`](wiki#statecount)<br>Total number of states in automaton | `get` |
| `int` | [`TransitionCount`](wiki#transitioncount)<br>Total number of transitions between states in automaton | `get` |

### Methods
#### Protected Static methods
| Returns | Name |
| --- | --- |
| `IEnumerable` | [`GetTransitions`](wiki#gettransitions)(`State` state)<br>Recursively retrieves transtions between states |

## Details
### Summary
Deterministic finite automaton

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Type of input symbol |  |

### Inheritance
 - [
`IGraph`
](commondata-IGraph)

### Constructors
#### BaseDfa
```csharp
protected BaseDfa()
```
##### Summary
Default constructor

### Methods
#### GetTransitions
```csharp
protected static IEnumerable GetTransitions(State state)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `State` | state | Root state |

##### Summary
Recursively retrieves transtions between states

##### Returns
Transtions

### Properties
#### FiniteStates
```csharp
public virtual IEnumerable FiniteStates { get }
```
##### Summary
Accepting states

#### StateCount
```csharp
public virtual int StateCount { get }
```
##### Summary
Total number of states in automaton

#### TransitionCount
```csharp
public virtual int TransitionCount { get }
```
##### Summary
Total number of transitions between states in automaton
