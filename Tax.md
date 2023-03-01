<!-- Skylark Standard Tax Extension Class -->

<h1><strong>Skylark.Standard.Extension.Tax.TaxExtension</strong> Class</h1>

<h2><strong>Description:</strong></h2>
<p>The <strong>TaxExtension</strong> class provides extension methods for calculating taxes.</p>

<h2><strong>Namespace:</strong></h2>
<p><strong>Skylark.Standard.Extension.Tax</strong></p>

<h2><strong>Methods:</strong></h2>

<h3><code>public static STTCS Calc(string Value = MTTM.Value, string Percent = MTTM.Percent, ETT Type = MTTM.TaxType, bool Decimal = MTTM.Decimal)</code></h3>
<p>Calculates taxes for the given <code>Value</code>, <code>Percent</code>, <code>Type</code> and <code>Decimal</code> values.</p>

<h4><strong>Parameters:</strong></h4>
<ul>
<li><strong>Value:</strong> A <code>string</code> representing the value for which tax is to be calculated. Default value is <code>MTTM.Value</code>.</li>
<li><strong>Percent:</strong> A <code>string</code> representing the percentage value for tax. Default value is <code>MTTM.Percent</code>.</li>
<li><strong>Type:</strong> An <code>ETT</code> value representing the type of tax to be calculated. Default value is <code>MTTM.TaxType</code>.</li>
<li><strong>Decimal:</strong> A <code>bool</code> value indicating whether to return the tax values as decimal or not. Default value is <code>MTTM.Decimal</code>.</li>
</ul>

<h4><strong>Returns:</strong></h4>
<p>A <code>STTCS</code> object containing calculated tax values.</p>

<h3><code>public static Task&lt;STTCS&gt; CalcAsync(string Value = MTTM.Value, string Percent = MTTM.Percent, ETT Type = MTTM.TaxType, bool Decimal = MTTM.Decimal)</code></h3>
<p>Calculates taxes asynchronously for the given <code>Value</code>, <code>Percent</code>, <code>Type</code> and <code>Decimal</code> values.</p>

<h4><strong>Parameters:</strong></h4>
<ul>
<li><strong>Value:</strong> A <code>string</code> representing the value for which tax is to be calculated. Default value is <code>MTTM.Value</code>.</li>
<li><strong>Percent:</strong> A <code>string</code> representing the percentage value for tax. Default value is <code>MTTM.Percent</code>.</li>
<li><strong>Type:</strong> An <code>ETT</code> value representing the type of tax to be calculated. Default value is <code>MTTM.TaxType</code>.</li>
<li><strong>Decimal:</strong> A <code>bool</code> value indicating whether to return the tax values as decimal or not. Default value is <code>MTTM.Decimal</code>.</li>
</ul>

<h4><strong>Returns:</strong></h4>
<p>A <code>Task&lt;STTCS&gt;</code> object containing calculated tax values.</p>

<h3><code>public static STTCS Calc(string Value = MTTM.Value, string Percent = MTTM.Percent, string Type = MTTM.DefaultType, bool Decimal = MTTM.Decimal)</code></h3>
