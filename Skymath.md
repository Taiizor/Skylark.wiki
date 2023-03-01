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
<div class="highlight highlight-source-cs"><pre><span class="kd">using</span> <span class="nx">Skylark</span><span class="p">;</span>

<span class="kt">int</span> <span class="n">value</span> <span class="o">=</span> <span class="mi">10</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">min</span> <span class="o">=</span> <span class="mi">0</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">max</span> <span class="o">=</span> <span class="mi">5</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">clampedValue</span> <span class="o">=</span> <span class="nc">Skymath</span><span class="o">.</span><span class="na">Clamp</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;(</span><span class="n">value</span><span class="p">,</span> <span class="n">min</span><span class="p">,</span> <span class="n">max</span><span class="p">);</span> <span class="c1">// Output: 5</span>
</pre></div>

<h3><span id="Skylark.Helper.Skymath.Average`3(IEnumerable{TIn},TSum,System.Func{TSum,TIn,TSum},System.Func{TSum,System.Int32,TOut})" class="mw-headline">Skylark.Helper.Skymath.Average&lt;TIn, TSum, TOut&gt;(IEnumerable&lt;TIn&gt;, TSum, System.Func&lt;TSum, TIn, TSum&gt;, System.Func&lt;TSum, System.Int32, TOut&gt;)</span></h3>
