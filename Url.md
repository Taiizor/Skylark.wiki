<h1>UrlExtension Class - Skylark.Standard.Helper Namespace</h1>
<p>The <code>UrlExtension</code> class in the <code>Skylark.Standard.Extension.Url</code> namespace provides extension methods for URL encoding and decoding.</p>
<h2>Code Examples</h2>
<p>Below are example usages of all methods in the <code>UrlExtension</code> class:</p>
<h3><code>Encode(string Url = MUUM.Url)</code></h3>
<p>Encodes the specified URL.</p>
<h4>Parameters</h4>
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>The version of the URL to be encoded. The default value is the <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> constant.</td>
        </tr>
    </tbody>
</table>
<h4>Return Value</h4>
<p>The encoded URL.</p>
<h4>Code Example</h4>
<pre><code>string url = "https://www.example.com/search?q=skylark";
string encodedUrl = UrlExtension.Encode(url);
Console.WriteLine(encodedUrl); // Output: "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark"
</code></pre>
<h3><code>EncodeAsync(string Url = MUUM.Url)</code></h3>
<p>Encodes the specified URL asynchronously.</p>
<h4>Parameters</h4>
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>The version of the URL to be encoded. The default value is the <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> constant.</td>
        </tr>
    </tbody>
</table>
<h4>Return Value</h4>
<p>The encoded URL.</p>
<h4>Code Example</h4>
<pre><code>string url = "https://www.example.com/search?q=skylark";
string encodedUrl = await UrlExtension.EncodeAsync(url);
Console.WriteLine(encodedUrl); // Output: "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark"
</code></pre>
<h3><code>Decode(string Url = MUUM.Url)</code></h3>
<p>Decodes the specified URL.</p>
<h4>Parameters</h4>
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>The version of the URL to be decoded. The default value is the <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> constant.</td>
        </tr>
    </tbody>
</table>
<h4>Return Value</h4>
<p>The decoded URL.</p>
<h4>Code Example</h4>
<pre><code>string encodedUrl = "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark";
string decodedUrl = UrlExtension.Decode(encodedUrl);
Console.WriteLine(decodedUrl); // Output: "https://www.example.com/search?q=skylark"
</code></pre>
<h3><code>DecodeAsync(string Url = MUUM.Url)</code></h3>
<p>Decodes the specified URL asynchronously.</p>
<h4>Parameters</h4>
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>The version of the URL to be decoded. The default value is the <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> constant.</td>
        </tr>
    </tbody>
</table>
<h4>Return Value</h4>
<p>The decoded URL.</p>
<h4>Code Example</h4>
<pre><code>string encodedUrl = "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark";
string url = UrlExtension.DecodeAsync(encodedUrl).GetAwaiter().GetResult();
Console.WriteLine(url); // Output: "https://www.example.com/search?q=skylark"
</code></pre>



<!--<h1>UrlExtension Sınıfı - Skylark.Standard.Helper İsim alanı</h1>
<p><code>Skylark.Standard.Extension.Url</code> isim alanı altında bulunan <code>UrlExtension</code> sınıfı, URL kodlama ve çözme işlemleri için genişletme yöntemleri sağlar.</p>
<h2>Kod Örnekleri</h2>
<p>Aşağıda, <code>UrlExtension</code> sınıfındaki tüm yöntemlerin örnek kullanımları verilmiştir:</p>
<h3><code>Encode(string Url = MUUM.Url)</code></h3>
<p>Belirtilen URL'yi kodlar.</p>
<h4>Parametreler</h4>
<table>
    <thead>
        <tr>
            <th>İsim</th>
            <th>Açıklama</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>URL'nin kodlanması gereken sürümü. Varsayılan değer, <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> sabitidir.</td>
        </tr>
    </tbody>
</table>
<h4>Dönen Değerler</h4>
<p>Kodlanmış URL.</p>
<h4>Kod Örneği</h4>
<pre><code>string url = "https://www.example.com/search?q=skylark";
string encodedUrl = UrlExtension.Encode(url);
Console.WriteLine(encodedUrl); // Çıktı: "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark"
</code></pre>
<h3><code>EncodeAsync(string Url = MUUM.Url)</code></h3>
<p>Belirtilen URL'yi asenkron olarak kodlar.</p>
<h4>Parametreler</h4>
<table>
    <thead>
        <tr>
            <th>İsim</th>
            <th>Açıklama</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>URL'nin kodlanması gereken sürümü. Varsayılan değer, <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> sabitidir.</td>
        </tr>
    </tbody>
</table>
<h4>Dönen Değerler</h4>
<p>Kodlanmış URL.</p>
<h4>Kod Örneği</h4>
<pre><code>string url = "https://www.example.com/search?q=skylark";
string encodedUrl = await UrlExtension.EncodeAsync(url);
Console.WriteLine(encodedUrl); // Çıktı: "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark"
</code></pre>
<h3><code>Decode(string Url = MUUM.Url)</code></h3>
<p>Belirtilen URL'yi çözer.</p>
<h4>Parametreler</h4>
<table>
    <thead>
        <tr>
            <th>İsim</th>
            <th>Açıklama</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>URL'nin çözülmesi gereken sürümü. Varsayılan değer, <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> sabitidir.</td>
        </tr>
    </tbody>
</table>
<h4>Dönen Değerler</h4>
<p>Çözülmüş URL.</p>
<h4>Kod Örneği</h4>
<pre><code>string encodedUrl = "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark";
string decodedUrl = UrlExtension.Decode(encodedUrl);
Console.WriteLine(decodedUrl); // Çıktı: "https://www.example.com/search?q=skylark"
</code></pre>
<h3><code>DecodeAsync(string Url = MUUM.Url)</code></h3>
<p>Belirtilen URL'yi asenkron olarak çözer.</p>
<h4>Parametreler</h4>
<table>
    <thead>
        <tr>
            <th>İsim</th>
            <th>Açıklama</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Url</code></td>
            <td>URL'nin çözülmesi gereken sürümü. Varsayılan değer, <code>Skylark.Standard.Manage.Url.UrlManage.Url</code> sabitidir.</td>
        </tr>
    </tbody>
</table>
<h4>Dönen Değerler</h4>
<p>Çözülmüş URL.</p>
<h4>Kod Örneği</h4>
<pre><code>string encodedUrl = "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark";
string decodedUrl = await UrlExtension.DecodeAsync(encodedUrl);
Console.WriteLine(decodedUrl); // Çıktı: "https://www.example.com/search?q=skylark"
</code></pre>-->