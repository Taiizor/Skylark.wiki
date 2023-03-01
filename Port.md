<h1>PortExtension Class</h1>

<p>The PortExtension class is a collection of static methods that extend the functionality of the <code>System.Net.Sockets</code> namespace. It provides methods for retrieving information about a specific port or multiple ports, and scanning a single or multiple ports for connectivity.</p>

<h2>Namespace</h2>

<p><code>Skylark.Standard.Extension.Port</code></p>

<h2>Methods</h2>

<h3>Info</h3>

<p>Returns information about a specific port.</p>

<h4>Signatures</h4>

<ul>
  <li><code>public static string Info(int Port = PortManage.Port)</code></li>
  <li><code>public static Task&lt;string&gt; InfoAsync(int Port = PortManage.Port)</code></li>
  <li><code>public static Dictionary&lt;int, string&gt; Info(int[] Ports = null)</code></li>
  <li><code>public static Task&lt;Dictionary&lt;int, string&gt;&gt; InfoAsync(int[] Ports = null)</code></li>
</ul>

<h4>Parameters</h4>

<ul>
  <li><code>Port</code>: An integer representing the port number to retrieve information for. Default value is <code>PortManage.Port</code>.</li>
  <li><code>Ports</code>: An array of integers representing the port numbers to retrieve information for. If null, all available ports will be retrieved. Default value is <code>null</code>.</li>
</ul>

<h4>Returns</h4>

<ul>
  <li><code>string</code>: A string representing information about the specified port.</li>
  <li><code>Task&lt;string&gt;</code>: A task that returns a string representing information about the specified port.</li>
  <li><code>Dictionary&lt;int, string&gt;</code>: A dictionary where the keys are integers representing the port numbers and the values are strings representing information about the corresponding ports.</li>
  <li><code>Task&lt;Dictionary&lt;int, string&gt;&gt;</code>: A task that returns a dictionary where the keys are integers representing the port numbers and the values are strings representing information about the corresponding ports.</li>
</ul>

<h3>Scan</h3>

<p>Scans a single port for connectivity.</p>

<h4>Signatures</h4>

<ul>
  <li><code>public static PortType Scan(string Address = PortManage.Address, int Port = PortManage.Port, int Timeout = PortManage.Timeout)</code></li>
  <li><code>public static Task&lt;PortType&gt; ScanAsync(string Address = PortManage.Address, int Port = PortManage.Port, int Timeout = PortManage.Timeout)</code></li>
</ul>

<h4>Parameters</h4>

<ul>
  <li><code>Address</code>: A string representing the IP address or hostname to scan the port on. Default value is <code>PortManage.Address</code>.</li>
  <li><code>Port</code>: An integer representing the port number to scan. Default value is <code>PortManage.Port</code>.</li>
  <li><code>Timeout</code>: An integer representing the number of milliseconds to wait for a connection. Default value is <code>PortManage.Timeout</code>.</li>
</ul>

<h4>Returns</h4>

<ul>
  <li><code>PortType</code>: A <code>PortType</code> enumeration representing the state of the port (<code>Open</code>
