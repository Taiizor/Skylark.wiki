<h1>PingExtension Sınıfı</h1>

<p><em>PingExtension</em> sınıfı, bir IP adresine ping atmak için kullanılan yöntemler sağlar.</p>

<h2>Kullanım</h2>

<p>Öncelikle, <code>PingExtension</code> sınıfını kullanmak için, aşağıdaki adımları izleyin:</p>

<ol>
  <li><code>PingExtension</code> sınıfını kullanacağınız C# dosyanıza ekleyin.</li>
  <li><code>PingExtension.Send()</code> yöntemini çağırarak ping işlemini gerçekleştirin.</li>
  <li>Sonucu değerlendirin.</li>
</ol>

<h2>Yöntemler</h2>

<h3><code>public static SPPSS Send(string Address = MPM.Address, int Timeout = MPM.Timeout, int Ttl = MPM.Ttl, bool Fragment = MPM.Fragment)</code></h3>

<p>Belirtilen IP adresine bir ping gönderir.</p>

<h4>Parametreler</h4>

<ul>
  <li><code>Address</code>: Ping gönderilecek IP adresi. Varsayılan değeri <code>MPM.Address</code>'dır.</li>
  <li><code>Timeout</code>: Ping isteğinin zaman aşımı süresi (ms). Varsayılan değeri <code>MPM.Timeout</code>'dur.</li>
  <li><code>Ttl</code>: Paketin TTL (Time to Live) değeri. Varsayılan değeri <code>MPM.Ttl</code>'dır.</li>
  <li><code>Fragment</code>: Paketin bölünüp bölünmeyeceğini belirten bir değer. Varsayılan değeri <code>MPM.Fragment</code>'dır.</li>
</ul>

<h4>Dönüş Değeri</h4>

<p>Ping sonucunu tutan <code>SPPSS</code> yapısal türü.</p>

<h3><code>public static Task&lt;SPPSS&gt; SendAsync(string Address = MPM.Address, int Timeout = MPM.Timeout, int Ttl = MPM.Ttl, bool Fragment = MPM.Fragment)</code></h3>

<p><code>Send()</code> yöntemiyle aynı görevi yerine getirir, ancak görevi <code>Task</code> nesnesi olarak döndürür ve asenkron olarak çalışır.</p>

<h4>Parametreler</h4>

<p>Yöntem parametreleri, <code>Send()</code> yöntemiyle aynıdır.</p>

<h4>Dönüş Değeri</h4>

<p>Asenkron olarak çalışan <code>Task&lt;SPPSS&gt;</code> nesnesi.</p>

<h2>Örnek Kullanım</h2>

<p>Aşağıdaki örnekte, bir IP adresine ping gönderilir ve sonuçlar yazdırılır:</p>

<pre><code>SPPSS result = PingExtension.Send("
