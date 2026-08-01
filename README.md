# Kadran

Braun / Dieter Rams görsel dilinde oyun kütüphanesi, seans sayacı ve istatistik uygulaması.
Tek dosya, derleme adımı yok, sunucu gerekmiyor.

## GitHub Pages ile yayına alma

1. GitHub'da yeni bir depo aç, adı `kadran` olsun, **Public** seç.
2. `kadran.html` dosyasını depoya yükle ve adını **`index.html`** yap.
   (Dosya adı `index.html` olmazsa adresin sonuna dosya adını yazman gerekir.)
3. Depoda **Settings, Pages** bölümüne gir.
   **Source** olarak `Deploy from a branch`, **Branch** olarak `main` ve `/ (root)` seç, kaydet.
4. Bir iki dakika sonra adres hazır olur:
   `https://KULLANICIADIN.github.io/kadran/`
5. iPhone veya iPad'de Safari ile aç, paylaş menüsünden **Ana Ekrana Ekle** de.
   Uygulama tam ekran açılır, adres çubuğu görünmez.

## Oyun bilgilerinin otomatik gelmesi

Uygulama üç kaynaktan veri çekebilir. Ayarlar bölümündeki **VERİ KAYNAĞI** panelinden seçilir.

| Kaynak | Anahtar | Verdiği bilgiler |
| --- | --- | --- |
| **RAWG** | Ücretsiz anahtar gerekir | Oyun künyesi, kapak görseli, kullanıcı puanı, ortalama oynanma süresi, geliştirici, yayıncı, platform, tür, yaş sınırı, başarım listesi |
| **Wikidata** | Gerekmez | Metacritic puanı, ayrıca anahtarsız aramada yıl, geliştirici, yayıncı, seri, platform, tür |
| **Claude** | Gerekmez | Yalnızca Claude arayüzü içinde çalışır, GitHub Pages'te çalışmaz |

**OTOMATİK** seçiliyken sırayla RAWG (anahtar varsa), sonra Wikidata denenir.

### RAWG anahtarı alma

1. `https://rawg.io/apidocs` adresine gir, **Get API key** de, ücretsiz hesap aç.
2. Panelde görünen anahtarı kopyala.
3. Uygulamada **Ayarlar, VERİ KAYNAĞI, RAWG anahtarı** alanına yapıştır, **KAYDET** de.
4. **BAĞLANTIYI SINA** düğmesiyle doğrula.

Anahtar yalnızca kendi tarayıcının yerel deposunda tutulur. HTML dosyasının içine yazılmaz,
depoya gönderilmez. Anahtarı depoya asla ekleme; herkes okuyabilir.

Ücretsiz katman aylık 20.000 istek verir. Bu uygulama arama başına bir, oyun eklerken bir istek yapar.

## Temalar

Ayarlar bölümünden 18 palet seçilebilir, seçim cihazda saklanır.

**Açık:** KUM (sıcak gri, Braun turuncusu), TEBEŞİR (beyaz, sinyal kırmızısı),
ZEYTİN (kum yeşili, pas), KİL (kil pembesi, çam yeşili), SİS (soğuk gri, çivit),
GÜL (solmuş gül, bordo), KİREÇ (kireç taşı, kiremit), ŞAFAK (şeftali, çivit mavisi),
TUZ (tuz beyazı, derin çam).

**Koyu:** GRAFİT (gece, sıcak turuncu), LACİVERT (derin mavi, altın),
MÜREKKEP (mürekkep siyahı, kehribar), BAKIR (kahve siyahı, bakır),
ORMAN (orman gecesi, yosun), EFLATUN (gece moru, leylak), ÇELİK (çelik grisi, buz mavisi),
ŞARAP (şarap siyahı, gül), ZÜMRÜT (zümrüt gecesi, nane).

## Dosyalar

Depoya şu dosyaların hepsi yüklenmeli:

- `index.html`, uygulamanın kendisi
- `manifest.webmanifest`, ana ekrana eklendiğinde uygulama gibi açılmasını sağlar
- `icon-180.png`, `icon-192.png`, `icon-512.png`, uygulama ikonları

Ana ekrana eklediğinizde kadran ikonu görünür, uygulama tam ekran ve adres çubuğu olmadan açılır.

## Puanlar ve başarımlar

- Oyunun künyesi, kapak görseli ve süresi **RAWG**'den gelir.
- **Metacritic** puanı **Wikidata**'dan alınır, anahtar gerekmez. Wikidata'da kayıt yoksa
  RAWG'nin kendi Metacritic değeri kullanılır ve künyede puanın kaynağı yazar.
- Künye sayfasındaki **PUANLARI TAZELE** puanı, kapağı ve süreyi yeniler.
  Kaynak yanıt vermezse **ELLE GİR** ile puanı kendin yazabilirsin.
- **BAŞARIMLARI ÇEK** oyunun başarım listesini RAWG'den indirir, her satıra dokunarak
  aldıklarını işaretlersin. Liste tazelendiğinde işaretlerin korunur.
- **YÜZDE YÜZ** ve **PLATİN** düğmeleri oyunu tamamlanmış olarak işaretler,
  ana sayfada ve istatistiklerde sayılır.

## Puan renkleri

Puanlar renkli daireler içinde gösterilir, renk temanın kendi paletinden gelir:

- 90 ve üzeri, vurgu rengi
- 80 ile 89 arası, olumlu renk
- 70 ile 79 arası, uyarı rengi
- 70 altı, koyu mürekkep
- puan yoksa gri

## Mağaza, ek paketler ve oylar

- **Mağaza sayfası:** RAWG'den oyunun tüm mağaza bağlantıları çekilir. Künyede seçtiğin platforma
  uyan mağaza (PlayStation Store, Steam, Xbox Store, Nintendo Store, App Store, Google Play, GOG,
  Epic, itch.io) büyük düğme olarak çıkar, diğerleri altında şerit halinde durur.
  Platformu değiştirince düğme de değişir. Ana sayfada da kısayolu vardır.
- **Ek paketler ve sürümler:** RAWG'nin additions listesi; DLC adı, yılı ve varsa kendi puanı.
  İlk beşi görünür, tamamı açılabilir.
- **Oy sayısı:** Oyunu kaç kişinin puanladığı, RAWG'nin oylama sayısıdır.
- **Metacritic oyuncu puanı** hiçbir açık serviste yayınlanmaz. Bu yüzden künyedeki
  **ELLE GİR** alanına sitedeki 10 üzerinden değeri 10 ile çarpıp yazabilirsin; girdiğinde rozet
  MC OYUNCU olarak, girmediğinde RAWG OYUNCU olarak gösterilir.
  Metacritic sayfasının bağlantısı da künyede ve ana sayfadadır.

## Gelecek oyunlar

Alt paneldeki dördüncü sekme. Önümüzdeki bir yıl içinde çıkacak, RAWG'de en çok kişinin
listesine eklediği 40 oyunu gösterir.

- **Süzgeçler:** ÇOK BEKLENEN (700 kişiden fazla), BEKLENEN (180 kişiden fazla), TÜMÜ.
- **Sıralama:** beklentiye veya çıkış tarihine göre.
- Her kartta kapak, çıkış tarihi, kalan süre, platform simgeleri, tür ve beklenti çubuğu vardır.
  **EKLE** ile oyun doğrudan kütüphaneye girer, çıkış tarihi ve kapağı da taşınır.
- **Liste yalnızca ayarlardan yenilenir.** Sayfayı açmak, süzmek, sıralamak veya oyun eklemek
  hiçbir istek harcamaz; yenileme tek bir istektir. Ayarlardan listeyi temizleyebilirsin.

## İstatistik tabloları

İstatistik sayfasında **GÜN**, **HAFTA** ve **YIL** olmak üzere üç tablo var. Her hücre bir günü,
haftayı veya ayı temsil eder; zemini o dönemde oynanan süreye göre vurgu renginin tonlarıyla boyanır.
Hücrenin üstüne gelince tam süre görünür.

## Düzenleme

- Künye sayfasındaki **DÜZENLE** ile oyun adı, yıl, süre, geliştirici ve yayıncı değiştirilebilir.
- Seans defterindeki her kaydın yanında silme düğmesi vardır, iki dokunuşla siler.
  Yanlışlıkla açık kalan sayaçları böyle temizleyebilirsin.
- **TÜM SEANSLAR** ile listenin tamamı açılır.

## Veri nerede duruyor

Tüm kütüphane, seanslar ve ayarlar tarayıcının yerel deposunda (localStorage) saklanır.
Sunucuya hiçbir şey gönderilmez.

- Aynı tarayıcı, aynı adres: veriler kalıcıdır.
- Başka cihaza taşımak için: **Ayarlar, VERİ, YEDEK AL** ile metni kopyala,
  öbür cihazda **GERİ YÜKLE** ile yapıştır.
- Tarayıcı verilerini temizlersen kütüphane de silinir. Ara sıra yedek al.

## Sayaç

Sayaç mutlak zaman damgasıyla çalışır. Uygulamayı kapatsan, telefonu kilitlesen bile
süre işlemeye devam eder; geri döndüğünde kaldığı yerden okur.
Aynı anda tek seans açık olabilir.
