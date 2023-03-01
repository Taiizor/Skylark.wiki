<!-- Wiki Page for CssExtension class -->
<h1><strong>CssExtension Class</strong></h1>

<p>The <strong>CssExtension</strong> class contains extension methods for CSS minification and beautification using NUglify and WebMarkupMin libraries.</p>

<h2><strong>Methods</strong></h2>

<h3><code>ToMinify(string Css = MCCM.Css)</code></h3>

<p>Minifies the CSS string using NUglify's KristensenCssMinifier.</p>

<h4><strong>Parameters</strong></h4>

<ul>
    <li><strong>Css</strong>: The CSS string to be minified.</li>
</ul>

<h4><strong>Returns</strong></h4>

<p>A string containing the minified CSS code.</p>

<h4><strong>Exceptions</strong></h4>

<ul>
    <li><strong>Skylark.Exception</strong>: Throws an exception if the minification process encounters an error.</li>
</ul>

<h3><code>Task&lt;string&gt; ToMinifyAsync(string Css = MCCM.Css)</code></h3>

<p>Asynchronously minifies the CSS string using NUglify's KristensenCssMinifier.</p>

<h4><strong>Parameters</strong></h4>

<ul>
    <li><strong>Css</strong>: The CSS string to be minified.</li>
</ul>

<h4><strong>Returns</strong></h4>

<p>A <code>Task&lt;string&gt;</code> containing the minified CSS code.</p>

<h3><code>ToBeauty(string Css = MCCM.Css)</code></h3>

<p>Beautifies the CSS string using NUglify's Uglify.Css method with <code>CssSettings.Pretty()</code>.</p>

<h4><strong>Parameters</strong></h4>

<ul>
    <li><strong>Css</strong>: The CSS string to be beautified.</li>
</ul>

<h4><strong>Returns</strong></h4>

<p>A string containing the beautified CSS code.</p>

<h4><strong>Exceptions</strong></h4>

<ul>
    <li><strong>Skylark.Exception</strong>: Throws an exception if the beautification process encounters an error.</li>
</ul>

<h3><code>Task&lt;string&gt; ToBeautyAsync(string Css = MCCM.Css)</code></h3>

<p>Asynchronously beautifies the CSS string using NUglify's Uglify.Css method with <code>CssSettings.Pretty()</code>.</p>

<h4><strong>Parameters</strong></h4>

<ul>
    <li><strong>Css</strong>: The CSS string to be beautified.</li>
</ul>

<h4><strong>Returns</strong></h4>

<p>A <code>Task&lt;string&gt;</code> containing the beautified CSS code.</p>

<h2><strong>Namespaces</strong></h2>

<ul>
    <li><strong>NUglify</strong></li>
    <li><strong>NUglify.Css</strong></li>
    <li><strong>WebMarkupMin.Core</strong></li>
    <li><strong>Skylark.Exception</strong></li>
    <li><strong>Skylark.Helper.Length</strong></li>
    <li><strong>Skylark.Standard.Manage.Css.CssManage</strong></li>
</ul>