<!-- Wiki page for JsExtension class -->
<h1>JsExtension Class</h1>
<p><code>JsExtension</code> is a static class that provides methods to minify and beautify JavaScript code. The class is defined in the <code>Skylark.Standard.Extension.Js</code> namespace.</p>
<h2>Methods</h2>
<h3><code>ToMinify(string Js = MJJM.Js) : string</code></h3>
<p>This method minifies the JavaScript code passed in as a string. It uses the <code>CrockfordJsMinifier</code> class from the <code>NUglify.JavaScript</code> namespace to perform the minification.</p>
<h4>Parameters:</h4>
<ul>
    <li><code>Js</code>: The JavaScript code to minify. If no code is provided, the default code specified in the <code>MJJM.Js</code> field is used.</li>
</ul>
<h4>Return Value:</h4>
<p>A string containing the minified JavaScript code.</p>
<h4>Exceptions:</h4>
<ul>
    <li><code>Skylark.Exception</code>: If an error occurs during the minification process, an exception is thrown with the error message.</li>
</ul>
<h4>Example:</h4>
<pre><code>string jsCode = "function foo() { return 'Hello, world!'; }";
string minifiedJs = JsExtension.ToMinify(jsCode);</code></pre>
<h3><code>ToMinifyAsync(string Js = MJJM.Js) : Task&lt;string&gt;</code></h3>
<p>This method is the asynchronous version of <code>ToMinify</code>.</p>
<h4>Parameters:</h4>
<ul>
    <li><code>Js</code>: The JavaScript code to minify. If no code is provided, the default code specified in the <code>MJJM.Js</code> field is used.</li>
</ul>
<h4>Return Value:</h4>
<p>A <code>Task&lt;string&gt;</code> object that represents the asynchronous operation. The <code>Task</code> object returns a string containing the minified JavaScript code.</p>
<h3><code>ToBeauty(string Js = MJJM.Js) : string</code></h3>
<p>This method beautifies the JavaScript code passed in as a string. It uses the <code>Uglify.Js</code> method from the <code>NUglify</code> namespace to perform the beautification.</p>
<h4>Parameters:</h4>
<ul>
    <li><code>Js</code>: The JavaScript code to beautify. If no code is provided, the default code specified in the <code>MJJM.Js</code> field is used.</li>
</ul>
<h4>Return Value:</h4>
<p>A string containing the beautified JavaScript code.</p>
<h4>Exceptions:</h4>
<ul>
    <li><code>Skylark.Exception</code>: If an error occurs during the beautification process, an exception is thrown with the error message.</li>
</ul>
<h4>Example:</h4>
<pre><code>string jsCode = "function foo() { return 'Hello, world!'; }";
string beautifiedJs = JsExtension.ToBeauty(jsCode);</code></pre>
<h3><code>ToBeautyAsync(string Js = MJJM.Js) : Task&lt;string&gt;</code></h3>
<p>This method is the asynchronous version of <code>ToBeauty</code>.</p>
<h4>