<!-- Wiki Page for JsonExtension class -->

<h1>JsonExtension Class</h1>

<p>The <code>JsonExtension</code> class provides extension methods for working with JSON data in C#.</p>

<h2>Methods</h2>

<h3>ToXml</h3>

<p>Converts JSON to XML. Returns a string.</p>

<h4>Signature</h4>

<pre><code>public static string ToXml(string Json = MJJM.Json, string Root = MJJM.Root, bool Special = MJJM.Special, bool Array = MJJM.Array)</code></pre>

<h4>Parameters</h4>

<ul>
  <li><code>Json</code> (optional, default = MJJM.Json): The JSON string to convert.</li>
  <li><code>Root</code> (optional, default = MJJM.Root): The root element for the resulting XML.</li>
  <li><code>Special</code> (optional, default = MJJM.Special): Whether or not to escape special characters.</li>
  <li><code>Array</code> (optional, default = MJJM.Array): Whether or not to include arrays in the resulting XML.</li>
</ul>

<h4>Returns</h4>

<p>A string representation of the converted XML data.</p>

<h3>ToXmlAsync</h3>

<p>Converts JSON to XML asynchronously. Returns a task of a string.</p>

<h4>Signature</h4>

<pre><code>public static Task&lt;string&gt; ToXmlAsync(string Json = MJJM.Json, string Root = MJJM.Root, bool Special = MJJM.Special, bool Array = MJJM.Array)</code></pre>

<h4>Parameters</h4>

<ul>
  <li><code>Json</code> (optional, default = MJJM.Json): The JSON string to convert.</li>
  <li><code>Root</code> (optional, default = MJJM.Root): The root element for the resulting XML.</li>
  <li><code>Special</code> (optional, default = MJJM.Special): Whether or not to escape special characters.</li>
  <li><code>Array</code> (optional, default = MJJM.Array): Whether or not to include arrays in the resulting XML.</li>
</ul>

<h4>Returns</h4>

<p>A task that represents the asynchronous operation. The task result contains a string representation of the converted XML data.</p>

<h3>ToRead</h3>

<p>Converts JSON to a human-readable format. Returns a string.</p>

<h4>Signature</h4>

<pre><code>public static string ToRead(string Json = MJJM.Json, string Token = MJJM.Token, string Value = MJJM.Value, string Separator = MJJM.Seperator)</code></pre>

<h4>Parameters</h4>

<ul>
  <li><code>Json</code> (optional, default = MJJM.Json): The JSON string to convert.</li>
  <li><code>Token</code> (optional, default = MJJM.Token): The token label to use.</li>
  <li><code>Value</code> (optional, default = MJJM.Value): The value label to use.</li>
  <li><code>Separator</code> (optional, default = MJJM.Seperator): The separator to use between tokens and values.</li>
</ul>

<h4>Returns</h4>

<p>A string representation of the converted JSON data in a human-readable format.</p>

<h3>ToReadAsync</h3>

<p>Converts JSON to a human-readable format asynchronously. Returns a task of a
