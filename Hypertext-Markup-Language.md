<!-- Skylark.Standard.Extension.Html.HtmlExtension Class -->

<p>The <strong>HtmlExtension</strong> class provides extension methods for encoding, decoding, minifying, and beautifying HTML strings.</p>

<h2>Namespace</h2>

<p><code>Skylark.Standard.Extension.Html</code></p>

<h2>Methods</h2>

<h3><code>public static string Encode(string Html = MHHM.Html)</code></h3>

<p>Encodes an HTML string using the JavaScript <code>unescape()</code> function.</p>

<h4>Parameters</h4>

<ul>
    <li><code>Html</code> (optional): The HTML string to encode. The default value is <code>MHHM.Html</code>, which is an empty string.</li>
</ul>

<h4>Returns</h4>

<p>The encoded HTML string.</p>

<h4>Exceptions</h4>

<ul>
    <li><code>E</code>: If an exception occurs during encoding, the original exception is rethrown wrapped in a new <code>E</code> exception.</li>
</ul>

<h3><code>public static Task&lt;string&gt; EncodeAsync(string Html = MHHM.Html)</code></h3>

<p>Encodes an HTML string asynchronously using the JavaScript <code>unescape()</code> function.</p>

<h4>Parameters</h4>

<ul>
    <li><code>Html</code> (optional): The HTML string to encode. The default value is <code>MHHM.Html</code>, which is an empty string.</li>
</ul>

<h4>Returns</h4>

<p>A <code>Task&lt;string&gt;</code> that represents the encoded HTML string.</p>

<h4>Exceptions</h4>

<ul>
    <li><code>E</code>: If an exception occurs during encoding, the original exception is rethrown wrapped in a new <code>E</code> exception.</li>
</ul>

<h3><code>public static string Decode(string Html = MHHM.Html)</code></h3>

<p>Decodes an HTML string that was encoded using the <code>Encode()</code> method.</p>

<h4>Parameters</h4>

<ul>
    <li><code>Html</code> (optional): The HTML string to decode. The default value is <code>MHHM.Html</code>, which is an empty string.</li>
</ul>

<h4>Returns</h4>

<p>The decoded HTML string.</p>

<h4>Exceptions</h4>

<ul>
    <li><code>E</code>: If an exception occurs during decoding, the original exception is rethrown wrapped in a new <code>E</code> exception.</li>
</ul>

<h3><code>public static Task&lt;string&gt; DecodeAsync(string Html = MHHM.Html)</code></h3>

<p>Decodes an HTML string asynchronously that was encoded using the <code>Encode()</code> method.</p>

<h4>Parameters</h4>

<ul>
    <li><code>Html</code> (optional): The HTML string to decode. The default value is <code>MHHM.Html</code>, which is an empty string.</li>
</ul>

<h4>Returns</h4>

<p>A <code>Task&lt;string&gt;</code> that represents the decoded HTML string.</p>

<h4>Exceptions</h4>

<ul>
    <li><code>E</code>: If an exception occurs during decoding, the original exception is rethrown wrapped in a new <code>E</code> exception.</li>
</ul>

<h3><code>