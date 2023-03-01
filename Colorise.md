<h1>Colorise</h1>
<p>A static class for color blending operations.</p>
<h2>Methods</h2>
<h3>ToBlend</h3>
<p>Blends the given color with another color.</p>
<h4>Parameters:</h4>
<ul>
    <li><strong>RGB:</strong> The first color to blend.</li>
    <li><strong>Other:</strong> The second color to blend.</li>
</ul>
<h4>Returns:</h4>
<p>The blended color.</p>
<h3>ToBlendAsync</h3>
<p>Blends the given color with another color asynchronously.</p>
<h4>Parameters:</h4>
<ul>
    <li><strong>RGB:</strong> The first color to blend.</li>
    <li><strong>Other:</strong> The second color to blend.</li>
</ul>
<h4>Returns:</h4>
<p>A task representing the asynchronous blending operation.</p>
<h2>Private Methods</h2>
<h3>BlendToAvg</h3>
<p>Blends two bytes by taking their average.</p>
<h4>Parameters:</h4>
<ul>
    <li><strong>B1:</strong> The first byte to blend.</li>
    <li><strong>B2:</strong> The second byte to blend.</li>
</ul>
<h4>Returns:</h4>
<p>The blended byte.</p>



<h1>Colorise</h1>
<p>A static helper class that provides color blending functionality.</p>

<table>
    <thead>
        <tr>
            <th>Method</th>
            <th>Description</th>
            <th>Parameters</th>
            <th>Return Value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>ToBlend</code></td>
            <td>Returns a blended color value that is the average of two given colors.</td>
            <td><code>RGB (ColoriseStruct):</code> The first color to blend. <code>Other (ColoriseStruct):</code> The second color to blend.</td>
            <td><code>ColoriseStruct:</code> A blended color value that is the average of <code>RGB</code> and <code>Other</code>.</td>
        </tr>
        <tr>
            <td><code>ToBlendAsync</code></td>
            <td>Returns a task that asynchronously computes a blended color value that is the average of two given colors.</td>
            <td><code>RGB (ColoriseStruct):</code> The first color to blend. <code>Other (ColoriseStruct):</code> The second color to blend.</td>
            <td><code>Task&lt;ColoriseStruct&gt;:</code> A task that returns a blended color value that is the average of <code>RGB</code> and <code>Other</code>.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Method (private)</th>
            <th>Description</th>
            <th>Parameters</th>
            <th>Return Value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>BlendToAvg</code></td>
            <td>Computes the average of two byte values.</td>
            <td><code>B1 (byte):</code> The first byte value to average. <code>B2 (byte):</code> The second byte value to average.</td>
            <td><code>byte:</code> The average of <code>B1</code> and <code>B2</code>, rounded to the nearest integer value.</td>
        </tr>
    </tbody>
</table>