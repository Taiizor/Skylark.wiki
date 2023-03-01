<h1>Adaptation Class - Skylark.Helper Namespace</h1>
<p>The <code>Adaptation</code> class provides static methods for adapting strings to desired formats.</p>
<h3>Methods</h3>
<p><code>Cut(string Value, int MaxLength):</code></p>
<p>Returns a substring of the specified <code>Value</code> string that is no longer than the specified <code>MaxLength</code>. If the length of <code>Value</code> is less than or equal to <code>MaxLength</code>, the entire string is returned.</p>
<pre><code>public static string Cut(string Value, int MaxLength)
</code></pre>
<p><code>CutAsync(string Value, int MaxLength):</code></p>
<p>Returns a task that asynchronously computes a substring of the specified <code>Value</code> string that is no longer than the specified <code>MaxLength</code>. If the length of <code>Value</code> is less than or equal to <code>MaxLength</code>, the entire string is returned.</p>
<pre><code>public static Task&lt;string&gt; CutAsync(string Value, int MaxLength)
</code></pre>
<p><code>Add(string Value, char Char, int MinLength):</code></p>
<p>Returns a new string that is equivalent to the specified <code>Value</code> string, but padded on the right with the specified <code>Char</code> character until the length of the string is equal to the specified <code>MinLength</code>.</p>
<pre><code>public static string Add(string Value, char Char, int MinLength)
</code></pre>
<p><code>AddAsync(string Value, char Char, int MinLength):</code></p>
<p>Returns a task that asynchronously computes a new string that is equivalent to the specified <code>Value</code> string, but padded on the right with the specified <code>Char</code> character until the length of the string is equal to the specified <code>MinLength</code>.</p>
<pre><code>public static Task&lt;string&gt; AddAsync(string Value, char Char, int MinLength)
</code></pre>
<p><code>Pin(string Value, string Back, int Length):</code></p>
<p>Returns a new string that is equivalent to the specified <code>Back</code> string if the length of the specified <code>Value</code> string is not equal to the specified <code>Length</code>. Otherwise, returns the specified <code>Value</code> string.</p>
<pre><code>public static string Pin(string Value, string Back, int Length)
</code></pre>
<p><code>PinAsync(string Value, string Back, int Length):</code></p>
<p>Returns a task that asynchronously computes a new string that is equivalent to the specified <code>Back</code> string if the length of the specified <code>Value</code> string is not equal to the specified <code>Length</code>. Otherwise, returns the specified <code>Value</code> string.</p>
<pre><code>public static Task&lt;string&gt; PinAsync(string Value, string Back, int Length)
</code></pre>
<p><code>Feed(string Value, string Back, int MinLength, int MaxLength):</code></p>
<p>Returns a new string that is equivalent to the specified <code>Back</code> string if the length of the specified <code>Value</code> string is less than the specified <code>MinLength</code> or greater than the specified <code>MaxLength</code>. Otherwise, returns the specified <code>Value</code> string.</p>
<pre><code>public static string Feed(string Value, string Back, int MinLength, int MaxLength)
</code></pre>
<p><code>FeedAsync(string Value, string Back, int MinLength, int MaxLength):</code></p>
<p>Returns a task that asynchronously computes a new string that is equivalent to the specified <code>Back</code> string if the length of the specified <code>Value</code> string is less than the specified <code>MinLength</code> or greater than the specified <code>MaxLength</code>. Otherwise, returns the specified <code>Value</code> string.</p>
<pre><code>public static Task&lt;string&gt; FeedAsync(string Value, string Back, int MinLength, int MaxLength)
</code></pre>
<h3>Example Usage</h3>
<pre><code>string myString = "Hello, World!";
string cutString = Adaptation.Cut(myString, 5); // Returns "Hello"
string addString = Adaptation.Add(myString, '*', 15); // Returns "Hello, World!***"
string pinString = Adaptation.Pin(myString, "Goodbye", 10); // Returns "Hello, Wo"
string feedString = Adaptation.Feed(myString, "Goodbye", 5, 15); // Returns "Hello, World!"</code></pre>
<p>Note that the asynchronous methods are not used in this example, but can be used in the same way as the synchronous methods.</p>