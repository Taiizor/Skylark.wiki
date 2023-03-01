<!-- Wiki page for Skylark.Standard.Extension.Password.PasswordExtension class -->

<h1><strong>PasswordExtension</strong> Class</h1>

<p>Namespace: Skylark.Standard.Extension.Password<br>
Assembly: Skylark.Standard.dll</p>

<p>This class contains extension methods for password management.</p>

<h2><strong>Methods</strong></h2>

<h3><code>Meter(string Password = MPPM.Password): EMPT</code></h3>

<p>Measures the strength of a password by calculating its entropy and returns the password type. If the password is empty, it returns an error message.</p>

<h4>Parameters</h4>

<ul>
  <li>Password (optional): The password to be measured. Default value is <code>MPPM.Password</code>.</li>
</ul>

<h4>Returns</h4>

<p>The password type. See <code>EMPT</code> for possible values.</p>

<h4>Exceptions</h4>

<ul>
  <li><code>Skylark.Exception</code>: Thrown when an error occurs during the calculation.</li>
</ul>

<h3><code>MeterAsync(string Password = MPPM.Password): Task&lt;EMPT&gt;</code></h3>

<p>Asynchronously measures the strength of a password by calculating its entropy and returns the password type. If the password is empty, it returns an error message.</p>

<h4>Parameters</h4>

<ul>
  <li>Password (optional): The password to be measured. Default value is <code>MPPM.Password</code>.</li>
</ul>

<h4>Returns</h4>

<p>The password type as a <code>Task</code>. See <code>EMPT</code> for possible values.</p>

<h3><code>Generate(int Length = MPPM.Length, string Alphabetic = MPPM.DefaultType, string Special = MPPM.DefaultType, string Prefix = MPPM.Prefix, string Suffix = MPPM.Suffix): string</code></h3>

<p>Generates a new password with the specified length and character types and returns the generated password. If no character types are specified, it returns an error message.</p>

<h4>Parameters</h4>

<ul>
  <li>Length (optional): The length of the password. Default value is <code>MPPM.Length</code>.</li>
  <li>Alphabetic (optional): The type of alphabetic characters to be used. Default value is <code>MPPM.DefaultType</code>. See <code>EAPT</code> for possible values.</li>
  <li>Special (optional): The type of special characters to be used. Default value is <code>MPPM.DefaultType</code>. See <code>ESLPT</code> for possible values.</li>
  <li>Prefix (optional): The prefix to be added to the generated password. Default value is <code>MPPM.Prefix</code>.</li>
  <li>Suffix (optional): The suffix to be added to the generated password. Default value is <code>MPPM.Suffix</code>.</li>
</ul>

<h4>Returns</h4>

<p>The generated password as a string.</p>

<h4>Exceptions</h4>

<ul>
  <li><code>Skylark.Exception</code>: Thrown when no character types are specified.</li>
</ul>

<h3><code>GenerateAsync(int Length = MPPM.Length, string Alphabetic = MPPM.DefaultType, string Special = MPPM.DefaultType, string Prefix = MPPM.Prefix, string Suffix =
