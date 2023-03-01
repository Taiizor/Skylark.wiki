<!-- Wiki Page for TextExtension class -->

<h1><strong>TextExtension</strong> Class</h1>
<hr>
<p>The <strong>TextExtension</strong> class contains extension methods related to text operations.</p>
<h2><strong>Properties</strong></h2>
<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CutSymbol</td>
      <td>The symbol to use when cutting a string. Default value is '...'</td>
    </tr>
    <tr>
      <td>CutMethod</td>
      <td>The text truncation method to use. Default value is ETT.End (cut from end)</td>
    </tr>
    <tr>
      <td>Length</td>
      <td>The length of the string to be returned. Default value is 100.</td>
    </tr>
    <tr>
      <td>ListSymbol</td>
      <td>The symbol to use when generating a list of strings. Default value is '-'.</td>
    </tr>
    <tr>
      <td>List</td>
      <td>The number of items to generate in a list. Default value is 5.</td>
    </tr>
    <tr>
      <td>Word</td>
      <td>The length of the words to generate. Default value is 10.</td>
    </tr>
  </tbody>
</table>
<h2><strong>Methods</strong></h2>
<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Description</th>
      <th>Parameters</th>
      <th>Return Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Cut</td>
      <td>Cuts a string to a specified length and adds a symbol to the end of the string.</td>
      <td>
        <ul>
          <li>Text (optional): The string to cut. Default value is the Text property.</li>
          <li>Length (optional): The length to cut the string to. Default value is the Length property.</li>
          <li>Symbol (optional): The symbol to use at the end of the cut string. Default value is the CutSymbol property.</li>
          <li>Method (optional): The text truncation method to use. Default value is the CutMethod property.</li>
        </ul>
      </td>
      <td>string</td>
    </tr>
    <tr>
      <td>CutAsync</td>
      <td>Cuts a string to a specified length and adds a symbol to the end of the string. This method runs asynchronously.</td>
      <td>
        <ul>
          <li>Text (optional): The string to cut. Default value is the Text property.</li>
          <li>Length (optional): The length to cut the string to. Default value is the Length property.</li>
          <li>Symbol (optional): The symbol to use at the end of the cut string. Default value is the CutSymbol property.</li>
          <li>Method (optional): The text truncation method to use. Default value is the CutMethod property.</li>
        </ul>
      </td>
      <td>Task&lt;string&gt;</td>
    </tr>
    <tr>
      <td>Text</td>
      <td>Generates a random string of a specified length.</td>
      <td>
<ul>
<li>Length (optional): The length of the string to generate. Default value is the Length property.</li>
</ul>
</td>
<td>string</td>
</tr>
<tr>
<td>TextAsync</td>
<td>Generates a random string of a specified length. This method runs asynchronously.</td>
<td>
<ul>
<li>Length (optional): The length of the string to generate. Default value is the Length property.</li>
</ul>
</td>
<td>Task<string></td>
</tr>
<tr>
<td>List</td>
<td>Generates a list of random strings.</td>
<td>
<ul>
<li>Length (optional): The length of each string in the list. Default value is the Length property.</li>
<li>Count (optional): The number of strings to generate. Default value is the List property.</li>
<li>Symbol (optional): The symbol to use when separating the strings in the list. Default value is the ListSymbol property.</li>
</ul>
</td>
<td>List<string></td>
</tr>
<tr>
<td>ListAsync</td>
<td>Generates a list of random strings. This method runs asynchronously.</td>
<td>
<ul>
<li>Length (optional): The length of each string in the list. Default value is the Length property.</li>
<li>Count (optional): The number of strings to generate. Default value is the List property.</li>
<li>Symbol (optional): The symbol to use when separating the strings in the list. Default value is the ListSymbol property.</li>
</ul>
</td>