<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Palazoğlu İş Elbiseleri - Güvenli, dayanıklı ve şık iş kıyafetleri sunar. İnşaat, restoran ve fabrika için özel üniformalar.">
  <meta name="keywords" content="iş elbiseleri, alev almaz tulum, garson önlüğü, softshell polar, iş güvenliği">
  <meta name="author" content="Palazoğlu İş Elbiseleri">
  <title>Palazoğlu İş Elbiseleri - Profesyonel İş Kıyafetleri</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
</head>
<body class="bg-gray-100 font-sans text-gray-800">
  <header class="bg-indigo-900 text-white p-6 text-center shadow-lg">
    <h1 class="text-4xl font-bold">Palazoğlu İş Elbiseleri</h1>
    <p class="mt-2 text-lg">Güvenli, Dayanıklı ve Şık İş Kıyafetleri – Sizin İşiniz, Bizim Önceliğimiz</p>
  </header>
  <nav class="bg-indigo-800 text-white p-4 text-center">
    <a href="#anasayfa" class="mx-4 hover:text-indigo-300">Ana Sayfa</a>
    <a href="#urunler" class="mx-4 hover:text-indigo-300">Ürünler</a>
    <a href="#hakkimizda" class="mx-4 hover:text-indigo-300">Hakkımızda</a>
    <a href="#iletisim" class="mx-4 hover:text-indigo-300">İletişim</a>
    <a href="#sepet" class="mx-4 hover:text-indigo-300">Sepet (0)</a>
  </nav>
  <main class="max-w-7xl mx-auto mt-8 p-4">
    <section id="anasayfa" class="bg-white rounded-lg shadow-md p-6 mb-8">
      <h2 class="text-2xl font-semibold mb-4 text-indigo-900">Hoş Geldiniz</h2>
      <p>Palazoğlu İş Elbiseleri ile inşaat, restoran ve fabrika gibi sektörler için kaliteli üniformalar sunuyoruz. Alev almaz tulumlardan softshell polara kadar geniş ürün yelpazemizle işinizi güvence altına alın. İşinizi büyütürken çalışanlarınızın güvenliğini ön planda tutun.</p>
    </section>
    
    <section id="urunler" class="mb-8">
      <h2 class="text-2xl font-semibold mb-6 text-indigo-900 text-center">Ürünlerimiz</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-white rounded-lg shadow-md p-4 text-center">
          <img src="https://via.placeholder.com/300x200?text=Alev+Almaz+Tulum" alt="Alev Almaz İş Tulumu" class="w-full h-48 object-cover rounded-t-lg mb-2">
          <h3 class="text-xl font-bold mb-2">Alev Almaz İş Tulumu</h3>
          <p class="text-gray-600 mb-2">İnşaat ve fabrika için ideal, reflektif bantlı.</p>
          <p class="text-2xl font-bold text-indigo-700">249 TL</p>
          <button class="mt-2 bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700" onclick="addToCart('Alev Almaz İş Tulumu', 249)">Sepete Ekle</button>
        </div>
        <div class="bg-white rounded-lg shadow-md p-4 text-center">
          <img src="https://via.placeholder.com/300x200?text=Garson+Önlüğü" alt="Garson Önlüğü Seti" class="w-full h-48 object-cover rounded-t-lg mb-2">
          <h3 class="text-xl font-bold mb-2">Garson Önlüğü Seti</h3>
          <p class="text-gray-600 mb-2">Restoranlar için şık ve leke tutmaz kumaş.</p>
          <p class="text-2xl font-bold text-indigo-700">149 TL</p>
          <button class="mt-2 bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700" onclick="addToCart('Garson Önlüğü Seti', 149)">Sepete Ekle</button>
        </div>
        <div class="bg-white rounded-lg shadow-md p-4 text-center">
          <img src="https://via.placeholder.com/300x200?text=Softshell+Polar+Yeşil" alt="Softshell Polar Yeşil" class="w-full h-48 object-cover rounded-t-lg mb-2">
          <h3 class="text-xl font-bold mb-2">Softshell Polar - Yeşil</h3>
          <p class="text-gray-600 mb-2">Soğuk havalara karşı su geçirmez, nefes alabilen.</p>
          <p class="text-2xl font-bold text-indigo-700">349 TL</p>
          <button class="mt-2 bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700" onclick="addToCart('Softshell Polar - Yeşil', 349)">Sepete Ekle</button>
        </div>
        <div class="bg-white rounded-lg shadow-md p-4 text-center">
          <img src="https://via.placeholder.com/300x200?text=Softshell+Polar+Mavi" alt="Softshell Polar Mavi" class="w-full h-48 object-cover rounded-t-lg mb-2">
          <h3 class="text-xl font-bold mb-2">Softshell Polar - Mavi</h3>
          <p class="text-gray-600 mb-2">Soğuk havalara karşı su geçirmez, nefes alabilen.</p>
          <p class="text-2xl font-bold text-indigo-700">349 TL</p>
          <button class="mt-2 bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700" onclick="addToCart('Softshell Polar - Mavi', 349)">Sepete Ekle</button>
        </div>
        <div class="bg-white rounded-lg shadow-md p-4 text-center">
          <img src="https://via.placeholder.com/300x200?text=Softshell+Polar+Kırmızı" alt="Softshell Polar Kırmızı" class="w-full h-48 object-cover rounded-t-lg mb-2">
          <h3 class="text-xl font-bold mb-2">Softshell Polar - Kırmızı</h3>
          <p class="text-gray-600 mb-2">Soğuk havalara karşı su geçirmez, nefes alabilen.</p>
          <p class="text-2xl font-bold text-indigo-700">349 TL</p>
          <button class="mt-2 bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700" onclick="addToCart('Softshell Polar - Kırmızı', 349)">Sepete Ekle</button>
        </div>
      </div>
    </section>
    
    <section id="hakkimizda" class="bg-white rounded-lg shadow-md p-6 mb-8">
      <h2 class="text-2xl font-semibold mb-4 text-indigo-900">Hakkımızda</h2>
      <p>Palazoğlu İş Elbiseleri, yılların tecrübesiyle kaliteli iş kıyafetleri üretiyor. Firmanıza özel tasarımlar sunarak toptan veya perakende ihtiyaçlarınıza yanıt veriyoruz.</p>
    </section>
    
    <section id="iletisim" class="bg-white rounded-lg shadow-md p-6 mb-8">
      <h2 class="text-2xl font-semibold mb-4 text-indigo-900">İletişim</h2>
      <p>Bize ulaşmaktan çekinmeyin:</p>
      <p>E-posta: info@palazoglu.com | Telefon: 0551 928 30 40</p>
      <p>WhatsApp ile Ulaşın: <a href="https://wa.me/905519283040" class="text-indigo-600 hover:underline">0551 928 30 40</a></p>
      <form class="mt-4">
        <input type="text" placeholder="Adınız" class="w-full p-2 mb-2 border rounded">
        <input type="email" placeholder="E-posta" class="w-full p-2 mb-2 border rounded">
        <textarea placeholder="Mesajınız" class="w-full p-2 mb-2 border rounded" rows="4"></textarea>
        <button type="submit" class="bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700">Gönder</button>
      </form>
    </section>
    
    <section id="sepet" class="bg-white rounded-lg shadow-md p-6 mb-8 hidden">
      <h2 class="text-2xl font-semibold mb-4 text-indigo-900">Sepetiniz</h2>
      <ul id="cart-items" class="mb-4"></ul>
      <p id="cart-total" class="text-xl font-bold text-indigo-700">Toplam: 0 TL</p>
      <button class="mt-2 bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700" onclick="clearCart()">Sepeti Temizle</button>
    </section>
  </main>
  <footer class="bg-indigo-900 text-white text-center p-4 mt-8">
    <p>&copy; 2025 Palazoğlu İş Elbiseleri. Tüm hakları saklıdır.</p>
  </footer>

  <script>
    let cart = [];
    let total = 0;

    function addToCart(itemName, price) {
      cart.push({ name: itemName, price: price });
      total += price;
      updateCart();
      alert(`${itemName} sepete eklendi!`);
      document.getElementById('sepet').classList.remove('hidden');
    }

    function updateCart() {
      const cartItems = document.getElementById('cart-items');
      const cartTotal = document.getElementById('cart-total');
      cartItems.innerHTML = '';
      cart.forEach(item => {
        const li = document.createElement('li');
        li.textContent = `${item.name} - ${item.price} TL`;
        cartItems.appendChild(li);
      });
      cartTotal.textContent = `Toplam: ${total} TL`;
      document.querySelector('nav a:last-child').textContent = `Sepet (${cart.length})`;
    }

    function clearCart() {
      cart = [];
      total = 0;
      updateCart();
      document.getElementById('sepet').classList.add('hidden');
    }

    // Sepet bağlantısına tıklama işlevi
    document.querySelector('nav a:last-child').addEventListener('click', () => {
      document.getElementById('sepet').classList.toggle('hidden');
    });
  </script>
</body>
</html>
