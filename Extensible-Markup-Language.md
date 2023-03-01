<!-- Wiki Page for XmlExtension class in HTML format -->
<h1>XmlExtension Class</h1>

<p>The <code>XmlExtension</code> class is a collection of extension methods for XML manipulation. This class contains the following methods:</p>

<h2>Methods</h2>

<h3><code>public static string ToJson(string Xml = MXXM.Xml, bool Format = MXXM.Format, bool Root = MXXM.Root)</code></h3>

<p>Converts an XML string to a JSON string.</p>

<h4>Parameters:</h4>

<ul>
  <li><code>Xml</code> (optional): The XML string to convert. Default value is <code>MXXM.Xml</code>.</li>
  <li><code>Format</code> (optional): A flag indicating whether the output should be indented or not. Default value is <code>MXXM.Format</code>.</li>
  <li><code>Root</code> (optional): A flag indicating whether to include the root element in the output. Default value is <code>MXXM.Root</code>.</li>
</ul>

<h4>Returns:</h4>

<p>A JSON string representing the XML document.</p>

<h4>Exceptions:</h4>

<ul>
  <li><code>E</code>: If an exception occurs while converting the XML to JSON.</li>
</ul>

<h3><code>public static Task&lt;string&gt; ToJsonAsync(string Xml = MXXM.Xml, bool Format = MXXM.Format, bool Root = MXXM.Root)</code></h3>

<p>Converts an XML string to a JSON string asynchronously.</p>

<h4>Parameters:</h4>

<ul>
  <li><code>Xml</code> (optional): The XML string to convert. Default value is <code>MXXM.Xml</code>.</li>
  <li><code>Format</code> (optional): A flag indicating whether the output should be indented or not. Default value is <code>MXXM.Format</code>.</li>
  <li><code>Root</code> (optional): A flag indicating whether to include the root element in the output. Default value is <code>MXXM.Root</code>.</li>
</ul>

<h4>Returns:</h4>

<p>A task representing the asynchronous operation that returns a JSON string representing the XML document.</p>

<h4>Exceptions:</h4>

<ul>
  <li><code>E</code>: If an exception occurs while converting the XML to JSON.</li>
</ul>

<h3><code>public static string ToBeauty(string Xml = MXXM.Xml)</code></h3>

<p>Beautifies an XML string.</p>

<h4>Parameters:</h4>

<ul>
  <li><code>Xml</code> (optional): The XML string to beautify. Default value is <code>MXXM.Xml</code>.</li>
</ul>

<h4>Returns:</h4>

<p>A beautified XML string.</p>

<h4>Exceptions:</h4>

<ul>
  <li><code>E</code>: If an exception occurs while beautifying the XML string.</li>
</ul>

<h3><code>public static Task&lt;string&gt; ToBeautyAsync(string Xml = MXXM.Xml)</code></h3>

<p>Beautifies an XML string asynchronously.</p>

<h4>Parameters:</h4>

<ul>
  <li><code>Xml</code> (optional): The XML string to beautify. Default value is <code>MXXM.Xml</code>.</li>
</ul>

<h4>Returns:</h4>