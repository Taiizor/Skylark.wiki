<h1>UrlExtension Class - Skylark.Standard.Helper Namespace</h1>

<p>The <code>UrlExtension</code> class provides extension methods for encoding and decoding URLs.</p>

<h2>Namespace</h2>

<pre><code>Skylark.Standard.Extension.Url</code></pre>

<h2>Assembly</h2>

<pre><code>Skylark.Standard.dll</code></pre>

<h2>Inheritance</h2>

<pre><code>System.Object &gt; UrlExtension</code></pre>

<h2>Syntax</h2>

<pre><code>public static class UrlExtension</code></pre>

<h2>Methods</h2>

<dl>
  <dt><code>public static string Encode(string Url = MUUM.Url)</code></dt>
  <dd>Encodes the specified URL.</dd>
  
  <dt><code>public static Task&lt;string&gt; EncodeAsync(string Url = MUUM.Url)</code></dt>
  <dd>Encodes the specified URL asynchronously.</dd>
  
  <dt><code>public static string Decode(string Url = MUUM.Url)</code></dt>
  <dd>Decodes the specified URL.</dd>
  
  <dt><code>public static Task&lt;string&gt; DecodeAsync(string Url = MUUM.Url)</code></dt>
  <dd>Decodes the specified URL asynchronously.</dd>
</dl>

<h2>Remarks</h2>

<p>The <code>UrlExtension</code> class provides a convenient way to encode and decode URLs. The <code>Encode</code> method takes a URL as input and returns the encoded version of the URL. The <code>Decode</code> method takes an encoded URL as input and returns the original URL.</p>

<h2>Examples</h2>

<p>The following example demonstrates how to use the <code>Encode</code> and <code>Decode</code> methods:</p>

<pre><code>// Encode a URL
string encodedUrl = UrlExtension.Encode("https://www.example.com?param1=value1&amp;param2=value2");
Console.WriteLine("Encoded URL: " + encodedUrl);

// Decode the URL
string decodedUrl = UrlExtension.Decode(encodedUrl);
Console.WriteLine("Decoded URL: " + decodedUrl);
</code></pre>

<p>Output:</p>

<pre><code>Encoded URL: https%3A%2F%2Fwww.example.com%3Fparam1%3Dvalue1%26param2%3Dvalue2
Decoded URL: https://www.example.com?param1=value1&amp;param2=value2
</code></pre>