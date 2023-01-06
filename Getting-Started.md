## So how do I start?

### Installation
Skylark is distributed via Microsofts package manager [NuGet](https://www.nuget.org). We refer to [this page](https://docs.microsoft.com/en-us/nuget) for detailed descriptions on how to get started/use NuGet. Here is a link to the [Skylark NuGet package](https://www.nuget.org/packages/Skylark).

#### Using NuGet
By Package Manager (PM): 
```sh 
Install-Package Skylark
```

By .NET CLI: 
```sh 
dotnet add package Skylark
```

#### As DLL
Simply place the Skylark DLL into your .NET project and add a reference to it. Please keep in mind that the .NET version of your solution must match with the runtime version of the Skylark DLL (currently compiled with .NET Standard 2.0 & 2.1).

## Example application

The complete example below shows logging in a simple console application, with events sent to the console as well as a date-stamped rolling log file.

**1. Create a new Console Application project**

**2. Install the core Skylark package**

At a shell prompt in the project directory, type:

By Package Manager (PM): 
```sh 
Install-Package Skylark
```

By .NET CLI: 
```sh 
dotnet add package Skylark
```

**3. Add the following code to `Program.cs`**

```csharp
using System;
using Skylark;

namespace SerilogExample
{
    class Program
    {
        static void Main()
        {
            ...
        }
    }
}
```

**4. Run the program**

![Skylark Getting Started Example](https://raw.githubusercontent.com/Taiizor/Skylark/develop/.screenshots/abc.def)