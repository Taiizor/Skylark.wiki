<!-- The following is a wiki page written in English in HTML format -->
<h1>Skylark.Standard.Extension.Storage.StorageExtension</h1>

<p><strong>Description:</strong></p>
<p>The <code>StorageExtension</code> class is part of the Skylark.Standard.Extension.Storage namespace and provides extension methods for converting between storage units. It contains methods for converting units synchronously and asynchronously, and for automatically detecting the input unit and converting to all other units.</p>

<p><strong>Properties:</strong></p>
<ul>
  <li><code>Convert</code>: A method that converts a value from one unit to another, given the input unit, output unit, and mode (decimal, binary, etc.).</li>
  <li><code>ConvertAsync</code>: An asynchronous version of the <code>Convert</code> method.</li>
  <li><code>AutoConvert</code>: A method that automatically detects the input unit and converts the value to all other units.</li>
  <li><code>AutoConvertAsync</code>: An asynchronous version of the <code>AutoConvert</code> method.</li>
</ul>

<p><strong>Namespaces:</strong></p>
<ul>
  <li><code>Skylark.Exception</code>: Provides the <code>E</code> class, which represents an exception that is thrown by the <code>Convert</code> and <code>AutoConvert</code> methods.</li>
  <li><code>Skylark.Enum.ClearNumericType</code>: Provides the <code>ECNT</code> enum, which contains values for different types of numeric units.</li>
  <li><code>Skylark.Enum.ModeStorageType</code>: Provides the <code>EMST</code> enum, which contains values for different modes of storage conversion (decimal, binary, etc.).</li>
  <li><code>Skylark.Enum.StorageType</code>: Provides the <code>EST</code> enum, which contains values for different types of storage units.</li>
  <li><code>Skylark.Helper.Converter</code>: Provides the <code>HC</code> class, which contains methods for converting between different data types.</li>
  <li><code>Skylark.Helper.Numeric</code>: Provides the <code>HN</code> class, which contains methods for performing numeric operations.</li>
  <li><code>Skylark.Standard.Helper.Storage.StorageHelper</code>: Provides the <code>HSSH</code> class, which contains helper methods for storage conversion.</li>
  <li><code>Skylark.Standard.Manage.Storage.StorageManage</code>: Provides the <code>MSSM</code> class, which contains constants for default input, output, and mode values, as well as an error message.</li>
  <li><code>Skylark.Struct.Storage.StorageStruct</code>: Provides the <code>SSSS</code> struct, which represents a storage value in all units.</li>
</ul>

<p><strong>Methods:</strong></p>
<ul>
  <li><code>Convert</code></li>
  <ul>
    <li><strong>Description:</strong> Converts a value from one unit to another.</li>
    <li><strong>Parameters:</strong></li>
    <ul>
      <li><code>Value</code>: The value to convert.</li>
      <li><code>Input</code>: The input unit.</li>
      <li><code>Output</code>: The output unit.</li>
      <li><code>Mode</code>: The mode of conversion (decimal