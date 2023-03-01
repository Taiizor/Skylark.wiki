<h1>Detect Class - Skylark.Helper Namespace</h1>
<p>The <code>Detect</code> class provides static methods and properties for detecting the decimal separator character in the current culture. </p>
<!--<p>The <code>Detect</code> class provides static properties and methods for detecting the type of separator character used in numerical values.</p><h2>Namespace</h2><p>The <code>Detect</code> class is defined within the <code>Skylark.Helper</code> namespace.</p>-->
<h2>Fields</h2>
<ul>
    <li>
        <code>Char</code>: Gets the decimal separator character in the current culture.
    </li>
    <li>
        <code>CharCross</code>: Gets the opposite decimal separator character in the current culture.
    </li>
    <li>
        <code>Enum</code>: Gets the <code>SEDT</code> enumeration value that corresponds to the <code>Char</code> field.
    </li>
    <li>
        <code>EnumCross</code>: Gets the <code>SEDT</code> enumeration value that corresponds to the <code>CharCross</code> field.
    </li>
    <li>
        <code>String</code>: Gets the string representation of the <code>Char</code> field.
    </li>
    <li>
        <code>StringCross</code>: Gets the string representation of the <code>CharCross</code> field.
    </li>
</ul>
<h3>DetectType Enumeration</h3>
<p>The <code>SEDT</code> enumeration specifies the type of decimal separator character detected. </p>
<pre>
	<code>public enum DetectType
{
    Dot,
    None,
    Comma
}
</code>
</pre>
<h2>Properties</h2>
<p>
    <code>Char</code>
</p>
<p>Returns the separator character used in numerical values. If the separator character is a dot ('.'), returns '.'; otherwise, returns ','.</p>
<pre>
	<code>public static char Char =&gt; Formula.Contains('.') ? '.' : ',';
</code>
</pre>
<p>
    <code>CharCross</code>
</p>
<p>Returns the opposite separator character of the one used in numerical values. If the separator character is a dot ('.'), returns ','; otherwise, returns '.'.</p>
<pre>
	<code>public static char CharCross =&gt; Char == '.' ? ',' : '.';
</code>
</pre>
<p>
    <code>Enum</code>
</p>
<p>Returns the <code>SEDT</code> value that corresponds to the separator character used in numerical values. If the separator character is a dot ('.'), returns <code>SEDT.Dot</code>; if the separator character is a comma (','), returns <code>SEDT.Comma</code>; otherwise, returns <code>SEDT.None</code>. </p>
<pre>
	<code>public static SEDT Enum =&gt; Char switch
{
    '.' =&gt; SEDT.Dot,
    ',' =&gt; SEDT.Comma,
    _ =&gt; SEDT.None,
};
</code>
</pre>
<p>
    <code>EnumCross</code>
</p>
<p>Returns the <code>SEDT</code> value that corresponds to the opposite separator character of the one used in numerical values. If the separator character is a dot ('.'), returns <code>SEDT.Comma</code>; if the separator character is a comma (','), returns <code>SEDT.Dot</code>; otherwise, returns <code>SEDT.None</code>. </p>
<pre>
	<code>public static SEDT EnumCross =&gt; CharCross switch
{
    '.' =&gt; SEDT.Dot,
    ',' =&gt; SEDT.Comma,
    _ =&gt; SEDT.None,
};
</code>
</pre>
<p>
    <code>String</code>
</p>
<p>Returns a string representation of the separator character used in numerical values. If the separator character is a dot ('.'), returns "."; otherwise, returns ",".</p>
<pre>
	<code>public static string String =&gt; $"{Char}";
</code>
</pre>
<p>
    <code>StringCross</code>
</p>
<p>Returns a string representation of the opposite separator character of the one used in numerical values. If the separator character is a dot ('.'), returns ","; otherwise, returns ".".</p>
<pre>
	<code>public static string StringCross =&gt; $"{CharCross}";
</code>
</pre>
<h2>Methods</h2>
<p>
    <code>private static string Formula</code>
</p>
<p>Returns a string representation of a division formula, used to determine the separator character used in numerical values.</p>
<pre>
	<code>private static string Formula =&gt; $"{10 / 3f}";
</code>
</pre>
<h2>Example Usage</h2>
<p>The following example demonstrates how to use the <code>Detect</code> class to determine the decimal separator character and corresponding enumeration value in the current culture: </p>
<pre>
	<code>using Skylark.Helper;
	using Skylark.Enum;

	class Program
	{
		static void Main()
		{
			// Detect the decimal separator character
			char decimalSeparator = Detect.Char;
			Console.WriteLine($"Decimal separator: {decimalSeparator}");

			// Detect the opposite decimal separator character
			char oppositeDecimalSeparator = Detect.CharCross;
			Console.WriteLine($"Opposite decimal separator: {oppositeDecimalSeparator}");

			// Detect the decimal separator as an Enum value
			DetectType decimalSeparatorEnum = Detect.Enum;
			Console.WriteLine($"Decimal separator Enum: {decimalSeparatorEnum}");

			// Detect the opposite decimal separator as an Enum value
			DetectType oppositeDecimalSeparatorEnum = Detect.EnumCross;
			Console.WriteLine($"Opposite decimal separator Enum: {oppositeDecimalSeparatorEnum}");

			// Get the decimal separator as a string
			string decimalSeparatorString = Detect.String;
			Console.WriteLine($"Decimal separator string: {decimalSeparatorString}");

			// Get the opposite decimal separator as a string
			string oppositeDecimalSeparatorString = Detect.StringCross;
			Console.WriteLine($"Opposite decimal separator string: {oppositeDecimalSeparatorString}");
		}
	}</code>
</pre>	