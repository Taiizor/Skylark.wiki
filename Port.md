<h1>PortExtension Class</h1>
<p>This is a static class containing extension methods for port-related functionalities.</p>

<h2>Namespace: Skylark.Standard.Extension.Port</h2>
<p><strong>Assembly:</strong> Skylark.Standard.dll</p>

<h2>Syntax</h2>
<pre><code>public static class PortExtension
</code></pre>

<h2>Methods</h2>

<h3>Info(int Port = MPPM.Port):string</h3>
<p>Returns a string containing the name of the service running on the specified port. The default port is MPPM.Port.</p>
<ul>
<li><strong>Port</strong>: An integer representing the port number. Optional.</li>
</ul>

<h4>Exceptions</h4>
<ul>
<li>E: Throws an E exception if an error occurs.</li>
</ul>

<h4>Returns</h4>
<p>A string containing the name of the service running on the specified port.</p>

<h3>InfoAsync(int Port = MPPM.Port):Task&lt;string&gt;</h3>
<p>Returns a task that asynchronously retrieves a string containing the name of the service running on the specified port. The default port is MPPM.Port.</p>
<ul>
<li><strong>Port</strong>: An integer representing the port number. Optional.</li>
</ul>

<h4>Returns</h4>
<p>A task that asynchronously retrieves a string containing the name of the service running on the specified port.</p>

<h3>Info(int[] Ports = null):Dictionary&lt;int, string&gt;</h3>
<p>Returns a dictionary containing the name of the service running on the specified ports. The default ports are MPPM.Ports.</p>
<ul>
<li><strong>Ports</strong>: An array of integers representing the port numbers. Optional.</li>
</ul>

<h4>Exceptions</h4>
<ul>
<li>E: Throws an E exception if an error occurs.</li>
</ul>

<h4>Returns</h4>
<p>A dictionary containing the name of the service running on the specified ports.</p>

<h3>InfoAsync(int[] Ports = null):Task&lt;Dictionary&lt;int, string&gt;&gt;</h3>
<p>Returns a task that asynchronously retrieves a dictionary containing the name of the service running on the specified ports. The default ports are MPPM.Ports.</p>
<ul>
<li><strong>Ports</strong>: An array of integers representing the port numbers. Optional.</li>
</ul>

<h4>Returns</h4>
<p>A task that asynchronously retrieves a dictionary containing the name of the service running on the specified ports.</p>

<h3>Scan(string Address = MPPM.Address, int Port = MPPM.Port, int Timeout = MPPM.Timeout):PortType</h3>
<p>Scans the specified port on the specified address for open/closed status. The default address is MPPM.Address, the default port is MPPM.Port, and the default timeout is MPPM.Timeout.</p>
<ul>
<li><strong>Address</strong>: A string representing the IP address or hostname. Optional.</li>
<li><strong>Port</strong>: An integer representing the port number. Optional.</li>
<li><strong>Timeout</strong>: An integer representing the timeout value in milliseconds. Optional.</li>
</ul>

<h4>Returns</h4>
<p>A PortType enum value indicating whether the specified port is open or closed.</p>

<h3>ScanAsync(string Address = MPPM.Address, int Port = MPPM.Port, int Timeout = MPPM.Timeout):Task