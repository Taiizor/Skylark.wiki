<h1>PortExtension Class</h1>
<p>The <code>PortExtension</code> class provides extension methods to help with port operations.</p>
<h2>Namespace:</h2>
Skylark.Standard.Extension.Port
<h2>Assembly:</h2>
Skylark.Standard.dll
<h2>Syntax:</h2>
<code>public static class PortExtension</code>
<h2>Methods:</h2>
<h3>Info(int Port = MPPM.Port):</h3>
<p>Gets the name of the service listening on the specified <code>Port</code>.</p>
<h4>Parameters:</h4>
<ul>
<li><code>Port</code> (int) (Optional) - The port number for which the service name is required. Default value is <code>MPPM.Port</code>.</li>
</ul>
<h4>Return Value:</h4>
<p>A string that contains the name of the service, if found; otherwise, the string "<code>Unknown</code>".</p>
<h4>Exceptions:</h4>
<ul>
<li><code>Exception</code> - An error occurred while retrieving the service name.</li>
</ul>
<h4>Example:</h4>
<pre><code>int port = 80;
string service = port.Info();
Console.WriteLine(service); // Output: "HTTP"</code></pre>
<h3>InfoAsync(int Port = MPPM.Port):</h3>
<p>Asynchronously gets the name of the service listening on the specified <code>Port</code>.</p>
<h4>Parameters:</h4>
<ul>
<li><code>Port</code> (int) (Optional) - The port number for which the service name is required. Default value is <code>MPPM.Port</code>.</li>
</ul>
<h4>Return Value:</h4>
<p>A task that represents the asynchronous operation. The task result contains a string that contains the name of the service, if found; otherwise, the string "<code>Unknown</code>".</p>
<h4>Exceptions:</h4>
<ul>
<li><code>Exception</code> - An error occurred while retrieving the service name.</li>
</ul>
<h4>Example:</h4>
<pre><code>int port = 80;
string service = await port.InfoAsync();
Console.WriteLine(service); // Output: "HTTP"</code></pre>
<h3>Info(int[] Ports = null):</h3>
<p>Gets the names of the services listening on the specified ports.</p>
<h4>Parameters:</h4>
<ul>
<li><code>Ports</code> (int[]) (Optional) - An array of port numbers for which the service names are required. Default value is <code>MPPM.Ports</code>.</li>
</ul>
<h4>Return Value:</h4>
<p>A dictionary that contains the names of the services, indexed by their respective port numbers. If a service is not found on a port, the value of the corresponding key is "<code>Unknown</code>".</p>
<h4>Exceptions:</h4>
<ul>
<li><code>Exception</code> - An error occurred while retrieving the service names.</li>
</ul>
<h4>Example:</h4>
<pre><code>int[] ports = {80, 443};
Dictionary&lt;int, string&gt; services = ports.Info();
foreach (var item in services)
{
    Console.WriteLine("{0}: {1}", item.Key, item.Value);
}
// Output:
// 80: HTTP
// 443: HTTPS</code></pre>
<h3>InfoAsync(int[] Ports = null):</h3>
<p>Asynchronously gets the names of the services listening on the specified ports.</p>
<h4>Parameters:</h4>
<ul>
<li><code>Ports</code> (int[]) (Optional) - An array of port numbers for which the service names are required. Default value is <code>MPPM.Ports</code>.</li>
</ul>
<h4>Return Value:</h4>
<p>A task that represents the asynchronous operation. The task result contains a dictionary that contains the names of the services, indexed by their respective port numbers. If a service is not found on a port, the value of the corresponding key is "<code>Unknown</code>".</p>
<h4>Exceptions:</h4>
<ul>
<li><code>Exception</code> - An error occurred while retrieving the service names.</li>
</ul>
<h4>Example:</h4>
<pre><code>int[] ports = {80, 443};
Dictionary&lt;int, string&gt; services = await ports.InfoAsync();
foreach (var item in services)
{
    Console.WriteLine("{0}: {1}", item.Key, item.Value);
}
// Output:
// 80: HTTP
// 443: HTTPS</code></pre>





<!-- Wiki Page for PortExtension Class -->

<h1>PortExtension Class</h1>

<p><strong>Namespace:</strong> Skylark.Standard.Extension.Port</p>
<p><strong>Assembly:</strong> Skylark.Standard.dll</p>
<p><strong>Package:</strong> Skylark.Standard</p>

This class provides extension methods for port-related operations.

<h2>Inheritance</h2>
<ul>
<li>System.Object</li>
</ul>

<h2>Methods</h2>

<h3>Info</h3>
<p>Gets information about a specified port.</p>

<blockquote>
  <p><strong>Syntax</strong></p>
  <pre><code>public static string Info(int Port = MPPM.Port);</code></pre>
</blockquote>

<blockquote>
  <p><strong>Parameters</strong></p>
  <ul>
    <li><code>Port</code> (optional)<br>The port number to get information about. Defaults to <code>MPPM.Port</code>.</li>
  </ul>
</blockquote>

<blockquote>
  <p><strong>Returns</strong></p>
  <ul>
    <li>A <see cref="System.String"/> object that contains information about the specified port.</li>
  </ul>
</blockquote>

<h4>Examples</h4>
<p>The following example demonstrates how to use the <code>Info</code> method to get information about a port.</p>
<pre><code>string result = PortExtension.Info(80);</code></pre>

<h3>InfoAsync</h3>
<p>Asynchronously gets information about a specified port.</p>

<blockquote>
  <p><strong>Syntax</strong></p>
  <pre><code>public static Task&lt;string&gt; InfoAsync(int Port = MPPM.Port);</code></pre>
</blockquote>

<blockquote>
  <p><strong>Parameters</strong></p>
  <ul>
    <li><code>Port</code> (optional)<br>The port number to get information about. Defaults to <code>MPPM.Port</code>.</li>
  </ul>
</blockquote>

<blockquote>
  <p><strong>Returns</strong></p>
  <ul>
    <li>A <see cref="System.Threading.Tasks.Task{TResult}"/> object representing the asynchronous operation that returns a <see cref="System.String"/> object that contains information about the specified port.</li>
  </ul>
</blockquote>

<h4>Examples</h4>
<p>The following example demonstrates how to use the <code>InfoAsync</code> method to get information about a port asynchronously.</p>
<pre><code>Task&lt;string&gt; task = PortExtension.InfoAsync(80);
string result = await task;</code></pre>

<h3>Info</h3>
<p>Gets information about an array of ports.</p>

<blockquote>
  <p><strong>Syntax</strong></p>
  <pre><code>public static Dictionary&lt;int, string&gt; Info(int[] Ports = null);</code></pre>
</blockquote>

<blockquote>
  <p><strong>Parameters</strong></p>
  <ul>
    <li><code>Ports</code> (optional)<br>An array of port numbers to get information about. Defaults to <code>MPPM.Ports</code>.</li>
  </ul>
</blockquote>

<blockquote>
  <p><strong>Returns</strong></p>
  <ul>
    <li>A <see cref="System.Collections.Generic.Dictionary{TKey, TValue}"/> object that contains the key-value pairs representing the properties and their values of the specified object.</li>
  </ul>
</blockquote>

<h3>InfoAsync</h3>
<p>Retrieves information about network ports.</p>
<h4>Parameters</h4>
<ul>
	<li><strong>Ports</strong>: An integer array of port numbers. Optional parameter with default value of <code>null</code>.</li>
</ul>
<h4>Returns</h4>
<p>A <code>Task&lt;Dictionary&lt;int, string&gt;&gt;</code> object that represents the asynchronous operation. The dictionary contains port numbers as keys and their corresponding information as values.</p>
<h3>Scan</h3>
<p>Scans a single port on a remote host to check if it is open or closed.</p>
<h4>Parameters</h4>
<ul>
	<li><strong>Address</strong>: A string representing the IP address of the remote host. Optional parameter with default value of <code>PortManage.Address</code>.</li>
	<li><strong>Port</strong>: An integer representing the port number to scan. Optional parameter with default value of <code>PortManage.Port</code>.</li>
	<li><strong>Timeout</strong>: An integer representing the timeout value in milliseconds. Optional parameter with default value of <code>PortManage.Timeout</code>.</li>
</ul>
<h4>Returns</h4>
<p>A <code>PortType</code> enum value that represents the status of the scanned port (<code>PortType.Open</code> for open and <code>PortType.Close</code> for closed).</p>
<h3>ScanAsync</h3>
<p>Scans a single port on a remote host to check if it is open or closed asynchronously.</p>
<h4>Parameters</h4>
<ul>
	<li><strong>Address</strong>: A string representing the IP address of the remote host. Optional parameter with default value of <code>PortManage.Address</code>.</li>
	<li><strong>Port</strong>: An integer representing the port number to scan. Optional parameter with default value of <code>PortManage.Port</code>.</li>
	<li><strong>Timeout</strong>: An integer representing the timeout value in milliseconds. Optional parameter with default value of <code>PortManage.Timeout</code>.</li>
</ul>
<h4>Returns</h4>
<p>A <code>Task&lt;PortType&gt;</code> object that represents the asynchronous operation. The <code>PortType</code> enum value represents the status of the scanned port (<code>PortType.Open</code> for open and <code>PortType.Close</code> for closed).</p>
<h3>ScanMultiple</h3>
<p>Scans multiple ports on a remote host to check if they are open or closed.</p>
<h4>Parameters</h4>
<ul>
    <li><strong>Address</strong>: A string representing the IP address of the remote host. Optional parameter with default value of <code>PortManage.Address</code>.</li>
    <li><strong>Ports</strong>: An integer array representing the port numbers to scan. Optional parameter with default value of <code>null</code>, which means all ports defined in <code>PortManage.Ports</code> will be scanned.</li>
    <li><strong>Timeout</strong>: An integer representing the timeout in milliseconds. Optional parameter with default value of <code>PortManage.Timeout</code>.</li>
</ul>

<p>The <code>Scan</code> method returns a value of type <code>PortType</code> which indicates whether the specified port is open or closed. The <code>ScanMultiple</code> method returns a <code>Dictionary</code> with keys representing the port numbers and values representing the port types.</p>

<p>The <code>InfoAsync</code> and <code>ScanAsync</code> methods are asynchronous versions of the <code>Info</code> and <code>Scan</code> methods, respectively. They return <code>Task</code> objects that can be awaited.</p>

<p>Example usage:</p>

<pre><code>Dictionary&lt;int, PortType&gt; result = PortExtension.ScanMultiple("127.0.0.1", new int[] { 80, 443, 8080 });
foreach (KeyValuePair&lt;int, PortType&gt; pair in result)
{
    Console.WriteLine("Port {0}: {1}", pair.Key, pair.Value);
}</code></pre>

<p>This code scans ports 80, 443, and 8080 on the local machine and prints the results.</p>