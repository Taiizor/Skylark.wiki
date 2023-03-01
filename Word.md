<!-- Skylark Standard Word Extension Class Wiki Page -->

<h1>Skylark.Standard.Extension.Word.WordExtension Class</h1>

<p>The <code>WordExtension</code> class is a static class in the <code>Skylark.Standard.Extension.Word</code> namespace, which provides extension methods for string manipulation operations on words. The class contains the following methods:</p>

<h2>Data Method</h2>

<p>The <code>Data</code> method is used to count the number of words and characters in a given list of words. It has the following signature:</p>

<pre><code>public static Skylark.Struct.Word.WordDataStruct Data(string List = Skylark.Standard.Helper.Word.WordHelper.List)</code></pre>

<h3>Parameters</h3>

<ul>
  <li><code>List</code>: A <code>string</code> representing the list of words to be counted. If no value is specified, the default value is the <code>List</code> property of the <code>Skylark.Standard.Manage.Word.WordManage</code> class.</li>
</ul>

<h3>Returns</h3>

<p>A <code>Skylark.Struct.Word.WordDataStruct</code> object that contains the number of words and characters in the given list of words.</p>

<h2>DataAsync Method</h2>

<p>The <code>DataAsync</code> method is an asynchronous version of the <code>Data</code> method, which counts the number of words and characters in a given list of words. It has the following signature:</p>

<pre><code>public static System.Threading.Tasks.Task&lt;Skylark.Struct.Word.WordDataStruct&gt; DataAsync(string List = Skylark.Standard.Helper.Word.WordHelper.List)</code></pre>

<h3>Parameters</h3>

<ul>
  <li><code>List</code>: A <code>string</code> representing the list of words to be counted. If no value is specified, the default value is the <code>List</code> property of the <code>Skylark.Standard.Manage.Word.WordManage</code> class.</li>
</ul>

<h3>Returns</h3>

<p>A <code>Task&lt;Skylark.Struct.Word.WordDataStruct&gt;</code> object that represents the asynchronous operation of counting the number of words and characters in the given list of words.</p>

<h2>Combine Method</h2>

<p>The <code>Combine</code> method is used to combine a given list of words into a sentence. It has the following signature:</p>

<pre><code>public static Skylark.Struct.Word.WordCombineStruct Combine(string List = Skylark.Standard.Helper.Word.WordHelper.List, char Space = Skylark.Standard.Helper.Word.WordHelper.Space, char Separator = Skylark.Standard.Helper.Word.WordHelper.Separator)</code></pre>

<h3>Parameters</h3>

<ul>
  <li><code>List</code>: A <code>string</code> representing the list of words to be combined. If no value is specified, the default value is the <code>List</code> property of the <code>Skylark.Standard.Manage.Word.WordManage</code> class.</li>
  <li><code>Space</code>: A <code>char</code> representing the space character to be used between the words. If no value is specified, the default value is the <code>Space</code> property of the <code>Skylark.Standard.Helper.Word.WordHelper</code> class.</li>
  <li><code>Separator</code>: A <code>char</code> representing the separator character to be used between the words. If no value is specified