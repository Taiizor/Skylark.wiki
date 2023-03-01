# PortExtension Class

`PortExtension` class provides extension methods for working with ports in .NET applications.

## Namespace

`Skylark.Standard.Extension.Port`

## Methods

### Info(int Port = MPPM.Port) : string

Returns the protocol associated with the specified port number.

#### Parameters

- `Port` (optional): An integer value representing the port number. If not specified, the default value `MPPM.Port` will be used.

#### Returns

A string value representing the protocol associated with the specified port number.

#### Exceptions

- `Skylark.Exception`: If an error occurs while processing.

### InfoAsync(int Port = MPPM.Port) : Task&lt;string&gt;

Returns the protocol associated with the specified port number asynchronously.

#### Parameters

- `Port` (optional): An integer value representing the port number. If not specified, the default value `MPPM.Port` will be used.

#### Returns

A `Task<string>` representing the asynchronous operation that returns a string value representing the protocol associated with the specified port number.

#### Exceptions

- `Skylark.Exception`: If an error occurs while processing.

### Info(int[] Ports = null) : Dictionary&lt;int, string&gt;

Returns a dictionary that maps port numbers to the protocols associated with the specified port numbers.

#### Parameters

- `Ports` (optional): An array of integer values representing the port numbers. If not specified, the default value `MPPM.Ports` will be used.

#### Returns

A dictionary that maps port numbers to the protocols associated with the specified port numbers.

#### Exceptions

- `Skylark.Exception`: If an error occurs while processing.

### InfoAsync(int[] Ports = null) : Task&lt;Dictionary&lt;int, string&gt;&gt;

Returns a dictionary that maps port numbers to the protocols associated with the specified port numbers asynchronously.

#### Parameters

- `Ports` (optional): An array of integer values representing the port numbers. If not specified, the default value `MPPM.Ports` will be used.

#### Returns

A `Task<Dictionary<int, string>>` representing the asynchronous operation that returns a dictionary that maps port numbers to the protocols associated with the specified port numbers.

#### Exceptions

- `Skylark.Exception`: If an error occurs while processing.

### Scan(string Address = MPPM.Address, int Port = MPPM.Port, int Timeout = MPPM.Timeout) : PortType

Scans the specified port on the specified host to determine whether it is open or closed.

#### Parameters

- `Address` (optional): A string value representing the host to scan. If not specified, the default value `MPPM.Address` will be used.
- `Port` (optional): An integer value representing the port number to scan. If not specified, the default value `MPPM.Port` will be used.
- `Timeout` (optional): An integer value representing the timeout in milliseconds for the scan operation. If not specified, the default value `MPPM.Timeout` will be used.

#### Returns

A `PortType` value representing the status of the specified port on the specified host.

#### Exceptions

- None.

### ScanAsync(string Address = MPPM.Address, int Port = MPPM.Port, int Timeout = MPPM.Timeout) : Task&lt;PortType&gt;

Scans the specified port on the specified host to determine whether it is open or closed asynchronously.

#### Parameters

- `Address` (optional): A string value representing the host to scan. If not specified, the default value `MPPM.Address` will be used.
- `Port` (optional): An integer value