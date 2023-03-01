<!-- Wiki Page for PortExtension class -->
<h1>PortExtension Class</h1>

<p><code>PortExtension</code> is a static class that provides extension methods for <code>System.Net.Sockets</code> namespace.</p>

<h2>Properties</h2>

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Description</th>
            <th>Type</th>
            <th>Access Modifier</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>None</code></td>
            <td>Specifies no access to the port.</td>
            <td><code>int</code></td>
            <td>Public</td>
        </tr>
    </tbody>
</table>

<h2>Methods</h2>

<h3><code>Info</code></h3>

<p>Returns the information about a given port.</p>

<h4>Parameters</h4>

<ol>
    <li><code>Port</code> (Optional, Default = <code>PortManage.Port</code>): The port to get information for.</li>
</ol>

<h4>Returns</h4>

<p>The information about the given port as a <code>string</code>.</p>

<h4>Exceptions</h4>

<ul>
    <li><code>Exception</code>: If an exception occurs while getting the information.</li>
</ul>

<h4>Example</h4>

<pre><code>PortExtension.Info(80);
//Returns "http"
</code></pre>

<h3><code>InfoAsync</code></h3>

<p>Returns the information about a given port asynchronously.</p>

<h4>Parameters</h4>

<ol>
    <li><code>Port</code> (Optional, Default = <code>PortManage.Port</code>): The port to get information for.</li>
</ol>

<h4>Returns</h4>

<p>The information about the given port as a <code>string</code> wrapped in a <code>Task</code>.</p>

<h4>Exceptions</h4>

<ul>
    <li><code>Exception</code>: If an exception occurs while getting the information.</li>
</ul>

<h4>Example</h4>

<pre><code>await PortExtension.InfoAsync(80);
//Returns "http"
</code></pre>

<h3><code>Info</code></h3>

<p>Returns the information about a list of given ports.</p>

<h4>Parameters</h4>

<ol>
    <li><code>Ports</code> (Optional, Default = <code>PortManage.Ports</code>): The list of ports to get information for.</li>
</ol>

<h4>Returns</h4>

<p>A <code>Dictionary&lt;int, string&gt;</code> containing the information about the given ports.</p>

<h4>Exceptions</h4>

<ul>
    <li><code>Exception</code>: If an exception occurs while getting the information.</li>
</ul>

<h4>Example</h4>

<pre><code>PortExtension.Info(new int[] { 80, 443 });
//Returns { { 80, "http" }, { 443, "https" } }
</code></pre>

<h3><code>InfoAsync</code></h3>

<p>Returns the information about a list of given ports asynchronously.</p>

<h4>Parameters</h4>

<ol>
    <li><code>Ports</code> (Optional, Default = <code>PortManage.Ports</code>): The list of ports to get information for.</li>

</ol>
<h4>Returns</h4>
<p>A <code>Dictionary&lt;int, string&gt;</code> containing the information about the given ports wrapped in a <code>Task</code>.</p>
<h4>Exceptions</h4>
<ul>
    <li><code>Exception</code>: If an exception occurs while getting the information.</li>
</ul>
<h4>Example</h4>
<pre><code>await PortExtension.InfoAsync(new int[] { 80, 443 });
//Returns { { 80, "http" }, { 443, "https" } }
</code></pre>
<h2>Remarks</h2>
<p>The <code>PortExtension</code> class is designed to provide additional functionality to the <code>System.Net.Sockets</code> namespace. The extension methods provided by this class can be used to get information about a port, such as the protocol it uses, by its number.</p>
<p>For example, you can use the <code>Info</code> method to get the protocol of port 80, which is "http". Similarly, you can use the <code>Info</code> method with a list of ports to get the protocols of all those ports.</p>
<p>The <code>PortExtension</code> class is a static class, so you don't need to create an instance of it to use its methods.</p>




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