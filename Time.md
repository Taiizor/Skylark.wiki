<!-- Wiki Page for Skylark.Standard.Extension.Time.TimeExtension class -->

<h1><strong>Skylark.Standard.Extension.Time.TimeExtension Class</strong></h1>

<p>The <code>TimeExtension</code> class is a static class that contains extension methods for the <code>double</code> data type to perform time conversions. It is a part of the Skylark.Standard namespace and can be found in the Skylark.Standard.Extension.Time namespace. </p>

<h2><strong>Syntax</strong></h2>

<pre><code>using E = Skylark.Exception;
using ECNT = Skylark.Enum.ClearNumericType;
using ETT = Skylark.Enum.TimeType;
using HC = Skylark.Helper.Converter;
using HN = Skylark.Helper.Numeric;
using HTTH = Skylark.Standard.Helper.Time.TimeHelper;
using MTTM = Skylark.Standard.Manage.Time.TimeManage;
using STTS = Skylark.Struct.Time.TimeStruct;

namespace Skylark.Standard.Extension.Time
{
    public static class TimeExtension
    {
        public static double Convert(double Value = MTTM.Value, string Input = MTTM.DefaultInput, string Output = MTTM.DefaultOutput);
        public static Task&lt;double&gt; ConvertAsync(double Value = MTTM.Value, string Input = MTTM.DefaultInput, string Output = MTTM.DefaultOutput);
        public static double Convert(double Value = MTTM.Value, ETT Input = MTTM.InputType, ETT Output = MTTM.OutputType);
        public static Task&lt;double&gt; ConvertAsync(double Value = MTTM.Value, ETT Input = MTTM.InputType, ETT Output = MTTM.OutputType);
        public static STTS AutoConvert(double Value = MTTM.Value, string Input = MTTM.DefaultInput);
        public static Task&lt;STTS&gt; AutoConvertAsync(double Value = MTTM.Value, string Input = MTTM.DefaultInput);
        public static STTS AutoConvert(double Value = MTTM.Value, ETT Input = MTTM.InputType);
        public static Task&lt;STTS&gt; AutoConvertAsync(double Value = MTTM.Value, ETT Input = MTTM.InputType);
    }
}</code></pre>

<h2><strong>Methods</strong></h2>

<table>
<thead>
<tr>
<th><strong>Name</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><code>Convert(double Value, string Input, string Output)</code></td>
<td>Converts a time value from one unit to another specified unit.</td>
</tr>
<tr>
<td><code>ConvertAsync(double Value, string Input, string Output)</code></td>
<td>Asynchronously converts a time value from one unit to another specified unit.</td>
</tr>
<tr>
<td><code>Convert(double Value, ETT Input, ETT Output)</code></td>
<td>Converts a time value from one <code>ETT</code> enum value to another specified <code>ETT</code> enum value.</td>
</tr>
<tr>
<td><code>ConvertAsync(double Value, ETT Input, ETT Output)</code></td>
<td>Asynchronously converts a time value from one <code>ETT</code> enum value to another specified <code>ETT</code> enum value.</td>
</tr>
<tr>
<td><code>AutoConvert(double Value, string Input)</code></td>
<td>Automatically detects the input time unit and converts the value to all available units.</td>
</tr>
<tr>
<td><code>Auto