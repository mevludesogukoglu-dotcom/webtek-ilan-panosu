# Staj ve İş İlanı Panosu

**Ad Soyad:** Mevlüde Nur Soğukoğlu  
**Canlı Site (GitHub Pages):** https://mevludesogukoglu-dotcom.github.io/webtek-ilan-panosu/

## Adım Adım Yapılanlar

- **Adım 0 (Depo ve Yayın):** `webtek-ilan-panosu` adlı herkese açık GitHub deposu oluşturuldu, ilk `index.html` eklendi ve GitHub Pages üzerinden yayına alındı.
- **Adım 1 (Anlamsal İskelet):** Sayfa `header`, `nav`, `main`, `section` ve `footer` gibi anlamsal HTML5 etiketleriyle yapılandırıldı; `#durum` ve `#ilanlar` öğeleri yerleştirildi.
- **Adım 2 (Başvuru Formu):** `#basvuru` formu HTML5 doğrulama kuralları (`required`, `type="email"`, `type="url"`, `pattern`, `title`) ve `label for/id` bağlarıyla kuruldu. `form.js` ile form gönderiminde sayfa yenilenmesi engellendi.
- **Adım 3 (Tema):** `stil.css` oluşturuldu ve `:root` üzerinde `--ton: 351` değişkeniyle renk sistemi kuruldu.
- **Adım 4 (Duyarlı İlan Izgarası):** CSS Grid (`repeat(auto-fit, minmax(280px, 1fr))`) ile telefon genişliğinde tek sütun, geniş ekranda çok sütunlu duyarlı kart düzeni oluşturuldu.
- **Adım 5 (Veriden İlan Üretme):** `ilanlar.json` dosyasına 9 ve 10 numaralı iki yeni ilan eklendi. `app.js` içindeki `fetch` hata kontrolü ve JSON okuma kısımları tamamlandı.
- **Adım 6 (Süzgeç ve Arama):** `#alan` seçim kutusu ve `#arama` giriş alanı eklenerek pozisyon/firma adına göre büyük-küçük harf duyarsız (`toLocaleLowerCase("tr")`) anlık filtreleme yapıldı.
- **Adım 7 (Başvuracaklarım):** Her karta `.basvur` düğmesi ve başlık yanına `#liste-sayisi` sayacı eklendi. Olay delegasyonu ile seçilen ilan id'leri `localStorage` üzerinde `basvuracaklarim` anahtarıyla kalıcı hâle getirildi.
- **Adım 8 (ES Modülleri):** Veri çekme işlevi `veri.js` modülüne taşındı, `app.js` içine `import` ile aktarıldı ve `index.html`'de `type="module"` kullanıldı.

## Yapay Zekâ Kullanımı

Bu ödevde adımları sırayla takip etmek, Git/VS Code komutlarını doğrulamak, CSS yerleşimini düzenlemek ve JavaScript modül/delegasyon yapısını anlamak için yapay zekâ desteğinden (Gemini) yararlanıldı. Tüm kodlar satır satır incelenerek ve "Deneyin" kutularındaki DevTools testleri bizzat uygulanarak projeye eklendi.