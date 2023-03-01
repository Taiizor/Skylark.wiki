<h1 class="title">Encode Class - Skylark.Helper Namespace</h1>
<p class="description">The <code>Encode</code> class provides methods to convert text to bytes and bytes to text using various encoding types.</p>
<h2 id="methods">Methods</h2>
<h3>GetBytes</h3>
<pre><code class="lang-cs">public static byte[] GetBytes(string Text, SEET Encode)
</code></pre>
<p>Converts the specified string to an array of bytes using the specified encoding type.</p>
<h4>Parameters</h4>
<ul>
    <li><code>Text</code>: The string to convert to a byte array.</li>
    <li><code>Encode</code>: The encoding type to use for the conversion.</li>
</ul>
<h4>Returns</h4>
<p>The byte array representation of the input string.</p>
<h4>Exceptions</h4>
<ul>
    <li><code>SE</code>: If the encoding type is not a defined value in the <code>SEET</code> enum.</li>
</ul>
<h3>GetString</h3>
<pre><code class="lang-cs">public static string GetString(byte[] Bytes, SEET Encode)
</code></pre>
<p>Converts the specified byte array to a string using the specified encoding type.</p>
<h4>Parameters</h4>
<ul>
    <li><code>Bytes</code>: The byte array to convert to a string.</li>
    <li><code>Encode</code>: The encoding type to use for the conversion.</li>
</ul>
<h4>Returns</h4>
<p>The string representation of the input byte array.</p>
<h4>Exceptions</h4>
<ul>
    <li><code>SE</code>: If the encoding type is not a defined value in the <code>SEET</code> enum.</li>
</ul>
<h2 id="enums">Enums</h2>
<h3>EncodeType (SEET)</h3>
<p>An enumeration of supported encoding types.</p>
<pre><code class="lang-cs">public enum EncodeType
{
    UTF7,
    UTF8,
    UTF32,
    ASCII,
    Unicode,
    Default,
    BigEndianUnicode
}
</code></pre>
<h2 id="exceptions">Exceptions</h2>
<h3>SE (Skylark.Exception)</h3>
<p>Represents an exception that is thrown when an encoding type is not a defined value in the <code>SEET</code> enum.</p>
<h2 id="static-members">Static Members</h2>
<h3>ErrorMessage (private const string)</h3>
<p>A constant string that contains the error message to use when an invalid encoding type is specified.</p>
<h3>GetEncoding (private extension method)</h3>
<pre><code class="lang-cs">private static Encoding GetEncoding(this SEET EncodeType, bool UseUtf8IfNotValid = false, string ErrorMessage = ErrorMessage)
</code></pre>
<p>Retrieves the <code>Encoding</code> object for the specified encoding type.</p>
<h4>Parameters</h4>
<ul>
    <li><code>EncodeType</code>: The encoding type to retrieve the <code>Encoding</code> object for.</li>
    <li><code>UseUtf8IfNotValid</code>: A flag indicating whether to use UTF-8 encoding if the specified encoding type is not valid.</li>
    <li><code>ErrorMessage</code>: The error message to use if the specified encoding type is not valid.</li>
</ul>
<h4>Returns</h4>
<p>The <code>Encoding</code> object for the specified encoding type.</p>
<h4>Exceptions</h4>
<ul>
    <li><code>SE</code>: If the encoding type is not a defined value in the <code>SEET</code> enum and <code>UseUtf8IfNotValid</code> is <code>false</code>.</li>
</ul>