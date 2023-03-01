<h1>Converter Class - Skylark.Helper Namespace</h1>
<p>The <code>Converter</code> class provides methods to convert between different enumerations used in the Skylark library. The supported enumeration types are:</p>
<ul>
    <li><code>AlphabeticPasswordType</code> (SEAPT)</li>
    <li><code>ClearNumericType</code> (SECNT)</li>
    <li><code>CompressWebType</code> (SECWT)</li>
    <li><code>HttpWebType</code> (SEHWT)</li>
    <li><code>ModeStorageType</code> (SEMST)</li>
    <li><code>QueryDomainType</code> (SEQDT)</li>
    <li><code>SpecialPasswordType</code> (SESLPT)</li>
    <li><code>SimilarPasswordType</code> (SESRPT)</li>
    <li><code>StorageType</code> (SEST)</li>
    <li><code>TimeType</code> (SETET)</li>
    <li><code>TaxType</code> (SETXT)</li>
</ul>
<p>The <code>Converter</code> class contains the following methods:</p>
<ul>
    <li><code>Convert(string Type, SEST Back = SEST.Bit)</code></li>
    <li><code>Convert(string Type, SEQDT Back = SEQDT.TXT)</code></li>
    <li><code>Convert(string Type, SECNT Back = SHN.ClearType)</code></li>
    <li><code>Convert(string Type, SEMST Back = SEMST.Toucan)</code></li>
    <li><code>Convert(string Type, SETET Back = SETET.Attosecond)</code></li>
    <li><code>Convert(string Type, SETXT Back = SETXT.Amount)</code></li>
    <li><code>Convert(string Type, SESRPT Back = SESRPT.Jaccard)</code></li>
    <li><code>Convert(string Type, SESLPT Back = SESLPT.Mixed)</code></li>
    <li><code>Convert(string Type, SECWT Back = SECWT.None)</code></li>
    <li><code>Check(string str1, string str2)</code></li>
    <li><code>TryGetEnum&lt;TEnum&gt;(string value, out TEnum result)</code></li>
</ul>
<p>The <code>Check</code> method is a private helper method that checks if a given string matches an enumeration value.</p>
<p>The <code>TryGetEnum</code> method is a generic helper method that tries to parse a string into an enumeration value of the specified type.</p>
<h2>Example Usage</h2>
<p>The following example demonstrates how to use the <code>Converter</code> class to convert a string to an enumeration value:</p>
<pre><code class="language-csharp">using Skylark.Enum;
using Skylark.Helper;

string input = "Bit";
StorageType result = Converter.Convert(input);

Console.WriteLine(result); // Outputs "Bit"</code></pre>