<h1>Numeric</h1>
<p>A static class containing methods for working with numeric values.</p>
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
public static string Numeral(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', SECNT Clear = ClearType)</h5>




<h1>Numeric Class - Skylark.Helper Namespace</h1>
<p>The <code>Numeric</code> class provides methods for converting numeric values and formatting numbers.</p>
<h2>Namespace</h2>
<p><code>Skylark.Helper</code></p>
<h2>Classes</h2>
<ul>
    <li>Numeric</li>
</ul>
<h2>Methods</h2>
<h3>ToDouble(string Value)</h3>
<p>Returns the <code>double</code> representation of the specified string.</p>
<h3>ToDoubleAsync(string Value)</h3>
<p>Returns a <code>Task&lt;double&gt;</code> that represents the asynchronous operation of converting the specified string to a <code>double</code>.</p>
<h3>ToDouble(decimal Value)</h3>
<p>Returns the <code>double</code> representation of the specified decimal value.</p>
<h3>ToDoubleAsync(decimal Value)</h3>
<p>Returns a <code>Task&lt;double&gt;</code> that represents the asynchronous operation of converting the specified decimal value to a <code>double</code>.</p>
<h3>ToDecimal(string Value)</h3>
<p>Returns the <code>decimal</code> representation of the specified string.</p>
<h3>ToDecimalAsync(string Value)</h3>
<p>Returns a <code>Task&lt;decimal&gt;</code> that represents the asynchronous operation of converting the specified string to a <code>decimal</code>.</p>
<h3>ToDecimal(double Value)</h3>
<p>Returns the <code>decimal</code> representation of the specified <code>double</code> value.</p>
<h3>ToDecimalAsync(double Value)</h3>
<p>Returns a <code>Task&lt;decimal&gt;</code> that represents the asynchronous operation of converting the specified <code>double</code> value to a <code>decimal</code>.</p>
<h3>Numeral(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', string Clear = DefaultType)</h3>
<p>Formats the specified value as a string with the specified number format parameters.</p>
<h3>NumeralAsync(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', string Clear = DefaultType)</h3>
<p>Returns a <code>Task&lt;string&gt;</code> that represents the asynchronous operation of formatting the specified value as a string with the specified number format parameters.</p>
<h3>Numeral(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', SECNT Clear = ClearType)</h3>
<p>Formats the specified value as a string with the specified number format parameters.</p>
<h3>NumeralAsync(object Value, bool Decimal = true, bool Fraction = true, int Digit = 2, char Number = '0', SECNT Clear = ClearType)</h3>
<p>Returns a <code>Task&lt;string&gt;</code> that represents the asynchronous operation of formatting the specified value as a string with the specified number format parameters.</p>