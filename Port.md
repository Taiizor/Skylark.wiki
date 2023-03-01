## Class Documentation: PortExtension

### Namespace: Skylark.Standard.Extension.Port

A static class that provides extension methods for managing ports.


#### Method: Info

```csharp
public static string Info(int Port = MPPM.Port)
```

Gets the name of the service that uses the specified port.

##### Parameters

| Name | Type | Description |
| --- | --- | --- |
| Port | int | The port number to get the service name of. The default value is `MPPM.Port`. |

##### Returns

| Type | Description |
| --- | --- |
| string | The name of the service that uses the specified port. |

##### Exceptions

| Type | Description |
| --- | --- |
| E | If an exception occurs while retrieving the service name, an exception of type `E` will be thrown with the original exception as the inner exception. |

#### Method: InfoAsync

```csharp
public static Task<string> InfoAsync(int Port = MPPM.Port)
```

Gets the name of the service that uses the specified port asynchronously.

##### Parameters

| Name | Type | Description |
| --- | --- | --- |
| Port | int | The port number to get the service name of. The default value is `MPPM.Port`. |

##### Returns

| Type | Description |
| --- | --- |
| Task\<string> | A task that represents the asynchronous operation. The task result contains the name of the service that uses the specified port. |

##### Exceptions

| Type | Description |
| --- | --- |
| E | If an exception occurs while retrieving the service name, an exception of type `E` will be thrown with the original exception as the inner exception. |

#### Method: Info

```csharp
public static Dictionary<int, string> Info(int[] Ports = null)
```

Gets the names of the services that use the specified ports.

##### Parameters

| Name | Type | Description |
| --- | --- | --- |
| Ports | int[] | An array of port numbers to get the service names of. The default value is `null`, which means all the ports in the `PortManage.Ports` array will be used. |

##### Returns

| Type | Description |
| --- | --- |
| Dictionary\<int, string> | A dictionary that contains the port numbers and their corresponding service names. |

##### Exceptions

| Type | Description |
| --- | --- |
| E | If an exception occurs while retrieving the service names, an exception of type `E` will be thrown with the original exception as the inner exception. |

#### Method: InfoAsync

```csharp
public static Task<Dictionary<int, string>> InfoAsync(int[] Ports = null)
```

Gets the names of the services that use the specified ports asynchronously.

##### Parameters

| Name | Type | Description |
| --- | --- | --- |
| Ports | int[] | An array of port numbers to get the service names of. The default value is `null`, which means all the ports in the `PortManage.Ports` array will be used. |

##### Returns

| Type | Description |
| --- | --- |
| Task\<Dictionary<int, string>> | A task that represents the asynchronous operation. The task result contains a dictionary that contains the port numbers and their corresponding service names. |

##### Exceptions

| Type | Description |
| --- | --- |
| E | If an exception occurs while retrieving the service names, an exception of type `E` will be thrown with the original exception as the inner exception. |

#### Method: Scan

```csharp
public static PortType Scan(string Address = MPPM.Address, int Port = MPPM.Port, int Timeout = MPPM