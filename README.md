# Staj ve İş İlanı Panosu

- **Geliştirici:** İsmail Zateroğulları
- **Canlı Site (GitHub Pages):** https://zahterismail-14.github.io/webtek-ilan-panosu/

## Adım Adım Geliştirme Özeti

- **Adım 0 (Depo ve Yayın):** `webtek-ilan-panosu` GitHub deposu oluşturuldu, ilk `index.html` eklendi ve GitHub Pages yayını açıldı.
- **Adım 1 (Anlamsal İskelet):** Sayfa `header`, `nav`, `main`, `section` ve `footer` anlamsal HTML5 etiketleriyle kuruldu; ilanlar için `#durum` ve `#ilanlar` öğeleri eklendi.
- **Adım 2 (Başvuru Formu):** HTML5 doğrulama özniteliklerine (`required`, `type="email"`, `type="url"`, `pattern`) sahip `#basvuru` formu ve sayfa yenilenmeden gönderim sağlayan `form.js` yazıldı.
- **Adım 3 (Tema):** `stil.css` dosyası bağlandı, `:root` üzerinde kişisel `--ton: 1;` değişkeni ve bu tondan türeyen ana renk paleti tanımlandı.
- **Adım 4 (Duyarlı İlan Izgarası):** `#ilanlar` listesi CSS Grid (`repeat(auto-fit, minmax(280px, 1fr))`) ile telefon ekranında tek sütun, geniş ekranda çok sütunlu olacak şekilde düzenlendi.
- **Adım 5 (Veriden İlan Üretme):** `ilanlar.json` dosyasına 9 ve 10 numaralı iki yeni hayali ilan eklendi; `app.js` içindeki `fetch` hata kontrolü ve JSON ayrıştırma adımları tamamlanarak kartlar dinamik üretildi.
- **Adım 6 (Süzgeç ve Arama):** Alan seçim kutusu (`#alan`) ve büyük/küçük harf duyarsız arama kutusu (`#arama`) eklenip birlikte çalışacak şekilde `filter` mantığı kuruldu.
- **Adım 7 (Başvuracaklarım):** Her karta `.basvur` düğmesi, başlık yanına `#liste-sayisi` sayacı ve olay delegasyonu eklendi; seçilen ilanlar `localStorage` üzerinde `basvuracaklarim` anahtarıyla kalıcı hâle getirildi.
- **Adım 8 (ES Modülleri):** `fetch` işlemi `veri.js` dosyasına `export async function ilanlariGetir` olarak taşındı, `app.js` içine `import` edildi ve `index.html` betiği `type="module"` olarak güncellendi.

## Yapay Zekâ Kullanımı

Geliştirme sürecinde ödev adımlarını planlamak, CSS ızgara düzeni ve `localStorage`/ES modül yapılarında takıldığım yerleri gidermek ve DevTools "Deneyin" testlerini doğrulamak için yapay zekâdan rehberlik aldım. Eklenen her kod adım adım yerelde (Live Server) ve canlı GitHub Pages sitesinde test edilerek doğrulandı.