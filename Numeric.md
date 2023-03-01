<html>
<head>
	<title>Numeric Helper Class</title>
</head>
<body>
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
