## So how do I start?

### Installation
Skylark is distributed via Microsofts package manager [NuGet](https://www.nuget.org). We refer to [this page](https://docs.microsoft.com/en-gb/nuget) for detailed descriptions on how to get started/use NuGet. Here is a link to the [Skylark NuGet package](https://www.nuget.org/packages/Skylark).

#### Using NuGet
By Package Manager (PM): 
```sh 
Install-Package Skylark
Install-Package Skylark.Standard
```

By .NET CLI: 
```sh 
dotnet add package Skylark
dotnet add package Skylark.Standard
```

#### As DLL
Simply place the Skylark DLL into your .NET project and add a reference to it. Please keep in mind that the .NET version of your solution must match with the runtime version of the Skylark DLL (currently compiled with .NET Standard 2.0 & 2.1).

## Example application

The complete example below shows you how to encrypt and decrypt a url address.

**1. Create a new Console Application project**

**2. Install the Skylark package**

At a shell prompt in the project directory, type:

By Package Manager (PM): 
```sh 
Install-Package Skylark
Install-Package Skylark.Standard
```

By .NET CLI: 
```sh 
dotnet add package Skylark
dotnet add package Skylark.Standard
```

**3. Add the following code to `Program.cs`**

```csharp
using Skylark.Standard.Extension.Url;

namespace SkylarkExample
{
    internal class Program
    {
        static void Main()
        {
            string Encode = UrlExtension.Encode(Url);
            Console.WriteLine(Encode);

            string Decode = UrlExtension.Decode(Encode);
            Console.WriteLine(Decode);
        }
    }
}
```

**4. Run the program**

![Skylark Getting Started Example](/Taiizor/Skylark/wiki/Images/Getting-Started-Example.png)