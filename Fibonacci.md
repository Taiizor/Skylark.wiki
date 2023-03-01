<!DOCTYPE html>
<html>
<head>
	<title>Fibonacci Class</title>
</head>
<body>
	<h1>Fibonacci Class</h1>
	<p>The Fibonacci class provides methods to generate Fibonacci sequences of different numeric types.</p>
	<h2>Namespace</h2>
	<p>The Fibonacci class is defined in the Skylark.Standard.Helper namespace.</p>
	<h2>Using Statement</h2>
	<p>The following using statement is required to access the Fibonacci class:</p>
	<pre><code>using SHL = Skylark.Helper.Length;
using Skylark.Standard.Helper;</code></pre>
	<h2>Class Declaration</h2>
	<p>The Fibonacci class is declared as follows:</p>
	<pre><code>public static class Fibonacci
{
    // methods here
}</code></pre>
	<h2>Methods</h2>
	<p>The Fibonacci class provides the following methods:</p>
	<h3>Int Method</h3>
	<p>The Int method returns an array of Fibonacci numbers as integers.</p>
	<h4>Declaration</h4>
	<pre><code>public static int[] Int(int Count = 2);</code></pre>
	<h4>Parameters</h4>
	<table>
		<tr>
			<th>Parameter</th>
			<th>Description</th>
		</tr>
		<tr>
			<td>Count</td>
			<td>The number of Fibonacci numbers to generate.</td>
		</tr>
	</table>
	<h4>Return Value</h4>
	<p>An array of Count Fibonacci numbers as integers.</p>
	<h4>Exceptions</h4>
	<p>The method may throw the following exceptions:</p>
	<ul>
		<li>System.ArgumentOutOfRangeException: if Count is less than 2 or greater than 47.</li>
	</ul>
	<h4>Example</h4>
	<pre><code>int[] fibonacciNumbers = Fibonacci.Int(10);
foreach (int number in fibonacciNumbers)
{
    Console.Write(number + " ");
}
// Output: 0 1 1 2 3 5 8 13 21 34 </code></pre>
	<h3>IntAsync Method</h3>
	<p>The IntAsync method asynchronously returns an array of Fibonacci numbers as integers.</p>
	<h4>Declaration</h4>
	<pre><code>public static Task&lt;int[]&gt; IntAsync(int Count = 2);</code></pre>
	<h4>Parameters</h4>
	<table>
		<tr>
			<th>Parameter</th>
			<th>Description</th>
		</tr>
		<tr>
			<td>Count</td>
			<td>The number of Fibonacci numbers to generate.</td>
		</tr>
	</table>
	<h4>Return Value</h4>
	<p>An awaitable task that returns an array of Count Fibonacci numbers as integers.</p>
	<h4>Exceptions</h4>
	<p>The method may throw the following exceptions:</p>
	<ul>
		<li>System.ArgumentOutOfRangeException: if Count is less than 2 or greater than 47.</li>
	</ul>
	<h4>Example</h4>
	<pre><code>int[] fibonacciNumbers = await Fibonacci.IntAsync(10);
foreach (int number in fibonacciNumbers)
{
    Console.Write(number + " ");
}
// Output: 0 1 1 2 3 5 8 13 21 34 </code></pre>
	<h3>Long Method</h3>
	<p>The Long method returns an array of Fibonacci