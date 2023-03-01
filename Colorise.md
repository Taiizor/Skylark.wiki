<table>
    <thead>
        <tr>
            <th>Class</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Colorise</code></td>
            <td>A static helper class that provides color blending functionality.</td>
        </tr>
    </tbody>
</table>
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
            <td><code>RGB (SSCCS):</code> The first color to blend. <code>Other (SSCCS):</code> The second color to blend.</td>
            <td><code>SSCCS:</code> A blended color value that is the average of <code>RGB</code> and <code>Other</code>.</td>
        </tr>
        <tr>
            <td><code>ToBlendAsync</code></td>
            <td>Returns a task that asynchronously computes a blended color value that is the average of two given colors.</td>
            <td><code>RGB (SSCCS):</code> The first color to blend. <code>Other (SSCCS):</code> The second color to blend.</td>
            <td><code>Task&lt;SSCCS&gt;:</code> A task that returns a blended color value that is the average of <code>RGB</code> and <code>Other</code>.</td>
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