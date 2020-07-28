# BaseMatrix&lt;T&gt;

## Description
Base class for all matrix classes

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Columns`](wiki#columns)<br>Matrix length | `get` |
| `Type` | [`MatrixType`](wiki#matrixtype)<br>Matrix type | `get` |
| `T` | [`MatrixValues`](wiki#matrixvalues)<br>Matrix data | `get` `set` |
| `int` | [`Rows`](wiki#rows)<br>Matrix height | `get` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`CalculateInverse`](wiki#calculateinverse)()<br>Find the inverse of the matrix |
| `void` | [`Recalculate`](wiki#recalculate)()<br>Requests the ... |

#### Public  methods
| Returns | Name |
| --- | --- |
| `double` | [`GetDeterminant`](wiki#getdeterminant)()<br>Getter for the determinant property |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`GetInverse`](wiki#getinverse)()<br>Getter for the inverse property |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`MatrixOfCofactors`](wiki#matrixofcofactors)()<br>Calculates the matrix of cofactors |
| `string` | [`ToString`](wiki#tostring)() |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`Transpose`](wiki#transpose)()<br>Transposes the matrix |

#### Protected Static methods
| Returns | Name |
| --- | --- |
| `double` | [`CalculateDeterminant`](wiki#calculatedeterminant)(`T` matrix) |
| `Type` | [`GetMatrixType`](wiki#getmatrixtype)(`T` matrix) |
| `bool` | [`IsIdentity`](wiki#isidentity)(`T` matrix) |

## Details
### Summary
Base class for all matrix classes

### Inheritance
 - [`IMatrix`](commonmathmatricies-IMatrixT)&lt;`T`&gt;

### Constructors
#### BaseMatrix
```csharp
protected BaseMatrix()
```

### Methods
#### Recalculate
```csharp
protected void Recalculate()
```
##### Summary
Requests the [BaseMatrix&lt;T&gt;](commonmathmatricies-BaseMatrixT).m_determinant and to be recalculated

#### GetMatrixType
```csharp
protected static Type GetMatrixType(T matrix)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | matrix |   |

#### IsIdentity
```csharp
protected static bool IsIdentity(T matrix)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | matrix |   |

#### CalculateDeterminant
```csharp
protected static double CalculateDeterminant(T matrix)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | matrix |   |

#### GetDeterminant
```csharp
public virtual double GetDeterminant()
```
##### Summary
Getter for the determinant property

##### Returns
Value of the determinant

#### CalculateInverse
```csharp
protected virtual IMatrix CalculateInverse()
```
##### Summary
Find the inverse of the matrix

##### Returns
Instance of the inversed matrix

#### GetInverse
```csharp
public virtual IMatrix GetInverse()
```
##### Summary
Getter for the inverse property

##### Returns
Instance of the inversed matrix

#### MatrixOfCofactors
```csharp
public virtual IMatrix MatrixOfCofactors()
```
##### Summary
Calculates the matrix of cofactors

##### Returns
Instance of matrix of cofactors

#### Transpose
```csharp
public virtual IMatrix Transpose()
```
##### Summary
Transposes the matrix

##### Returns
Instance of the transposed matrix

#### ToString
```csharp
public override string ToString()
```

### Properties
#### MatrixType
```csharp
public virtual Type MatrixType { get }
```
##### Summary
Matrix type

#### Columns
```csharp
public virtual int Columns { get }
```
##### Summary
Matrix length

#### Rows
```csharp
public virtual int Rows { get }
```
##### Summary
Matrix height

#### MatrixValues
```csharp
public virtual T MatrixValues { get; set }
```
##### Summary
Matrix data
