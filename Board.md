<h1>Board</h1>
<p>The <code>Board</code> class provides functions to manage a clipboard object. </p>
<h2>Functions</h2>
<h3>Copy</h3>
<p>Copies the given object to the clipboard.</p>
<pre>
	<code>public static void Copy(object Value)
</code>
</pre>
<p>
    <b>Parameters:</b>
</p>
<ul>
    <li>
        <code>Value</code>: The object to copy to the clipboard.
    </li>
</ul>
<h3>CopyAsync</h3>
<p>Copies the given object to the clipboard asynchronously.</p>
<pre>
	<code>public static Task CopyAsync(object Value)
</code>
</pre>
<p>
    <b>Parameters:</b>
</p>
<ul>
    <li>
        <code>Value</code>: The object to copy to the clipboard.
    </li>
</ul>
<h3>Paste</h3>
<p>Retrieves the object from the clipboard.</p>
<pre>
	<code>public static object Paste(bool Clear = false, object Back = null)
</code>
</pre>
<p>
    <b>Parameters:</b>
</p>
<ul>
    <li>
        <code>Clear</code> (optional): If <code>true</code>, clears the clipboard after retrieving the object. Default is <code>false</code>.
    </li>
    <li>
        <code>Back</code> (optional): The object to return if the clipboard is empty. Default is <code>null</code>.
    </li>
</ul>
<h3>PasteAsync</h3>
<p>Retrieves the object from the clipboard asynchronously.</p>
<pre>
	<code>public static Task&lt;object&gt; PasteAsync(bool Clear = false, object Back = null)
</code>
</pre>
<p>
    <b>Parameters:</b>
</p>
<ul>
    <li>
        <code>Clear</code> (optional): If <code>true</code>, clears the clipboard after retrieving the object. Default is <code>false</code>.
    </li>
    <li>
        <code>Back</code> (optional): The object to return if the clipboard is empty. Default is <code>null</code>.
    </li>
</ul>
<p>
    <b>Example Usage:</b>
</p>
<pre>
	<code>// Copy a string to the clipboard
string myString = "Hello, world!";
Board.Copy(myString);
// Retrieve the string from the clipboard
string retrievedString = (string)Board.Paste();
Console.WriteLine(retrievedString);
</code>
</pre>
<p>
    <b>Note:</b> These functions use an <code>object</code> to store the clipboard content, which can hold any type of object. If you store a value type (such as an <code>int</code> or <code>bool</code>) in the clipboard, be sure to cast it back to the correct type when you retrieve it.
</p>