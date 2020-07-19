# Matrix&lt;T&gt;
## Description
Class representing a mathematical matrix

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Type` | `MatrixType`<br>Matrix type | `get` |
| `T` | `MatrixValues`<br>Matrix data | `get` `set` |


### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| [`Matrix`](common/math/matricies/MatrixT) | `operator` `*`(`...`) |
| [`Matrix`](common/math/matricies/MatrixT) | `operator` `+`([`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; m, [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; n) |
| [`Matrix`](common/math/matricies/MatrixT) | `operator` `-`([`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; m, [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; n) |
| [`Matrix`](common/math/matricies/MatrixT) | `operator` `/`([`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; m, `double` n) |

#### Public  methods
| Returns | Name |
| --- | --- |
| `double` | `GetDeterminant`()<br>Getter for the determinant property |
| [`IMatrix`](common/math/matricies/IMatrixT) | `GetInverse`()<br>Getter for the inverse property |
| [`IMatrix`](common/math/matricies/IMatrixT) | `MatrixOfCofactors`()<br>Calculates the matrix of cofactors |
| [`IMatrix`](common/math/matricies/IMatrixT) | `Transpose`()<br>Transposes the matrix |

#### Protected  methods
| Returns | Name |
| --- | --- |
| [`IMatrix`](common/math/matricies/IMatrixT) | `CalculateInverse`()<br>Find the inverse of the matrix |

## Details
### Summary
Class representing a mathematical matrix

### Example
Supported generic types for parameter `T`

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
 - [`BaseMatrix`](common/math/matricies/BaseMatrixT)&lt;`T`&gt;

### Constructors
#### Matrix [1/3]
```csharp
public Matrix(T values)
```

##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | values | 2D Array of values |

##### Summary
Constructor

##### Example
How to initialize an instance of [Matrix&lt;T&gt;](common/math/matricies/MatrixT)

```csharp
var arrayOfValues = { { 1, 2, 3 }, { 1, 4, 7 } };
var matrix = Matrix<double>(arrayOfValues);
```

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |
| NotSupportedException |  |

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
How to initialize an instance of [Matrix&lt;T&gt;](common/math/matricies/MatrixT) with 1's on the matrix diagonal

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
How to initialize an instance of [Matrix&lt;T&gt;](common/math/matricies/MatrixT)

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
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | m |   |
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | n |   |



#### Operator -
```csharp
public static Matrix operator -(Matrix<T> m, Matrix<T> n)
```

##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | m |   |
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | n |   |

#### Operator * [1/2]
```csharp
public static Matrix operator *(Matrix<T> m, Matrix<T> n)
```

##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | m |   |
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | n |   |

#### Operator * [2/2]
```csharp
public static Matrix operator *(double m, Matrix<T> n)
```

##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `double` | m |   |
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | n |   |



#### Operator /
```csharp
public static Matrix operator /(Matrix<T> m, double n)
```

##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Matrix`](common/math/matricies/MatrixT)&lt;`T`&gt; | m |   |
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



