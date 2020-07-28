# Matrix&lt;T&gt;

## Description
Class representing a mathematical matrix

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Type` | [`MatrixType`](commonmathmatricies-MatrixT#matrixtype)<br>Matrix type | `get` |
| `T` | [`MatrixValues`](commonmathmatricies-MatrixT#matrixvalues)<br>Matrix data | `get` `set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| [`Matrix`](commonmathmatricies-MatrixT) | `operator` [`*`](commonmathmatricies-MatrixT#operator-12)(`...`) |
| [`Matrix`](commonmathmatricies-MatrixT) | `operator` [`+`](commonmathmatricies-MatrixT#operator-)([`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; m, [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; n) |
| [`Matrix`](commonmathmatricies-MatrixT) | `operator` [`-`](commonmathmatricies-MatrixT#operator-)([`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; m, [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; n) |
| [`Matrix`](commonmathmatricies-MatrixT) | `operator` [`/`](commonmathmatricies-MatrixT#operator-)([`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; m, `double` n) |

#### Public  methods
| Returns | Name |
| --- | --- |
| `double` | [`GetDeterminant`](commonmathmatricies-MatrixT#getdeterminant)()<br>Getter for the determinant property |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`GetInverse`](commonmathmatricies-MatrixT#getinverse)()<br>Getter for the inverse property |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`MatrixOfCofactors`](commonmathmatricies-MatrixT#matrixofcofactors)()<br>Calculates the matrix of cofactors |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`Transpose`](commonmathmatricies-MatrixT#transpose)()<br>Transposes the matrix |

#### Protected  methods
| Returns | Name |
| --- | --- |
| [`IMatrix`](commonmathmatricies-IMatrixT) | [`CalculateInverse`](commonmathmatricies-MatrixT#calculateinverse)()<br>Find the inverse of the matrix |

## Details
### Summary
Class representing a mathematical matrix

### Example
Suppoerted generic types for parameter `T`
 - Int16
 - Int32
 - Int64
 - UInt16
 - UInt32
 - UInt64
 - Single
 - Double
 - Decimal

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Type of matrix values. <br> Type can only be numeric | `IComparable`<br>`IFormattable`<br>`IConvertible`<br>`IComparable`&lt;`T`&gt;<br>`IEquatable`&lt;`T`&gt;<br>`ValueType` |

### Inheritance
 - [`BaseMatrix`](commonmathmatricies-BaseMatrixT)&lt;`T`&gt;

### Constructors
#### Matrix [1/3]
```csharp
public Matrix(T values)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | values |   |

#### Matrix [2/3]
```csharp
public Matrix(int size, bool identity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | size | Value for both the ... |
| `bool` | identity | Set to True to create an identity matrix |

##### Summary
Constructor for square matrix

##### Example
How to initialize an instance of [Matrix&lt;T&gt;](commonmathmatricies-MatrixT) with 1's on the matrix diagonal
```csharp
var matrix = Matrix<double>(4, true);
```

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |
| NotSupportedException |  |

#### Matrix [3/3]
```csharp
public Matrix(int length, int height)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | length | Length of matrix |
| `int` | height | Height of matrix |

##### Summary
Default Constructor 


##### Example
How to initialize an instance of [Matrix&lt;T&gt;](commonmathmatricies-MatrixT)
```csharp
var matrix = Matrix<double>(4, 3);
```

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |
| NotSupportedException |  |

### Methods
#### Operator +
```csharp
public static Matrix operator +(Matrix<T> m, Matrix<T> n)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | m |   |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | n |   |

#### Operator -
```csharp
public static Matrix operator -(Matrix<T> m, Matrix<T> n)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | m |   |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | n |   |

#### Operator * [1/2]
```csharp
public static Matrix operator *(Matrix<T> m, Matrix<T> n)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | m |   |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | n |   |

#### Operator * [2/2]
```csharp
public static Matrix operator *(double m, Matrix<T> n)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `double` | m |   |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | n |   |

#### Operator /
```csharp
public static Matrix operator /(Matrix<T> m, double n)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Matrix`](commonmathmatricies-MatrixT)&lt;`T`&gt; | m |   |
| `double` | n |   |

#### GetDeterminant
```csharp
public override double GetDeterminant()
```
##### Summary
Getter for the determinant property

##### Returns
Value of the determinant

#### GetInverse
```csharp
public override IMatrix GetInverse()
```
##### Summary
Getter for the inverse property

##### Returns
Instance of the inversed matrix

#### Transpose
```csharp
public override IMatrix Transpose()
```
##### Summary
Transposes the matrix

##### Returns
Instance of the transposed matrix

#### MatrixOfCofactors
```csharp
public override IMatrix MatrixOfCofactors()
```
##### Summary
Calculates the matrix of cofactors

##### Returns
Instance of matrix of cofactors

#### CalculateInverse
```csharp
protected override IMatrix CalculateInverse()
```
##### Summary
Find the inverse of the matrix

##### Returns
Instance of the inversed matrix

### Properties
#### MatrixType
```csharp
public override Type MatrixType { get }
```
##### Summary
Matrix type

#### MatrixValues
```csharp
public override T MatrixValues { get; set }
```
##### Summary
Matrix data
