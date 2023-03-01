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
    <li><code>Ports</code> (Optional, Default = <code>PortManage.Ports</code>): The list of ports to
