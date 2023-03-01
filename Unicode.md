<!-- Skylark.Standard.Extension.Unicode.UnicodeExtension wiki page -->

<h1>Skylark.Standard.Extension.Unicode.UnicodeExtension Class</h1>

<p>The <code>Skylark.Standard.Extension.Unicode.UnicodeExtension</code> class is a static class that provides extension methods for converting text to ASCII and ASCII to text.</p>

<h2>Namespace</h2>

<p><code>Skylark.Standard.Extension.Unicode</code></p>

<h2>Methods</h2>

<h3><code>TextToASCII(string Text = MUUM.Text, char Split = MUUM.Split, EET Encode = MUUM.Encode): string</code></h3>

<p>Converts text to ASCII.</p>

<h4>Parameters:</h4>

<ul>
    <li><code>Text</code>: (optional) The text to convert. Defaults to <code>MUUM.Text</code>.</li>
    <li><code>Split</code>: (optional) The character to use as a delimiter when splitting the bytes. Defaults to <code>MUUM.Split</code>.</li>
    <li><code>Encode</code>: (optional) The encoding to use. Defaults to <code>MUUM.Encode</code>.</li>
</ul>

<h4>Returns:</h4>

<p>A string representing the ASCII bytes of the input text.</p>

<h4>Exceptions:</h4>

<ul>
    <li><code>E</code>: If an error occurs during conversion, an exception is thrown.</li>
</ul>

<h3><code>TextToASCIIAsync(string Text = MUUM.Text, char Split = MUUM.Split, EET Encode = MUUM.Encode): Task&lt;string&gt;</code></h3>

<p>Converts text to ASCII asynchronously.</p>

<h4>Parameters:</h4>

<ul>
    <li><code>Text</code>: (optional) The text to convert. Defaults to <code>MUUM.Text</code>.</li>
    <li><code>Split</code>: (optional) The character to use as a delimiter when splitting the bytes. Defaults to <code>MUUM.Split</code>.</li>
    <li><code>Encode</code>: (optional) The encoding to use. Defaults to <code>MUUM.Encode</code>.</li>
</ul>

<h4>Returns:</h4>

<p>A task representing the asynchronous operation that returns a string representing the ASCII bytes of the input text.</p>

<h3><code>ASCIIToText(string ASCII = MUUM.ASCII, char Split = MUUM.Split, EET Encode = MUUM.Encode): string</code></h3>

<p>Converts ASCII to text.</p>

<h4>Parameters:</h4>

<ul>
    <li><code>ASCII</code>: (optional) The ASCII bytes to convert. Defaults to <code>MUUM.ASCII</code>.</li>
    <li><code>Split</code>: (optional) The character to use as a delimiter when splitting the bytes. Defaults to <code>MUUM.Split</code>.</li>
    <li><code>Encode</code>: (optional) The encoding to use. Defaults to <code>MUUM.Encode</code>.</li>
</ul>

<h4>Returns:</h4>

<p>A string representing the text of the input ASCII bytes.</p>

<h4>Exceptions:</h4>

<ul>
    <li><code>E</code>: If an error occurs during conversion, an exception is thrown.</li>
</ul>

<h3><code>ASCIIToTextAsync(string ASCII = MUUM.ASCII, char Split = MUUM.Split, EET Encode = MUUM.Encode): Task&lt;string&gt;