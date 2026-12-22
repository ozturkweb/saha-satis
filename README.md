# Saha Satış

**Sahadaki satış ekibiniz için Android satış uygulaması, online yönetim paneli, web vitrini ve tanıtım sitesi.**

Saha Satış; internet olmasa da satış yapabilen Android uygulaması, Kasa Satış'tan tanıdığınız hızlı
web yönetim paneli, kendi alan adınızda ürün vitrini ve tek sayfalık tanıtım sitesini tek sistemde
toplar. Barkodlu satış, cari ve veresiye, stok, kasa takibi, Z raporu, mal kabul, alış faturası,
iade ve raporlar aynı veriyle çalışır.

> Bu depoda **kaynak kod bulunmaz**. Yalnızca kurulum paketleri (GitHub Releases) ve tanıtım
> içerikleri yer alır. Kurulum, alan adı ve uygulama teslimi Öztürk WebTech tarafından yapılır.

---

## İndir

| Kurulum | Sürüm | SHA-256 |
|---|---|---|
| [SahaSatis-php-api-1.23.0.zip](https://github.com/ozturkweb/saha-satis/releases/download/v1.23.0/SahaSatis-php-api-1.23.0.zip) | Sunucu paketi 1.23.0 (panel + vitrin + tanıtım sitesi + API) | `5c07e303fa03391e784e621fbbb1767459ac3bb460af59579928864a13c55440` |
| [SahaSatis-1.22.0.apk](https://github.com/ozturkweb/saha-satis/releases/download/v1.23.0/SahaSatis-1.22.0.apk) | Android uygulaması 1.22.0 | `df9cccf5aade0aba1db796838cdd639d59057f1554297caf6c73a409839f8927` |

- Tüm sürümler: [Releases](https://github.com/ozturkweb/saha-satis/releases)
- Sunucu paketi PHP 8.2+ ve MySQL 5.7/8 kullanan cPanel hosting hesabına kurulur.
- Android uygulaması Android 8.0 ve üzeri telefonlarda çalışır; sunucu adresi uygulamaya tanımlanır.

### Kurulum

Her işletme kendi alan adı, kendi cPanel hesabı ve kendi MySQL veritabanıyla çalışır; veriler
başka işletmelerle aynı havuzda tutulmaz. Kurulumu, alan adını ve telefon kurulumlarını biz
üstleniriz; işletmenize hazır olarak teslim edilir.

- **Sunucu paketi:** yönetim paneli, ürün vitrini, tanıtım sitesi ve mobil uygulamanın bağlandığı API.
- **Android uygulaması:** sahada satış, tahsilat, alış, iade, sayım ve rota işlemleri; internet
  olmasa da çalışır, bağlantı gelince kendiliğinden eşitlenir.

---

## Tanıtım sayfası

- **Görsel tanıtım sayfası:** https://ozturkweb.github.io/saha-satis/tanitim/site-saha-satis.html
- **Ayrıntılı tanıtım (Markdown):** https://github.com/ozturkweb/saha-satis/blob/main/docs/TANITIM.md
- **Siteye hazır içerik:** [docs/tanitim/site-icerigi-saha-satis.md](docs/tanitim/site-icerigi-saha-satis.md)
- **Tüm ekran görüntüleri:** [docs/tanitim/ekranlar](docs/tanitim/ekranlar) ve [docs/tanitim/gorseller](docs/tanitim/gorseller)

---

## Tek sistem, dört yüz

### 01 · Android uygulama

Sahadaki telefonunuz, cebinizdeki satış terminali. İnternet olmasa da satar, tahsil eder, kaydeder.

- **Müşteri önce gelir:** Müşteriyi seçin; toptan ya da perakende fiyat kendiliğinden uygulanır.
- **Kamera ile barkod:** Ürünü okutun ya da adıyla arayın; miktar artırıp azaltın, satırı düzenleyin.
- **Çevrimdışı çalışma:** Satış, tahsilat, alış ve iade telefonda kaydedilir; bağlantı gelince gönderilir.
- **Veresiye ve tahsilat:** Cari hesap, borç ve alacak, hızlı tahsilat, ürün geçmişi, tek dokunuşla iade.
- **Rotalar ve harita:** Müşteri konumları haritada; günlük ziyaret planı ve en kısa sıra.
- **Fiş ve etiket:** Bluetooth termal yazıcıya 58/80 mm Türkçe ve logolu fiş; EAN-13 etiket.
- **Alış, sayım, gelir-gider:** Faturadan mal kabul, barkodla stok sayımı, günlük giderler.

![Mobil satış sepeti](docs/tanitim/ekranlar/mobil-satis-sepet.png)
![Mobil Genel Bakış](docs/tanitim/ekranlar/mobil-genel-bakis.png)

### 02 · Yönetim paneli: online kontrol paneli

Tarayıcıdan açılan panel, Kasa Satış'ta alıştığınız hızlı satış ekranını internete taşır.

- **Satış Yap:** Çoklu sepet sekmeleri, hızlı ürünler ve kendi hızlı satış sekmeleriniz, muhtelif ürün,
  satır ve genel iskonto, çoklu ödeme, para üstü, kasa aç-kapat, 80 mm fiş, F1-F10 kısayolları.
- **Sepet kaybolmaz:** Sepet tarayıcıda otomatik saklanır; başka sayfaya geçip döndüğünüzde yerinde durur.
- **Her ekranda sağ tık:** Ürünler, satışlar, cariler, kasa, sayım ve raporlarda Kasa'daki hızlı işlem menüleri.
- **Ürün ve stok:** Arama ve sayfalama, fiyat değiştir, hızlı stok girişi, stok düzelt, kritik stok,
  CSV içe aktarma, Fiyat Çalışma Listesi.
- **Stok sayımı:** Tam, parçalı ya da barkodlu; kör sayım, artı-eksi fark ve nedeni.
- **Cari ve kasa:** Ekstre, tahsilat, ödeme, bakiye düzeltme, vadesi geçenler; kasa ve banka hesapları,
  virman, gelir-gider, yazdırmaya hazır Z raporu.
- **Alış ve satış sonrası:** Onay kuyruklu mal kabul, alış faturası, ürün bazlı iade, satır düzenleme,
  satış iptali, A4 fatura ve irsaliye, teklifler.
- **Raporlar:** Kârlılık, günlük kâr, satış kaybı, 6 aylık, kategori, rota kırılımı, en çok satanlar; CSV.
- **Yönetim:** Kullanıcılar, rol ayrımı, şubeler, isteğe bağlı 2FA, günlük otomatik yedek.

![Panel Satış Yap ekranı](docs/tanitim/ekranlar/panel-satis-yap.png)

### 03 · Web vitrin

Müşterinizin kataloğu, kendi alan adınızda.

- **Tüm katalog:** Kategori sekmeleri, arama, stokta olan ve tükenen ürünler, ürün açıklaması ve görseli.
- **Üyelik ve üyeye özel fiyat:** Ziyaretçi fiyatı görmez; onaylı üye güncel fiyatları ve sipariş imkânını görür.
- **Sepet, sipariş ve takip:** Müşteri sepetini oluşturur, siparişin durumunu takip eder; WhatsApp'tan da sipariş verir.
- **Siparişler panelde:** Vitrin Siparişleri ve Vitrin Üyeleri; bekleyen siparişi tek tuşla satışa dönüştürün.
- **Görünüm panelden:** Logo, kapak görseli, duyuru şeridi, renkler, başlıklar, iletişim bilgileri ve öne çıkanlar.

![Web vitrini](docs/tanitim/gorseller/saha-vitrin.png)

### 04 · Tanıtım sitesi

İşletmenizin tek sayfalık vitrini.

- **Tek sayfa, sade düzen:** Kapak, hakkımızda, hizmetler, öne çıkan ürünler, iletişim ve sosyal medya.
- **Ulaşmak kolay:** Telefon, WhatsApp, adres, çalışma saatleri ve harita tek dokunuşla karşınızda.
- **İçerik panelden:** Başlıklar, metinler, görseller, renkler, butonlar ve bağlantılar paneldeki Ayarlar bölümünden düzenlenir.
- **Boş bölüm görünmez:** Doldurmadığınız alanlar sitede hiç yer kaplamaz.

![Tanıtım sitesi](docs/tanitim/gorseller/saha-kartvizit-site.png)

---

## Öne çıkanlar

- **İnternetsiz satış:** Satış, tahsilat, alış ve iade telefonda kuyruğa alınır; bağlantı gelince kendiliğinden gönderilir. Aynı işlem iki kez kaydedilmez.
- **Kasa Satış'tan tanıdık panel:** Çoklu sepet sekmeleri, hızlı ürünler, iskonto, çoklu ödeme, kasa aç/kapat, fiş ve F1-F10 kısayolları.
- **Veresiye derli toplu:** Cari ekstre, tahsilat/ödeme, borç-alacak, bakiye düzeltme, ürün geçmişi ve vadesi geçenler.
- **Mal kabuller onay kuyruğunda:** Telefondan gelen belgeler panelde bekler; barkodla eşleştirin ya da yeni ürün açın, onaylayınca alış faturasına dönüşür.
- **Gün sonu Z raporu:** Kasa Takibi; beklenen nakit, sayılan ve fark, yazdırmaya hazır.
- **50.000+ ürün ölçeği:** Panelde sayfalama ve hızlı arama, uygulamada sayfalı katalog senkronu.
- **Güvenlik:** Rol ayrımı, HTTPS, güvenlik başlıkları, giriş kilidi, isteğe bağlı kullanıcı bazlı 2FA, günlük otomatik yedek.

---

## Sistem gereksinimleri

- **Sunucu:** PHP 8.2+ ve MySQL 5.7/8 kullanan cPanel hosting hesabı, kendi alan adı.
- **Telefon:** Android 8.0+; isteğe bağlı Bluetooth termal yazıcı (58/80 mm, ESC/POS veya Zebra CPCL).

---

## Lisans / kullanım

Bu ürün ticari bir yazılımdır; her işletme kendi alan adı ve veritabanında çalışır. Bu depoda
yalnızca kurulum paketleri ve tanıtım içerikleri yayınlanır; kaynak kod paylaşılmaz.
