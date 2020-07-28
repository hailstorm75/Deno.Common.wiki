# FileMan

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`SearchInDirectory`](wiki#searchindirectory)(`string` name, `string` rootDirectory, `CancellationToken` ct, `EntityType` type, `string` hint)<br>Searches for an entity of given `name` and `type` in a `rootDirectory` |

## Details
### Constructors
#### FileMan
```csharp
public FileMan()
```

### Methods
#### SearchInDirectory
```csharp
public static void SearchInDirectory(string name, string rootDirectory, CancellationToken ct, EntityType type, string hint)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | Entity name |
| `string` | rootDirectory | Directory to search in |
| `CancellationToken` | ct | Cancellation token |
| `EntityType` | type | Type of searched entity |
| `string` | hint | Possible directory name containing given entity |

##### Summary
Searches for an entity of given `name` and `type` in a `rootDirectory`
