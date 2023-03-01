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
    <pre><span class="kd">using</span> <span class="nx">Skylark.Helper</span><span class="p">;</span>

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
            <td><code>TIn</code></td>
            <td>The type of the input elements.</td>
        </tr>
        <tr>
            <td><code>TSum</code></td>
            <td>The type of the summing variable.</td>
        </tr>
        <tr>
            <td><code>TOut</code></td>
            <td>The type of the output average.</td>
        </tr>
    </tbody>
</table>
<h4>Return Value</h4>
<p>The average of all elements as type <code>TOut</code>.</p>
<p><strong>Examples</strong></p>
<div class="highlight highlight-source-cs">
    <pre>
<span class="kd">using</span> <span class="nx">Skylark.Helper</span><span class="p">;</span>
<span class="c1">// Find the average of integers.</span>
<span class="kt">int</span><span class="p">[]</span> <span class="n">numbers</span> <span class="o">=</span> <span class="p">{</span><span class="mi">1</span><span class="p">,</span> <span class="mi">2</span><span class="p">,</span> <span class="mi">3</span><span class="p">,</span> <span class="mi">4</span><span class="p">};</span>
<span class="kt">int</span> <span class="n">averageInt</span> <span class="o">=</span> <span class="nc">Skymath</span><span class="o">.</span><span class="na">Average</span><span class="o"><</span><span class="kt">int</span><span class="o">,</span> <span class="kt">int</span><span class="o">,</span> <span class="kt">int</span><span class="o">>(</span><span class="n">numbers</span><span class="p">,</span> <span class="mi">0</span><span class="p">,</span> <span class="o">(</span><span class="n">sum</span><span class="p">,</span> <span class="n">next</span><span class="p">)</span> <span class="o">=></span> <span class="n">sum</span> <span class="o">+</span> <span class="n">next</span><span class="p">,</span> <span class="o">(</span><span class="n">sum</span><span class="p">,</span> <span class="n">count</span><span class="p">)</span> <span class="o">=></span> <span class="n">sum</span> <span class="o">/</span> <span class="n">count</span><span class="p">);</span> <span class="c1">// Output: 2</span>
<span class="c1">// Find the average of floats.</span>
<span class="kt">float</span><span class="p">[]</span> <span class="n">floatNumbers</span> <span class="o">=</span> <span class="p">{</span><span class="mf">1.1f</span><span class="p">,</span> <span class="mf">2.2f</span><span class="p">,</span> <span class="mf">3.3f</span><span class="p">,</span> <span class="mf">4.4f</span><span class="p">};</span>
<span class="kt">float</span> <span class="n">averageFloat</span> <span class="o">=</span> <span class="nc">Skymath</span><span class="o">.</span><span class="na">Average</span><span class="o"><</span><span class="kt">float</span><span class="o">,</span> <span class="kt">float</span><span class="o">,</span> <span class="kt">int</span><span class="o">>(</span><span class="n">floatNumbers</span><span class="p">,</span> <span class="mf">0.0f</span><span class="p">,</span> <span class="o">(</span><span class="n">sum</span><span class="p">,</span> <span class="n">next</span><span class="p">)</span> <span class="o">=></span> <span class="n">sum</span> <span class="o">+</span> <span class="n">next</span><span class="p">,</span> <span class="o">(</span><span class="n">sum</span><span class="p">,</span> <span class="n">count</span><span class="p">)</span> <span class="o">=></span> <span class="n">sum</span> <span class="o">/</span> <span class="n">count</span><span class="p">);</span> <span class="c1">// Output: 2.75</span>
</pre>
</div>
<!--<p><strong>See also</strong></p>
<ul>
    <li><a href="/Taiizor/Skylark/wiki/LINQ" title="LINQ">LINQ</a></li>
    <li><a href="/Taiizor/Skylark/wiki/Functional_programming" title="Functional programming">Functional programming</a></li>
    <li><a href="/Taiizor/Skylark/wiki/Higher-order_function" title="Higher-order function">Higher-order function</a></li>
    <li><a href="/Taiizor/Skylark/wiki/Lambda_calculus" title="Lambda calculus">Lambda calculus</a></li>
</ul>-->
<p>In the example code above, the <code>Skymath.Average</code> method is used to find the average of a sequence of numbers. The first argument to the method is an array of numbers, and the second argument is the initial value of the sum. The third argument is a lambda expression that takes two arguments, the sum so far and the next number in the sequence, and returns the new sum. The fourth argument is another lambda expression that takes the final sum and the count of numbers in the sequence, and returns the average. The method is generic, so it can be used with any numeric type, and any type for the sum and count. The example shows how it can be used with both <code>int</code> and <code>float</code> arrays.</p>