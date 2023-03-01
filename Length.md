<h1>Length Class - Skylark.Helper Namespace</h1>
<p>
    The <code>Length</code> class provides helper functions for working with string lengths and clamping integers.
</p>
<h3>Functions</h3>
<h4>Text</h4>
<p>
    Returns the given string if its length is less than or equal to <code>SMI.TextLength</code>, or the provided backup string if it is longer.
</p>
<pre>
string Text(string Value, string Back)
</pre>
<h4>Parameter</h4>
<p>
    Returns the given string if its length is less than or equal to <code>SMI.ParameterLength</code>, or the provided backup string if it is longer.
</p>
<pre>
string Parameter(string Value, string Back)
</pre>
<h4>Clamp</h4>
<p>
    Clamps the given integer between the minimum and maximum values.
</p>
<pre>
int Clamp(int Value, int MinValue, int MaxValue)
</pre>
<!--<h3>Dependencies</h3>
<p>
    The <code>Length</code> class depends on the <code>Skymath.Clamp</code> function from the <code>Skylark.Helper</code> namespace.
</p>
<pre>
using SHS = Skylark.Helper.Skymath;
</pre>
<p>
    It also uses the <code>SMI.TextLength</code> and <code>SMI.ParameterLength</code> constants from the <code>Skylark.Manage.Internal</code> namespace.
</p>
<pre>
using SMI = Skylark.Manage.Internal;
</pre>-->