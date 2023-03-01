<!-- Wiki Page for the WebExtension class -->
<h1>WebExtension Class</h1>

<p>The WebExtension class provides extension methods for web-related operations such as retrieving the source code, calculating the code-to-text ratio, and getting the web header information of a URL.</p>

<h2>Properties</h2>

<p>The WebExtension class contains the following properties:</p>

<ul>
  <li><code>ECWT.CompressWebType</code>: an enum that specifies the type of web compression to use</li>
  <li><code>EHWT.HttpWebType</code>: an enum that specifies the type of HTTP web request to use</li>
  <li><code>MI.Internal</code>: a class that provides internal management methods</li>
  <li><code>MWWM.WebManage</code>: a class that provides web management methods</li>
</ul>

<h2>Methods</h2>

<h3>Source</h3>

<p><code>public static string Source(string Url = MWWM.Url)</code></p>

<p>This method retrieves the source code of the web page at the specified URL.</p>

<h4>Parameters</h4>

<ul>
  <li><code>Url</code>: (optional) the URL of the web page to retrieve (default: <code>MWWM.Url</code>)</li>
</ul>

<h4>Returns</h4>

<p>A string containing the source code of the web page.</p>

<h4>Exceptions</h4>

<p>If an error occurs while retrieving the web page, a <code>Skylark.Exception</code> is thrown.</p>

<h3>SourceAsync</h3>

<p><code>public static Task&lt;string&gt; SourceAsync(string Url = MWWM.Url)</code></p>

<p>This method retrieves the source code of the web page at the specified URL asynchronously.</p>

<h4>Parameters</h4>

<ul>
  <li><code>Url</code>: (optional) the URL of the web page to retrieve (default: <code>MWWM.Url</code>)</li>
</ul>

<h4>Returns</h4>

<p>A <code>Task&lt;string&gt;</code> that represents the asynchronous operation. The result of the task is a string containing the source code of the web page.</p>

<h4>Exceptions</h4>

<p>If an error occurs while retrieving the web page, a <code>Skylark.Exception</code> is thrown.</p>

<h3>Ratio</h3>

<p><code>public static SWWRS Ratio(string Url = MWWM.Url, bool Separator = MWWM.Separator)</code></p>

<p>This method calculates the code-to-text ratio of the web page at the specified URL.</p>

<h4>Parameters</h4>

<ul>
  <li><code>Url</code>: (optional) the URL of the web page to calculate the ratio for (default: <code>MWWM.Url</code>)</li>
  <li><code>Separator</code>: (optional) a boolean value that specifies whether to use a separator for the returned values (default: <code>MWWM.Separator</code>)</li>
</ul>

<h4>Returns</h4>

<p>A <code>SWWRS</code> struct that contains the following properties:</p>

<ul>
  <li><code>Rate</code>: a string representing the code-to-text ratio of the web page</li>
  <li><code>Total</code>: a string representing the total length of the web page in bytes</li>
  <li><code>Text</code>:
