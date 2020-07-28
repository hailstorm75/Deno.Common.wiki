# IMatrix&lt; T&gt;

## Description
Interface for all matrix classes

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Columns`](wiki#columns)<br>Matrix length | `get` |
| `T` | [`MatrixValues`](wiki#matrixvalues)<br>Matrix data | `get` `set` |
| `int` | [`Rows`](wiki#rows)<br>Matrix height | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `double` | [`GetDeterminant`](wiki#getdeterminant)()<br>Getter for the determinant property |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`GetInverse`](wiki#getinverse)()<br>Getter for the inverse property |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`MatrixOfCofactors`](wiki#matrixofcofactors)()<br>Calculates the matrix of cofactors |
| `string` | [`ToString`](wiki#tostring)() |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`Transpose`](wiki#transpose)()<br>Transposes the matrix |

## Details
### Summary
Interface for all matrix classes

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Type of values of the matrix |  |

### Methods
#### GetDeterminant
```csharp
public virtual double GetDeterminant()
```
##### Summary
Getter for the determinant property

##### Returns
Value of the determinant

#### GetInverse
```csharp
public virtual IMatrix GetInverse()
```
##### Summary
Getter for the inverse property

##### Returns
Instance of the inversed matrix

#### Transpose
```csharp
public virtual IMatrix Transpose()
```
##### Summary
Transposes the matrix

##### Returns
Instance of the transposed matrix

#### MatrixOfCofactors
```csharp
public virtual IMatrix MatrixOfCofactors()
```
##### Summary
Calculates the matrix of cofactors

##### Returns
Instance of matrix of cofactors

#### ToString
```csharp
public virtual string ToString()
```

### Properties
#### Rows
```csharp
public virtual int Rows { get }
```
##### Summary
Matrix height

#### Columns
```csharp
public virtual int Columns { get }
```
##### Summary
Matrix length

#### MatrixValues
```csharp
public virtual T MatrixValues { get; set }
```
##### Summary
Matrix data
