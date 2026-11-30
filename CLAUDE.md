# Proje: Prof. Dr. H. Aliyar Demirci akademik web sitesi

## Amaç
Pamukkale Üniversitesi Hukuk Fakültesi Dekanı Prof. Dr. H. Aliyar Demirci için ücretsiz, profesyonel, Türkçe, statik (HTML + CSS) akademik web sitesi. GitHub Pages'te https://aliyardemirci.com adresinde yayında.

## Kişiler ve kullanıcı
- Siteyi güncelleyecek kişi: **Arif** (Mekatronik Mühendisliği öğrencisi). Hoca siteyi kendisi güncellemeyecek.
- Arif'in teknik seviyesi: ROS/robotik bilir ama **web ve GitHub'da yeni başlayan**. Adımları basit, tek tek, nereye tıklanacağını söyleyerek anlat. Teknik terimi ilk geçtiği yerde açıkla. Türkçe yaz.

## Kesin kurallar
1. Siteye YALNIZCA `kaynak/ozgecmis-kaynak.pdf` (hocanın özgeçmişi) içindeki bilgi girer. Yayın, tarih, başlık, iletişim bilgisi **uydurma**. Eksik bilgi varsa Arif'e sor.
2. Kişisel cep telefonu ve ev adresi yayınlanmaz. Onaylı iletişim: Dekanlık telefonu `258 296 28 08` ve `ademirci@pau.edu.tr`.
3. Duyurular sayfası YOK.
4. Hoca bölüm başkanlığı dahil görevlerine devam ediyor.
5. Fotoğraf: ana sayfada ve paylaşım etiketlerinde `images/haliyar-demirci-dekanlik.jpg` (640×800). Kaynak: Hukuk Fakültesi dekan sayfasındaki fotoğraf (https://www.pau.edu.tr/hf/tr/sayfa/dekan-14), göğüsten yukarı kırpıldı (Arif kararı, 30 Kasım 2026). Eski `images/haliyar-demirci.png` dosyasını silme.
6. Sayfa yapısı değişmeyecek (aşağıya bak). Yeni sayfa eklemeden önce Arif'e sor.

## Sayfa yapısı (dosya adları)
- `index.html` Ana Sayfa (onaylı tanıtım yazısı + fotoğraf + kartlar)
- `ozgecmis.html` Özgeçmiş (eğitim, görevler, ödüller, çalışma alanları)
- `akademik-calismalar.html` (alt sayfalara kartlar)
  - `kitaplar.html`
  - `makaleler-ve-kitap-bolumleri.html` ("Diğer Dergiler" bu sayfada ayrı başlık)
  - `bildiriler.html`
  - `katildigi-bilimsel-toplantilar.html`
  - `davetli-konusmalar.html`
  - `editorluk.html`
  - `juri-uyelikleri-ve-organizasyonlar.html` (2015: organizasyon + jüri, 2016: yalnızca organizasyon)
- `dersler.html` (her ders PAÜ EBS ders sayfasına bağlı, yeni sekmede açılır; İngilizce sayfada `lng=2`. Adresler EBS program sayfalarından alındı: lisans `Program.aspx?lng=1&dzy=3&br=20&bl=55&pr=49`, YL `dzy=6&br=427&bl=490&pr=454`, doktora `dzy=8&br=427&bl=490&pr=340`. "Siyaset Bilimine Giriş" EBS'de bulunamadı, bağlantısız.)
- `iletisim.html`
- `404.html`
- `css/style.css`, `js/menu.js` (telefonda menü düğmesi)
- `en/` İngilizce sürüm (Arif onayı, 30 Kasım 2026): Türkçe sayfaların **aynı dosya adlarıyla** İngilizce karşılıkları (`en/index.html`, `en/ozgecmis.html` …). 404 yalnızca kökte.
- `favicon.ico`, `images/icon-192.png`, `images/apple-touch-icon.png` (site simgesi: lacivert zemin, beyaz "AD", bordo çizgi)
- `images/paylasim-tr.jpg`, `images/paylasim-en.jpg` (1200×630 paylaşım görselleri, `og:image`)

## İngilizce sürüm kuralları
- Sağ üstte dil düğmesi (`<nav class="dil">`): çerçeveli "TR | EN" kutusu, seçili dil beyaz zeminde. Telefonda da ikisi görünür; menü düğmesi telefonda ☰ simgesi (`aria-label` Menü/Menu). Her sayfa diğer dildeki **aynı sayfaya** bağlanır.
- **Senkron:** Türkçe sayfada bir şey değişince `en/` içindeki aynı sayfa da güncellenir. Yayın künyeleri İngilizce sayfalarda da **orijinal Türkçe** halleriyle durur (`lang="tr"`); çevrilmez. Yalnızca başlıklar, menüler, özgeçmiş, dersler, iletişim ve tanıtım yazısı çevrilir.
- Her sayfada `hreflang` (tr, en, x-default=tr) ve dile göre `og:locale`. Yeni sayfa eklenirse iki dilde de eklenir ve `sitemap.xml`'e (iki adres) yazılır.
- `en/` sayfalarında yollar `../css/`, `../js/`, `../images/` ile başlar. `404.html` mutlak yollar kullanır (`/css/style.css`, `/`), çünkü `/en/...` altındaki bulunamayan adreslerde de gösterilir.

## Tasarım
- **CSS değişince** tüm sayfalardaki `css/style.css?v=TARİH` sürüm etiketini güncelle (tarayıcı önbelleği eski CSS'i göstermesin; bir kez EN düğmesi bu yüzden görünmedi).
- Dolgu/açıklama cümlesi ekleme ("Yayınlar ve akademik faaliyetler.", "Doçentlik öncesi ödüller.", "Bu sitede" gibi). Arif bunları yapay zekâ izi olarak görüyor ve kaldırttı (1 Aralık 2026). Başlık + içerik yeterli.
- Renkler: zemin `#FAF8F3`, metin `#2B2B2B`, ana lacivert `#1F3A5F`, vurgu bordo `#8B2E2E` (CSS değişkenleri `:root` içinde).
- Yazı tipleri: başlıklar **Playfair Display**, metin **Inter** (Google Fonts, her HTML dosyasının `<head>` kısmında).
- Dil: Türkçe (`<html lang="tr">`). İngilizce sürüm sadece istenirse, sonra.
- Telefonda ve bilgisayarda düzgün görünmeli (CSS'in sonundaki `@media (max-width:760px)`).

## Özgeçmişe uygulanan düzeltmeler (yapıldı, bozma)
- "Takdim" (Mustafa Çalık, MHP Hareketi Kaynakları ve Gelişimi, 2024) kitap bölümü olarak gösteriliyor.
- "Meşrutiyet Dönemi" (Yakın Dönem Türk Politik Tarihi, 2005) sayfa: ss. 11-23.
- "Endülüs'ün Aynasında…" kitap bölümlerinden kaldırıldı (Arif kararı, 17 Kasım 2026); bildirilerde ve katıldığı bilimsel toplantılarda (27-30 Nisan 2017, Barcelona) duruyor.
- "31 Mart 2024 Mahallî Seçimleri" makalesi bir kez gösteriliyor (özgeçmişte iki kez geçiyordu).
- Yazım: Gelişimi, sayı, Osmanlı-Türk, Meşrutiyet.
- "Ali Fuad Başgil" (Modern Türkiye'de Siyasî Düşünce, Liberalizm, C. 7, İletişim Yayınları, 2005) sayfa: ss. 282-299. Doğru aralık bu (Arif teyidi, 30 Kasım 2026).

## Özgeçmişte çelişkili/belirsiz olup Arif'e sorulacaklar (kendin karar verme)
- "Kamusal Alanda Medenîleşme…" ve "Bir Biyografinin İzinde…" gibi satırlarda editör/baskı bilgileri özgeçmişteki gibi bırakıldı.

## Yayın (canlı)
- Canlı adres: **https://aliyardemirci.com** (GitHub Pages, depo `github.com/aliyard/aliyardemirci-web`, `main` dalı, `/ (root)`). Eski `arifcandemirci/...` deposu taşındı.
- `CNAME` dosyası (içinde `aliyardemirci.com`) GitHub Pages ayarından oluştu. **Dokunma.**
- DNS: `@` için 4 A kaydı (185.199.108-111.153), `www` için CNAME → `aliyard.github.io`. HTTPS açık; http ve www adresleri https://aliyardemirci.com'a yönleniyor.
- Push sonrası yayın 1-2 dakika sürer (`gh api repos/aliyard/aliyardemirci-web/pages/builds/latest` ile durum görülebilir).

## Arama motoru (SEO) ayarları (yapıldı, bozma)
- Hocanın tam adı: **Hüseyin** Aliyar Demirci (Arif verdi; dekan sayfasında da böyle). Ana sayfa `<title>` ve `<h1>`: "Prof. Dr. Hüseyin Aliyar Demirci". Diğer sayfalar "Sayfa | Prof. Dr. H. Aliyar Demirci".
- Her sayfada: ayrı `meta description` (≤160 karakter, yalnızca sitedeki bilgi), `canonical`, Open Graph (`og:locale` tr_TR). `404.html`: `noindex`.
- `index.html`: JSON-LD `@graph` = WebSite (site adı "Prof. Dr. Hüseyin Aliyar Demirci", Google'da site adı olarak görünsün diye) + Person. `en/index.html`: İngilizce Person. Telefon yok. `sameAs` şimdilik yok; YÖK profili eklenmeyecek (Arif kararı, 30 Kasım 2026).
- `sitemap.xml` (24 adres: 12 Türkçe + 12 İngilizce, 404 hariç) ve `robots.txt` kök dizinde. Sayfa eklenir/değişirse sitemap `lastmod` güncellenir.

## "Friday check" (Cuma kontrolü)
Arif "Friday check" dediğinde: canlı siteyi aç, tüm sayfaların yüklendiğini, menü ve iç bağlantıların çalıştığını, fotoğrafın göründüğünü, telefon ve bilgisayar görünümünde bozukluk olmadığını kontrol et ve kısa, sade bir rapor ver. Canlı adres: https://aliyardemirci.com

## Çalışma şekli
- Değişiklik yapmadan önce ne yapacağını bir cümleyle söyle; bitince ne değiştiğini kısaca özetle.
- Her değişiklikten sonra: iç bağlantıları (`href`, `src`) tara, yazım hatalarına bak, telefon genişliğinde (390 px) ve masaüstünde (1280 px) kontrol et.
- Git kullanıyorsan: küçük, açık Türkçe/İngilizce commit mesajları. `git push` öncesi Arif'e sor.
