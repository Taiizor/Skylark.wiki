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
  <li><code>Timeout</code>: Ping isteğinin zaman aşımı süresi
