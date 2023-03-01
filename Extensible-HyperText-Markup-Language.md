<!-- Wiki Page for XhtmlExtension class -->
<h1>XhtmlExtension Class</h1>
<p>The <code>XhtmlExtension</code> class is a static class that provides extension methods for minifying and beautifying XHTML code.</p>
<h2>Namespace</h2>
<p>The <code>XhtmlExtension</code> class is defined in the <code>Skylark.Standard.Extension.Xhtml</code> namespace.</p>
<h2>Methods</h2>
<h3>ToMinify Method</h3>
<p>The <code>ToMinify</code> method is a static method that accepts an XHTML string as input and returns a minified version of the input string.</p>
<h4>Method Signature</h4>
<pre><code>public static string ToMinify(string Xhtml = MXXM.Xhtml)</code></pre>
<h4>Parameters</h4>
<ul>
  <li><code>Xhtml</code>: The input XHTML string. Default value is <code>MXXM.Xhtml</code>.</li>
</ul>
<h4>Returns</h4>
<p>The minified version of the input string.</p>
<h4>Exceptions</h4>
<ul>
  <li><code>E</code>: If an error occurs while minifying the input string.</li>
</ul>
<h3>ToMinifyAsync Method</h3>
<p>The <code>ToMinifyAsync</code> method is a static method that accepts an XHTML string as input and returns a task that represents the asynchronous operation of minifying the input string.</p>
<h4>Method Signature</h4>
<pre><code>public static Task&lt;string&gt; ToMinifyAsync(string Xhtml = MXXM.Xhtml)</code></pre>
<h4>Parameters</h4>
<ul>
  <li><code>Xhtml</code>: The input XHTML string. Default value is <code>MXXM.Xhtml</code>.</li>
</ul>
<h4>Returns</h4>
<p>A task that represents the asynchronous operation of minifying the input string.</p>
<h4>Exceptions</h4>
<ul>
  <li><code>E</code>: If an error occurs while minifying the input string.</li>
</ul>
<h3>ToBeauty Method</h3>
<p>The <code>ToBeauty</code> method is a static method that accepts an XHTML string as input and returns a beautified version of the input string.</p>
<h4>Method Signature</h4>
<pre><code>public static string ToBeauty(string Xhtml = MXXM.Xhtml)</code></pre>
<h4>Parameters</h4>
<ul>
  <li><code>Xhtml</code>: The input XHTML string. Default value is <code>MXXM.Xhtml</code>.</li>
</ul>
<h4>Returns</h4>
<p>The beautified version of the input string.</p>
<h4>Exceptions</h4>
<ul>
  <li><code>E</code>: If an error occurs while beautifying the input string.</li>
</ul>
<h3>ToBeautyAsync Method</h3>
<p>The <code>ToBeautyAsync</code> method is a static method that accepts an XHTML string as input and returns a task that represents the asynchronous operation of beautifying the input string.</p>
<h4>Method Signature</h4>
<pre><code>public static Task&lt;string&gt; ToBeautyAsync(string Xhtml = MXXM.Xhtml)</code></pre>
<h4>Parameters</h4>
<ul>
  <li><code>Xhtml</code>: The input XHTML string. Default value is <code>MXXM.Xhtml</code>.</li>