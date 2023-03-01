<!-- Wiki Page for Skylark.Standard.Extension.Lottery.LotteryExtension class -->

<h1>Skylark.Standard.Extension.Lottery.LotteryExtension Class</h1>

<p>Namespace: Skylark.Standard.Extension.Lottery</p>
<p>Assembly: Skylark.Standard.dll</p>

<h2>Syntax</h2>
<pre><code>public static class LotteryExtension
</code></pre>

<h2>Description</h2>
<p>The <code>LotteryExtension</code> class provides extension methods for performing lottery draws and shuffling lists.</p>

<h2>Methods</h2>
<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Description</th>
      <th>Return Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Draw(string List = MLLM.List, int WinnerCount = MLLM.WinnerCount, int ReserveCount = MLLM.ReserveCount, bool Repeated = MLLM.Repeat)</code></td>
      <td>Performs a lottery draw using the provided list and returns a <code>LotteryDrawStruct</code> object containing the winners and reserves.</td>
      <td><code>SLLDS</code></td>
    </tr>
    <tr>
      <td><code>DrawAsync(string List = MLLM.List, int WinnerCount = MLLM.WinnerCount, int ReserveCount = MLLM.ReserveCount, bool Repeated = MLLM.Repeat)</code></td>
      <td>Performs a lottery draw asynchronously using the provided list and returns a <code>Task&lt;LotteryDrawStruct&gt;</code> object representing the operation.</td>
      <td><code>Task&lt;SLLDS&gt;</code></td>
    </tr>
    <tr>
      <td><code>Suffle(string List = MLLM.List, bool Repeated = MLLM.Repeat)</code></td>
      <td>Shuffles the provided list and returns the shuffled list as a string.</td>
      <td><code>string</code></td>
    </tr>
    <tr>
      <td><code>SuffleAsync(string List = MLLM.List, bool Repeated = MLLM.Repeat)</code></td>
      <td>Shuffles the provided list asynchronously and returns a <code>Task&lt;string&gt;</code> object representing the operation.</td>
      <td><code>Task&lt;string&gt;</code></td>
    </tr>
  </tbody>
</table>

<h2>Parameters</h2>
<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>List</code></td>
      <td>The list of items to perform the draw or shuffle on. Defaults to the <code>List</code> field of the <code>LotteryManage</code> class.</td>
      <td><code>string</code></td>
    </tr>
    <tr>
      <td><code>WinnerCount</code></td>
      <td>The number of winners to select in the draw. Defaults to the <code>WinnerCount</code> field of the <code>LotteryManage</code> class.</td>
      <td><code>int</code></td>
    </tr>
    <tr>
      <td><code>Reserve
