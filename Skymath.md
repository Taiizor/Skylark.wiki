<div class="mw-parser-output">
<h2><span id="Skylark.Helper.Skymath" class="mw-headline">Skylark.Helper.Skymath</span></h2>
<p><strong>Namespace:</strong> Skylark.Helper</p>
<p><strong>Assembly:</strong> Skylark.Core.dll</p>
<p><strong>Static Class</strong></p>
<p>Defines a set of math-related helper methods.</p>
<h3><span id="Skylark.Helper.Skymath.Clamp`1(T,T,T)" class="mw-headline">Skylark.Helper.Skymath.Clamp&lt;T&gt;(T, T, T)</span></h3>
<p>Determines if a number is at least min and at most max. If val is above max, returns max. If val is below min, returns min.</p>
<p><strong>Type Parameters</strong></p>
<dl>
    <dt>T</dt>
    <dd>Comparable type to clamp.</dd>
</dl>
<p><strong>Parameters</strong></p>
<dl>
    <dt>Value</dt>
    <dd>The value to clamp.</dd>
    <dt>Min</dt>
    <dd>Minimum value to compare.</dd>
    <dt>Max</dt>
    <dd>Maximum value to compare.</dd>
</dl>
<p><strong>Returns</strong></p>
<p>Clamped value.</p>
<p><strong>Examples</strong></p>
<div class="highlight highlight-source-cs">
    <pre><span class="kd">using</span> <span class="nx">Skylark</span><span class="p">;</span>

<span class="kt">int</span> <span class="n">value</span> <span class="o">=</span> <span class="mi">10</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">min</span> <span class="o">=</span> <span class="mi">0</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">max</span> <span class="o">=</span> <span class="mi">5</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">clampedValue</span> <span class="o">=</span> <span class="nc">Skymath</span><span class="o">.</span><span class="na">Clamp</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;(</span><span class="n">value</span><span class="p">,</span> <span class="n">min</span><span class="p">,</span> <span class="n">max</span><span class="p">);</span> <span class="c1">// Output: 5</span>
</pre>
</div>
<h3><span id="Skylark.Helper.Skymath.Average`3(IEnumerable{TIn},TSum,System.Func{TSum,TIn,TSum},System.Func{TSum,System.Int32,TOut})" class="mw-headline">Skylark.Helper.Skymath.Average&lt;TIn, TSum, TOut&gt;(IEnumerable&lt;TIn&gt;, TSum, System.Func&lt;TSum, TIn, TSum&gt;, System.Func&lt;TSum, System.Int32, TOut&gt;)</span></h3>
<!DOCTYPE html>
<html>
    <head>
        <title>Skylark.Helper.Skymath Class</title>
    </head>
    <body>
        <h1>Skylark.Helper.Skymath Class</h1>
        <p>The <code>Skylark.Helper.Skymath</code> class provides useful math functions.</p>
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
        <p><strong>Examples</strong></p>
        <div class="highlight highlight-source-cs">
            <pre><span class="kd">using</span> <span class="nx">Skylark</span><span class="p">;</span>

<span class="kt">int</span> <span class="n">value</span> <span class="o">=</span> <span class="mi">10</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">min</span> <span class="o">=</span> <span class="mi">0</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">max</span> <span class="o">=</span> <span class="mi">5</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">clampedValue</span> <span class="o">=</span> <span class="nc">Skymath</span><span class="o">.</span><span class="na">Clamp</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;(</span><span class="n">value</span><span class="p">,</span> <span class="n">min</span><span class="p">,</span> <span class="n">max</span><span class="p">);</span> <span class="c1">// Output: 5</span>
</pre>
        </div>
        <h3><span id="Skylark.Helper.Skymath.Average`3(IEnumerable{TIn},TSum,System.Func{TSum,TIn,TSum},System.Func{TSum,System.Int32,TOut})" class="mw-headline">Skylark.Helper.Skymath.Average&lt;TIn, TSum, TOut&gt;(IEnumerable&lt;TIn&gt;, TSum, System.Func&lt;TSum, TIn, TSum&gt;, System.Func&lt;TSum, System.Int32, TOut&gt;)</span></h3>