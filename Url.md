<h1>UrlExtension Class - Skylark.Standard.Helper Namespace</h1>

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
<pre><code>
string url = "https://www.example.com/search?q=skylark";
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
<pre><code>
string url = "https://www.example.com/search?q=skylark";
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
<pre><code>
string encodedUrl = "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark";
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
<pre><code>
string encodedUrl = "https%3A%2F%2Fwww.example.com%2Fsearch%3Fq%3Dskylark";
string decodedUrl = await UrlExtension.DecodeAsync(encodedUrl);
Console.WriteLine(decodedUrl); // Çıktı: "https://www.example.com/search?q=skylark"
</code></pre>
<h2>Kaynak Kodu</h2>
<p><code>UrlExtension</code> sınıfının kaynak kodu aşağıda gösterilmiştir:</p>
<pre><code>
using System;
using System.Net;
using System.Threading.Tasks;

namespace Skylark.Standard.Helper.Url
{
    public static class UrlExtension
    {
        public static string Encode(this string Url)
        {
            return WebUtility.UrlEncode(Url);
        }

        public static async Task<string> EncodeAsync(this string Url)
        {
            return await Task.Run(() => Encode(Url));
        }

        public static string Decode(this string Url)
        {
            return WebUtility.UrlDecode(Url);
        }

        public static async Task<string> DecodeAsync(this string Url)
        {
            return await Task.Run(() => Decode(Url));
        }
    }
}
</code></pre>