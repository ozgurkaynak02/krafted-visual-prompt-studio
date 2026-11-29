# Krafted Visual Prompt Studio v1.0

Türkçe mobil öncelikli, API anahtarı veya sunucu gerektirmeyen statik PWA. Ücretsiz prompt üretir; görsel üretim platformlarının kendi ücret ve limitleri geçerlidir.

## GitHub Pages ile kurulum
1. https://github.com/new adresinde `krafted-visual-prompt-studio` adlı **Public** repository oluştur. README ekleyebilirsin.
2. ZIP'i aç. İçindeki `index.html`, `manifest.json`, `sw.js`, `icons/` ve `README.md` dosya/klasörlerini repo köküne yükle. ZIP dosyasının kendisini veya dış klasörü yükleme. Commit changes.
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main, /(root) → Save.
4. Pages ekranında gösterilen HTTPS bağlantısını aç. Yayın başarılı olduktan sonra Safari'de aç.
5. iPhone: Paylaş → Ana Ekrana Ekle → Web Uygulaması Olarak Aç (varsa etkinleştir) → Ekle. Uygulamayı en az bir kez çevrimiçi aç ve alt bölümde “Çevrimdışı önbellek hazır” yazısını kontrol et.

Ücretsiz GitHub Pages için kaynak repo herkese açıktır. Kişisel bilgilerini, API anahtarlarını, özel marka dosyalarını repoya koyma. Uygulamanın yerel favori ve geçmiş kayıtları repoya gönderilmez. Tarayıcı verileri silinirse kayıtlar kaybolabilir; Favoriler > Yedekle ile dışa aktar. iPhone Safari ile ana ekran uygulamasının depolama alanları sürüme göre farklı olabilir; yedekle/geri yükle özelliğini kullan.

## Bilgisayarda test
`index.html` dosyasını açarak formu kullanabilirsin. PWA ve çevrimdışı önbelleği test etmek için klasör içinde `python -m http.server 8000` çalıştırıp http://localhost:8000 adresine git. iPhone'a kurulum için HTTPS yayın gerekir.

## Notlar
- Çıktı dili alan etiketlerini ve hazır talimatları belirler; kendi yazdığın serbest metni otomatik çevirmez.
- Krafted renkleri temsili olarak koyu antrasit, turuncu ve kırık beyaz seçildi. Marka modundaki renk ve tipografi metnini özelleştirebilirsin.
- SVG/CAD/STL üretmez; teknik komutlar görsel referans niteliğindedir.
- Platform seçimi ChatGPT/Gemini için doğal dil, Midjourney yeni üretim için kısa metin ve oran/negatif parametreleri oluşturur. Platforma prompt otomatik gönderilmez. Kopyalayıp yapıştır.
- Şeffaflık, oran, geometri koruma ve çözünürlük görsel modeline bağlıdır.
- İlk başarılı çevrimiçi açılış sonrası önbellek tutulduğu sürece form çevrimdışı çalışır. Tarayıcı önbelleği silebilir.
