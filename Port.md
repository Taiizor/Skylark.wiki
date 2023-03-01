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