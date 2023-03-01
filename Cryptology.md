<!-- Wiki Page for CryptologyExtension Class in HTML format -->

<h1>CryptologyExtension Class</h1>

<p>The CryptologyExtension class contains extension methods for cryptographic operations such as converting text to Base64, encrypting text with AES, and generating MD5 hash values.</p>

<h2>Namespace</h2>

<p>The CryptologyExtension class is defined in the Skylark.Standard.Extension.Cryptology namespace.</p>

<h2>Methods</h2>

<h3>TextToBase</h3>

<p>Converts a text string to a Base64-encoded string.</p>

<h4>Syntax</h4>

<pre><code>public static string TextToBase(string Text = MCCM.Text, EET Encode = MCCM.Encode)</code></pre>

<h4>Parameters</h4>

<ul>
    <li><b>Text</b> (string): The text string to be converted to Base64. The default value is <code>MCCM.Text</code>.</li>
    <li><b>Encode</b> (EET): The encoding type of the text string. The default value is <code>MCCM.Encode</code>.</li>
</ul>

<h4>Return Value</h4>

<p>A string that represents the Base64-encoded version of the input text.</p>

<h4>Exceptions</h4>

<ul>
    <li><b>E</b>: Throws an E exception if an error occurs.</li>
</ul>

<h3>TextToBaseAsync</h3>

<p>Asynchronously converts a text string to a Base64-encoded string.</p>

<h4>Syntax</h4>

<pre><code>public static Task&lt;string&gt; TextToBaseAsync(string Text = MCCM.Text, EET Encode = MCCM.Encode)</code></pre>

<h4>Parameters</h4>

<ul>
    <li><b>Text</b> (string): The text string to be converted to Base64. The default value is <code>MCCM.Text</code>.</li>
    <li><b>Encode</b> (EET): The encoding type of the text string. The default value is <code>MCCM.Encode</code>.</li>
</ul>

<h4>Return Value</h4>

<p>A task that represents the asynchronous operation. The task result is a string that represents the Base64-encoded version of the input text.</p>

<h3>TextToAes</h3>

<p>Encrypts a text string with the Advanced Encryption Standard (AES) algorithm.</p>

<h4>Syntax</h4>

<pre><code>public static string TextToAes(string Text = MCCM.Text, string IV = MCCM.IV, string Key = MCCM.Key, CipherMode Mode = MCCM.Cipher, EET Encode = MCCM.Encode)</code></pre>

<h4>Parameters</h4>

<ul>
    <li><b>Text</b> (string): The text string to be encrypted. The default value is <code>MCCM.Text</code>.</li>
    <li><b>IV</b> (string): The initialization vector (IV) to use for the AES algorithm. The default value is <code>MCCM.IV</code>.</li>
    <li><b>Key</b> (string): The key to use for the AES algorithm. The default value is <code>MCCM.Key</code>.</li>
    <li><b>Mode</b> (CipherMode): The cipher mode to use for the AES algorithm. The default value is <code>MCCM.Cipher</code>.</li>
    <li><b>
