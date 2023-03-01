<h1>Format Class - Skylark.Helper Namespace</h1>
<p>The <code>Format</code> class that provides various formatting methods.</p>
<h2>Methods</h2>
<table>
	<tr>
		<th>Method</th>
		<th>Description</th>
		<th>Parameters</th>
		<th>Returns</th>
	</tr>
	<tr>
		<td>Formatter(object Format, bool Case, bool Invariant = true)</td>
		<td>Returns the formatted string with specified case.</td>
		<td>Format (object): The input string to be formatted. Case (bool): If true, the output string will be uppercase. If false, the output string will be lowercase. Invariant (bool): If true, the formatting operation will use the invariant culture. The default value is true.</td>
		<td>string: The formatted string.</td>
	</tr>
	<tr>
		<td>FormatterAsync(object Format, bool Case, bool Invariant = true)</td>
		<td>Returns a task that asynchronously performs the Formatter method with specified case.</td>
		<td>Format (object): The input string to be formatted. Case (bool): If true, the output string will be uppercase. If false, the output string will be lowercase. Invariant (bool): If true, the formatting operation will use the invariant culture. The default value is true.</td>
		<td>Task&lt;string&gt;: A task that represents the asynchronous operation. The task result contains the formatted string.</td>
	</tr>
	<tr>
		<td>Formatter(string Format, bool Case, bool Invariant = true)</td>
		<td>Returns the formatted string with specified case.</td>
		<td>Format (string): The input string to be formatted. Case (bool): If true, the output string will be uppercase. If false, the output string will be lowercase. Invariant (bool): If true, the formatting operation will use the invariant culture. The default value is true.</td>
		<td>string: The formatted string.</td>
	</tr>
	<tr>
		<td>FormatterAsync(string Format, bool Case, bool Invariant = true)</td>
		<td>Returns a task that asynchronously performs the Formatter method with specified case.</td>
		<td>Format (string): The input string to be formatted. Case (bool): If true, the output string will be uppercase. If false, the output string will be lowercase. Invariant (bool): If true, the formatting operation will use the invariant culture. The default value is true.</td>
		<td>Task&lt;string&gt;: A task that represents the asynchronous operation. The task result contains the formatted string.</td>
	</tr>
	<tr>
		<td>Formatter(object Format, params object[] Args)</td>
		<td>Returns the formatted string with specified arguments.</td>
		<td>Format (object): The input string to be formatted. Args (params object[]): An array of arguments to be used in the formatting operation.</td>
		<td>string: The formatted string.</td>
	</tr>
	<tr>
		<td>FormatterAsync(object Format, params object[] Args)</td>
		<td>Returns a task that asynchronously performs the Formatter method with specified arguments.</td>
		<td>Format (object): The input string to be formatted. Args (params object[]): An array of arguments to be used in the formatting operation.</td>
		<td>Task&lt;string&gt;: A task that represents the asynchronous operation. The task result contains the formatted string.</td>
	</tr>
</table>