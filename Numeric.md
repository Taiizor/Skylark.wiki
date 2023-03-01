<h1>Numeric Helper Class</h1>
<p>A helper class for numeric operations and conversions.</p>
<h2>Namespace</h2>
<p>Skylark.Helper</p>
<h2>Classes</h2>
<h3>Numeric</h3>
<p>A static class for numeric operations and conversions.</p>
<h4>Constants</h4>
<ul>
    <li>DefaultType = "Dot"</li>
</ul>
<h4>Fields</h4>
<ul>
    <li>Error = "Clear variable not selected."</li>
</ul>
<h4>Methods</h4>
<h5>public static double ToDouble(string Value)</h5>
<p>Converts the specified string representation of a number to an equivalent double-precision floating-point number.</p>
<h5>public static Task&lt;double&gt; ToDoubleAsync(string Value)</h5>
<p>Asynchronously converts the specified string representation of a number to an equivalent double-precision floating-point number.</p>
<h5>public static double ToDouble(decimal Value)</h5>
<p>Converts the specified decimal value to an equivalent double-precision floating-point number.</p>
<h5>public static Task&lt;double&gt; ToDoubleAsync(decimal Value)</h5>
<p>Asynchronously converts the specified decimal value to an equivalent double-precision floating-point number.</p>
<h5>public static decimal ToDecimal(string Value)</h5>
<p>Converts the specified string representation of a number to an equivalent decimal number.</p>
<h5>public static Task&lt;decimal&gt; ToDecimalAsync(string Value)</h5>
<p>Asynchronously converts the specified string representation of a number to an equivalent decimal number.</p>
<h5>public static decimal ToDecimal(double Value)</h5>
<p>Converts the specified double-precision floating-point number to an equivalent decimal number.</p>
<h5>public static Task&lt;decimal&gt; ToDecimalAsync(double Value)</h5>
<p>Asynchronously converts the specified double-precision floating-point number to an equivalent decimal number.</p>
<h5>public static string Numeral(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', string Clear = DefaultType)</h5>
<p>Formats the specified value as a string using the specified formatting options.</p>
<ul>
    <li>Value - The value to format.</li>
    <li>Decimal - Whether to include the decimal part.</li>
    <li>Fraction - Whether to include the fractional part.</li>
    <li>Digit - The number of digits to include in the fractional part.</li>
    <li>Number - The character to use as the placeholder for missing digits.</li>
    <li>Clear - The clear numeric type to use.</li>
</ul>
<h5>public static Task&lt;string&gt; NumeralAsync(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', string Clear = DefaultType)</h5>
<p>Asynchronously formats the specified value as a string using the specified formatting options.</p>
<h5>
public static string Numeral(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', SECNT Clear = ClearType)</h5