<h1>Numeric Class - Skylark.Helper Namespace</h1>
<p>The <code>Numeric</code> class provides methods for converting numeric values and formatting numbers.</p>
<!--<h2>Namespace</h2>
<p><code>Skylark.Helper</code></p>
<h2>Classes</h2>
<ul>
    <li>Numeric</li>
</ul>-->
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