# Saha Satış · Tanıtım Dosyası

**Ürün:** Saha Satış (Android satış + web yönetim paneli + web vitrin + tanıtım sitesi)  
**Kullanım:** Web sitesi, WhatsApp/Instagram, lansman e-postası ve satış görüşmesi.  
**Tek dosya landing:** `docs/tanitim/site-saha-satis.html`  
**Site içeriği:** `docs/tanitim/site-icerigi-saha-satis.md` / `.html` (TinyMCE/WordPress).  
**Görseller:** `docs/tanitim/gorseller/` ve `docs/tanitim/ekranlar/` (örnek ekranlar).

> Tanıtımdaki tüm işletme, ürün ve tutarlar temsilîdir; gerçek müşteri veya
> geliştirme verisi kullanılmamıştır. Görseller de örnek ekranlardır.

---

## 1. Tek cümlede

> **Saha Satış**, sahadaki satış ekibinin telefonunu satış terminaline çeviren;
> internet olmasa da satışa devam eden, Kasa Satış tarzı web yönetim paneli,
> kendi ürün vitrini ve tanıtım sitesiyle gelen barkodlu satış ve ön muhasebe
> sistemidir.

### Kime hitap eder

- Toptan/perakende mal dağıtan saha satış ekipleri
- Bakkal, market, şarküteri ve gıda satıcıları
- Müşteriye yerinde satış yapan, veresiye defteri tutan işletmeler
- Günlük ziyaret planı, tahsilat ve stok takibi yapan ekipler

---

## 2. Neden Saha Satış? · Kolaylıklar öne çıkar

| Dert | Saha Satış’ın cevabı |
|---|---|
| İnternet yokken satış duruyor | Telefonda satış; bağlantı gelince kendiliğinden gönderim, aynı işlem iki kez yazılmaz |
| Kasa başında uzun kuyruk | Panelde Kasa Satış’tan tanıdık tam ekran “Satış Yap”: barkod → sepete ekle → tek tuş ödeme |
| Kalabalık katalogda ürün aramak | Hızlı ürün kutuları, kendi sekmeleriniz, barkod veya ad ile anında arama |
| Unutulan iskonto / yanlış ödeme | Satır iskontosu, genel iskonto, çoklu ödeme (nakit+kart+veresiye), para üstü, F1–F10 kısayolları |
| Veresiye defteri karışıyor | Müşteri hesabı; satış, tahsilat, ödeme ve borç/alacak ayrı hareketler |
| “Kim ne aldı, ne kadar borcu var?” | Cari ekstre + ürün geçmişi; ekstrede açıklama düzenle, hareket sil, yazdır |
| Kasanın gün sonu belirsiz | Kasa Takibi + Z Raporu: beklenen nakit, sayılan, fark; tek tuşla yazdır |
| Telefondan gelen mal kabul PC’de kayboluyor | **Mal Kabuller** onay kuyruğu: barkodla eşleştir veya yeni ürün oluştur, onayla → alış faturası |
| Müşteri internetten sipariş veremiyor | Kendi alan adınızda **web vitrin**: üyelik, üyeye özel fiyat, sepet, sipariş takibi |
| Müşteri sizi internette bulamıyor | Alan adınızda **tanıtım sitesi**: hizmetler, öne çıkan ürünler, WhatsApp, konum, sosyal medya |
| Fiyat değişikliği dağınık | **Fiyat Çalışma Listesi**: yeni satış/alış/KDV hazırla, tek tuşla uygula |
| Toptan/perakende fiyat karışıyor | Müşteri fiyat türüne göre doğru fiyat otomatik uygulanır |

---

## 3. Tek sistem, dört yüz

### 3.1 Android uygulama

- **Çevrimdışı satış:** satış, cari, kasa, alış ve iade kuyruğa alınır; internet gelince idempotent (`op_id`) gönderilir, sunucu reddinde yerel etki geri alınır.
- **Müşteri-önce POS:** satışta önce müşteri seçilir; ürünler arama/barkodla gelir, sepet boş açılır.
- **Kamera ile barkod:** ürünü okutun; toptan/perakende fiyat, miktar, satır toplamı anında.
- **Tahsilat ve ödemeler:** satış veresiyeye yazılır, tahsilat/ödeme ayrı ekranda; nakit/kart.
- **Cari:** müşteri/tedarikçi ayrı; ekstre, ürün bazlı iade, ürün/fatura sorgulama, konum/harita.
- **Rotalar:** günlük ziyaret planı, duraklar, ziyaret işaretleme, en yakın sıralama (OSM/Google Maps).
- **Stok sayımı:** tam, parçalı/barkodlu, kör; adet veya +/- fark, fark nedeni, kapatmadan önce özet.
- **Alış faturası & gelir-gider:** telefonla alış ve mal kabul, gider ekleme.
- **Fiş yazıcı:** ESC/POS + Zebra CPCL, 58/80 mm, Türkçe, logo, yan boşluk; Bluetooth.
- **Diğer:** EAN-13 etiket, yedekleme, koyu tema, çevrimdışı katalog senkronu (50.000+ ürün).

### 3.2 Yönetim paneli: Kasa Satış web'de

Kasa Satış masaüstü programının tüm ekran anlayışı tarayıcıya taşındı:

- **Satış Yap:** tam ekran, çoklu sepet sekmeleri, müşteri/peşin çubuğu, barkod kutusu, satır tablosu (miktar +/- , iskonto), toplamlar + tuş takımı + verilen/para üstü, nakit/kart/çoklu/veresiye, kasa aç/kapat, 80 mm fiş yazdırma, F1/F3/F4/F7/F8/F9/F10 kısayolları, sepet otomatik saklama.
- **Hızlı Ürünler:** sağ tık menüsü (Ürünü düzenle, Fiyat değiştir, Hızlı ürünlerden çıkar), “Düzenle” penceresi (ekle/çıkar, sırala), özel **Hızlı Satış Sekmeleri**.
- **Her ekranda sağ tık:** Kasa’daki menüler birebir · sepet satırı, ürünler, satışlar, cariler, kasa takibi, gelir-gider, stok sayımı, raporlar.
- **Ürünler:** düzenle, fiyat değiştir, fiyat çalışma listesi, stok hareketleri, hızlı stok girişi, stok düzelt, hızlı satışa ekle/çıkar, etiket, alış faturası, sil; toplu fiyat/KDV, CSV içe aktarma.
- **Satışlar:** A4 fatura, sevk irsaliyesi, satışı kopyala (beklet), ürün iadesi, satırları düzenle, iptal; filtre/tarih/rota.
- **Alışlar:** yeni alış faturası, düzenleme, iptal; **Mal Kabuller** onay kuyruğu.
- **Cariler:** ekstre, tahsilat al, ödeme yap, borçlandır, alacaklandır, bakiye düzelt, ürün geçmişi, ürün bazlı iade, geciken ödemeler.
- **Kasa Takibi:** kasa/banka hesapları, kasa aç/kapat, virman, gider/avans, oturumlar, **Z Raporu**.
- **Gelir-Gider:** ekle, düzenle, sil; dönem özeti ve kategori dağılımı.
- **Stok Sayımı:** liste + detay; taslakta adet artır/azalt, satır kaldır, kapat/iptal.
- **Raporlar:** kârlılık, günlük kâr, ürün/kategori/rota kırılımı, en çok satanlar, kritik stok, ödeme ve kategori dağılımı, CSV dışa aktarma.
- **Yönetim:** kullanıcılar ve rol ayrımı, şubeler, ayarlar, yedekleme, lisans; isteğe bağlı kullanıcı bazlı **2FA**.

### 3.3 Web vitrin

- Kendi alan adınızda katalog; kategori ve arama.
- Üyelik (e-posta veya Google), onaylı üyeye özel fiyat seçeneği.
- Sepet, sipariş, sipariş takibi; siparişi satışa dönüştürme.
- WhatsApp ile sipariş; stok durumu; sayfalı ürün listesi (50.000+ üründe hızlı).
- Hero, banner, rozet, buton, özellik kartları, tema renkleri, logo tamamı panelden.

### 3.4 Tanıtım sitesi

- Alan adınızın kökünde tek sayfa jenerik tanıtım sitesi.
- Bölümler: kapak ve slogan, hakkımızda, hizmetler, öne çıkan ürünler, mobil uygulama tanıtımı, iletişim (telefon/WhatsApp/e-posta/adres-harita/çalışma saatleri), sosyal medya.
- Tümü panel “Kartvizit Site” ayarlarından yönetilir; boş bıraktığınız bölüm sitede görünmez.
- Müşterileriniz sizi kendi alan adınızda bulur; içerik panelden düzenlenir.

---

## 4. Güvenlik ve veri

- Her işletme kendi alan adında ve kendi veritabanında çalışır; veriler başka işletmelerle paylaşılmaz.
- Admin/sorumlu rol ayrımı; tüm form işlemlerinde CSRF; giriş hız sınırı; HTTPS zorunluluğu.
- CSP ve güvenlik başlıkları; yükleme klasöründe PHP çalıştırma kapalı; URL şema doğrulaması.
- İsteğe bağlı kullanıcı bazlı 2FA (Authenticator/TOTP), admin “2FA Sıfırla”.
- Günlük otomatik yedek ve panelden yedekleme.

---

## 5. Merak edilenler

**İnternet olmadan çalışır mı?** Evet. Satış ve tahsilat telefonda hazırlanır, bağlantı gelince gönderilir.

**Telefonla barkod okunur mu?** Evet; kamera veya elle.

**Vitrin ve tanıtım sitesi için ayrı site almam gerekir mi?** Hayır; üçü de kendi alan adınızda, aynı sistemle gelir.

**Fiş yazıcı şart mı?** Hayır; Bluetooth termal yazıcı varsa 58/80 mm Türkçe fiş yazdırılır.

**Verim nerede duruyor?** İşletmenizin kendi sunucusunda; dilediğiniz zaman yedek alınır.

**İki adımlı doğrulama zorunlu mu?** Hayır, isteğe bağlıdır ve kullanıcı bazlıdır; açan kullanıcı için girişte authenticator kodu istenir.

---

## 6. Sosyal medya / kısa tanıtım metinleri

- **Instagram/Facebook:** “Sahada satış artık cebinizde: internet olmasa da çalışan Android satış, Kasa tarzı web paneli, kendi ürün vitrininiz ve tanıtım siteniz tek sistemde. Barkod okut, sat, tahsil et; bağlantı gelince hepsi kendiliğinden kaydolur.”
- **WhatsApp durumu:** “Barkodlu satış + ön muhasebe + web vitrin + kartvizit site. Kasa tarzı panel, mal kabul, cari ekstre, Z raporu. 50.000+ ürünle hızlı.”
- **Hashtag:** `#SahaSatış #BarkodluSatış #ÖnMuhasebe #Küçükİşletme #Kasa #StokTakibi #WebVitrin`
