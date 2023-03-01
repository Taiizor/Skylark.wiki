<h1>Skymath Class - Skylark.Helper Namespace</h1>
<p>The <code>Skymath</code> class provides useful math functions.</p>
<h2>Methods</h2>
<h3>Clamp Method</h3>
<p>The <code>Clamp</code> method clamps a value between a minimum and a maximum value.</p>
<h4>Syntax</h4>
<pre><code class="language-cs">public static T Clamp&lt;T&gt;(T Value, T Min, T Max) where T : IComparable&lt;T&gt;</code></pre>
<h4>Parameters</h4>
<table>
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Value</code></td>
            <td>The value to clamp.</td>
        </tr>
        <tr>
            <td><code>Min</code></td>
            <td>The minimum value to compare.</td>
        </tr>
        <tr>
            <td><code>Max</code></td>
            <td>The maximum value to compare.</td>
        </tr>
    </tbody>
</table>
<h4>Type Parameters</h4>
<table>
    <thead>
        <tr>
            <th>Type Parameter</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>T</code></td>
            <td>The comparable type to clamp.</td>
        </tr>
    </tbody>
</table>
<h4>Return Value</h4>
<p>The clamped value.</p>
<p><strong>Examples</strong></p>
<div class="highlight highlight-source-cs">
    <pre><span class="kd">using</span> <span class="nx">Skylark</span><span class="p">;</span>

<span class="kt">int</span> <span class="n">value</span> <span class="o">=</span> <span class="mi">10</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">min</span> <span class="o">=</span> <span class="mi">0</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">max</span> <span class="o">=</span> <span class="mi">5</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">clampedValue</span> <span class="o">=</span> <span class="nc">Skymath</span><span class="o">.</span><span class="na">Clamp</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;(</span><span class="n">value</span><span class="p">,</span> <span class="n">min</span><span class="p">,</span> <span class="n">max</span><span class="p">);</span> <span class="c1">// Output: 5</span>
</pre>
</div>
<h3>Average Method</h3>
<p>The <code>Average</code> method finds the average of all elements given. It is implemented entirely by the user to be compatible between any types.</p>
<h4>Syntax</h4>
<pre><code class="language-cs">public static TOut Average&lt;TIn, TSum, TOut&gt;(IEnumerable&lt;TIn&gt; Elements, TSum Zero, Func&lt;TSum, TIn, TSum&gt; AddToSum, Func&lt;TSum, int, TOut&gt; DivSum)</code></pre>
<h4>Parameters</h4>
<table>
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Elements</code></td>
            <td>The elements to average.</td>
        </tr>
        <tr>
            <td><code>Zero</code></td>
            <td>The zero as TSum for the sum start.</td>
        </tr>
        <tr>
            <td><code>AddToSum</code></td>
            <td>A function to add the TSum with the next TIn element.</td>
        </tr>
        <tr>
            <td><code>DivSum</code></td>
            <td>A function to divide the TSum with 2. The output is returned.</td>
        </tr>
    </tbody>
</table>


<!DOCTYPE html>
<html>
<head>
	<title>Skymath Class</title>
</head>
<body>
	<h1>Skymath Class</h1>
	<p>The <code>Skymath</code> class contains static methods for mathematical operations.</p>
	<h2>Methods</h2>
	<h3><code>Clamp</code></h3>
	<p>Determines if a number is at least <code>Min</code> and at most <code>Max</code>. If <code>Value</code> is above <code>Max</code>, returns <code>Max</code>. If <code>Value</code> is below <code>Min</code>, returns <code>Min</code>.</p>
	<h4>Parameters</h4>
	<dl>
		<dt><code>Value</code></dt>
		<dd>The value to clamp</dd>
		<dt><code>Min</code></dt>
		<dd>Minimum value to compare</dd>
		<dt><code>Max</code></dt>
		<dd>Maximum value to compare</dd>
	</dl>
	<h4>Type Parameters</h4>
	<dl>
		<dt><code>T</code></dt>
		<dd>The comparable type to clamp</dd>
	</dl>
	<h4>Returns</h4>
	<p>The clamped value</p>
	<h4>C# Signature</h4>
	<pre><code class="language-csharp">public static T Clamp&lt