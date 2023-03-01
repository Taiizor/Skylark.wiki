<!-- Wiki Page for HashExtension Class -->

<h1>HashExtension Class</h1>

<p><code>HashExtension</code> is a static class that provides extension methods for hashing operations.</p>

<h2>Methods</h2>

<h3><code>FileToMD5</code></h3>

<p>Returns the MD5 hash of a file as a string.</p>

<h4>Parameters</h4>

<ul>
  <li><code>Path</code>: The path of the file to hash. Default value is <code>MHHM.Path</code>.</li>
  <li><code>Split</code>: The character(s) used to separate the hash string. Default value is <code>MHHM.Split</code>.</li>
  <li><code>Upper</code>: If <code>true</code>, the hash string will be in uppercase. Default value is <code>MHHM.Upper</code>.</li>
  <li><code>Invariant</code>: If <code>true</code>, the hash string will use the invariant culture. Default value is <code>MHHM.Invariant</code>.</li>
</ul>

<h4>Returns</h4>

<p>A string representing the MD5 hash of the file.</p>

<h4>Exceptions</h4>

<ul>
  <li><code>E</code>: If the file cannot be found or read.</li>
</ul>

<h3><code>FileToMD5Async</code></h3>

<p>Returns a task that asynchronously computes the MD5 hash of a file as a string.</p>

<h4>Parameters</h4>

<ul>
  <li><code>Path</code>: The path of the file to hash. Default value is <code>MHHM.Path</code>.</li>
  <li><code>Split</code>: The character(s) used to separate the hash string. Default value is <code>MHHM.Split</code>.</li>
  <li><code>Upper</code>: If <code>true</code>, the hash string will be in uppercase. Default value is <code>MHHM.Upper</code>.</li>
  <li><code>Invariant</code>: If <code>true</code>, the hash string will use the invariant culture. Default value is <code>MHHM.Invariant</code>.</li>
</ul>

<h4>Returns</h4>

<p>A task that represents the asynchronous operation. The task result contains a string representing the MD5 hash of the file.</p>

<h3><code>FileToSHA1</code></h3>

<p>Returns the SHA1 hash of a file as a string.</p>

<h4>Parameters</h4>

<ul>
  <li><code>Path</code>: The path of the file to hash. Default value is <code>MHHM.Path</code>.</li>
  <li><code>Split</code>: The character(s) used to separate the hash string. Default value is <code>MHHM.Split</code>.</li>
  <li><code>Upper</code>: If <code>true</code>, the hash string will be in uppercase. Default value is <code>MHHM.Upper</code>.</li>
  <li><code>Invariant</code>: If <code>true</code>, the hash string will use the invariant culture. Default value is <code>MHHM.Invariant</code>.</li>
</ul>

<h4>Returns</h4>

<p>A string representing the SHA1 hash of the file.</p>

<h4>Exceptions</h4>

<ul>
  <li><code>E</code>: If the file cannot be found or read.</li>
</ul>