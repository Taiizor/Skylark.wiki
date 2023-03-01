<!-- Prepared Wiki Page -->

<h1><strong>Typography Extension</strong></h1>

<p><strong>Namespace:</strong> Skylark.Standard.Extension.Typography</p>
<p><strong>Assembly:</strong> Skylark.Standard.dll</p>

<h2><strong>Description</strong></h2>

<p>This class provides extension methods for converting pixel measurements to other typographic units.</p>

<h2><strong>Methods</strong></h2>

<h3><code>PixelToEm(decimal Pixel = MTTM.Value, decimal Coefficient = MTTM.Pixel_Em_Coefficient, decimal Constant = MTTM.Pixel_Em_Constant)</code></h3>
<p>Converts pixels to ems based on the given coefficient and constant values. Throws a Skylark.Exception if an error occurs.</p>

<h4>Parameters:</h4>
<ul>
  <li><strong>Pixel</strong> (decimal): The number of pixels to convert. Defaults to the value specified in MTTM.</li>
  <li><strong>Coefficient</strong> (decimal): The coefficient value to use in the conversion formula. Defaults to the value specified in MTTM.</li>
  <li><strong>Constant</strong> (decimal): The constant value to use in the conversion formula. Defaults to the value specified in MTTM.</li>
</ul>

<h4>Returns:</h4>
<p>The number of ems equivalent to the specified number of pixels.</p>

<h3><code>PixelToEmAsync(decimal Pixel = MTTM.Value, decimal Coefficient = MTTM.Pixel_Em_Coefficient, decimal Constant = MTTM.Pixel_Em_Constant)</code></h3>
<p>Converts pixels to ems asynchronously based on the given coefficient and constant values.</p>

<h4>Parameters:</h4>
<ul>
  <li><strong>Pixel</strong> (decimal): The number of pixels to convert. Defaults to the value specified in MTTM.</li>
  <li><strong>Coefficient</strong> (decimal): The coefficient value to use in the conversion formula. Defaults to the value specified in MTTM.</li>
  <li><strong>Constant</strong> (decimal): The constant value to use in the conversion formula. Defaults to the value specified in MTTM.</li>
</ul>

<h4>Returns:</h4>
<p>A Task object representing the asynchronous operation, which when completed returns the number of ems equivalent to the specified number of pixels.</p>

<h3><code>PixelToRem(decimal Pixel = MTTM.Value, decimal Coefficient = MTTM.Pixel_Rem_Coefficient, decimal Constant = MTTM.Pixel_Rem_Constant)</code></h3>
<p>Converts pixels to rems based on the given coefficient and constant values. Throws a Skylark.Exception if an error occurs.</p>

<h4>Parameters:</h4>
<ul>
  <li><strong>Pixel</strong> (decimal): The number of pixels to convert. Defaults to the value specified in MTTM.</li>
  <li><strong>Coefficient</strong> (decimal): The coefficient value to use in the conversion formula. Defaults to the value specified in MTTM.</li>
  <li><strong>Constant</strong> (decimal): The constant value to use in the conversion formula. Defaults to the value specified in MTTM.</li>
</ul>

<h4>Returns:</h4>
<p>The number of rems equivalent to the specified number of pixels.</p>

<h3><code>PixelToRemAsync(decimal Pixel = MTTM.Value, decimal Coefficient = MTTM.Pixel_Rem_Coefficient
