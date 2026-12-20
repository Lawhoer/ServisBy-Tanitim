# ServisBy

Motosiklet servisleri için geliştirilmiş bir Windows masaüstü programı. Servis kayıtlarını, müşteri hesaplarını, stoğu ve ödemeleri tek yerde toplar.

> Bu repo yalnızca tanıtım içindir, kaynak kodu paylaşılmıyor.

![Servis listesi](screenshots/servis-listesi.png)

## Nasıl çalışır?

1. **Kabul:** Motosiklet plaka veya şase numarasıyla bulunur. Müşterinin şikâyetleri ve ustanın ilk izlenimi kaydedilir.
2. **İşlem:** Kullanılan parçalar, işçilikler, notlar ve fotoğraflar servis kaydına eklenir.
3. **Kapanış:** Servis kapatıldığında tutar müşterinin hesabına borç yazılır, kullanılan parçalar stoktan düşer.
4. **Teslim:** Ödeme kaydedilir ve teslim belgesi yazdırılır.

## Özellikler

- **Servis takibi:** Her servisin durumu, şikâyetleri, parçaları, işçilikleri, notları ve fotoğrafları tek kayıtta durur.
- **Motosiklet geçmişi:** Geçmiş şase numarasına bağlıdır, plaka veya sahip değişse de kaybolmaz.
- **Müşteri hesapları:** Müşterinin bakiyesi ve her servisin ödenen ve kalan tutarı görünür. Ödeme parça parça alınabilir.
- **Stok:** Parça giriş ve çıkışları, asgari stok uyarısı, barkodla ekleme ve muadil parçalar.
- **Belgeler:** Firmanın kendi logosu ve metinleriyle A4 kabul ve teslim belgeleri.
- **Yetkiler:** Her kullanıcının neleri görüp yapabileceği ayrı ayrı belirlenir.
- **Sade mod:** Stok ve personel takibine ihtiyaç duymayan servisler için daha az ekranlı kullanım.
- **Yedekleme:** Otomatik yedek alma ve yedekten geri yükleme.

## Teknik zorluklar ve çözümler

1. **Plakası ve sahibi değişen motosiklet**

   Plaka kimlik olarak kullanılsaydı, plaka değiştiğinde servis geçmişi ikiye bölünürdü. Bu yüzden motosiklet şase numarasıyla tanınır. Her servis kaydı ayrıca o günkü plakayı ve sahibini saklar, böylece eski belgeler ve borçlar değişmez.

2. **Tutarlı bakiye ve stok**

   Servis kapatılırken belge, müşteri borcu, stok ve servis durumu birlikte değişir. Hepsi tek bir veritabanı işleminde yapılır, bir adım başarısız olursa tamamı geri alınır. Bakiyeler üzerine ekleme yapılarak değil, her seferinde geçerli belgelerden baştan hesaplanır. Böylece zamanla hata birikmez.

3. **Geri alınabilir işlemler**

   Kapatılan servis kilitlenir. Yanlışlık varsa kayıt silinmez, kapanış nedeniyle birlikte geri alınır. Parçalar stoğa döner, borç düşer, eski belge iptal edilmiş olarak geçmişte kalır.

4. **Aynı anda verilen numaralar**

   İki kullanıcı aynı anda kayıt açarsa ikisine de aynı numara üretilebilir. Veritabanındaki benzersizlik kuralı ikinci kaydı reddeder, program da yeni bir numara üretip tekrar dener.

5. **Kaybolmayan liste konumu**

   Detay ve geçmiş ekranları sayfa değiştirmek yerine üst üste pencerelerde açılır. Pencere kapanınca liste aynı filtre ve aynı konumla yerinde durur.

6. **Uzun süre açık kalan uygulama**

   Masaüstünde tek bir veritabanı bağlamını gün boyu açık tutmak eski veri göstermeye ve takip hatalarına yol açar. Bu yüzden her işlem kendi kısa ömürlü bağlamıyla çalışır.

## Mimari ve testler

Kod dört katmana ayrılır: arayüz, iş kuralları, veri erişimi ve veri modelleri. Katmanların birbirine yanlış yönde bağlanmadığını da testler denetler. Projede birim ve entegrasyon testlerinden oluşan 480'den fazla test var.

## Geliştirme süreci

- Her `v*` etiketinde GitHub Actions testleri çalıştırır, sürümü derler ve yayınlar.
- Sürüm notları bu reponun [Releases](../../releases) sayfasında.
- Program lisanslıdır; kurulum dosyası yalnızca lisans sahiplerine verilir.

## Ekran görüntüleri

Görüntülerdeki firma, müşteri, plaka ve tutarların tamamı örnektir.

### Servis

| Motosiklet kabul | Parça seçme |
| --- | --- |
| ![Motosiklet kabul](screenshots/motosiklet-kabul.png) | ![Parça seçme](screenshots/parca-secme.png) |

| Servis penceresi | Servisi kapatma |
| --- | --- |
| ![Servis penceresi](screenshots/servis-penceresi.png) | ![Servisi kapatma](screenshots/servis-kapatma.png) |

| Kapatılmış servis | Ödeme alma |
| --- | --- |
| ![Kapatılmış servis](screenshots/servis-detayi.png) | ![Ödeme alma](screenshots/odeme.png) |

### Teslim belgesi

![Teslim belgesi](screenshots/teslim-belgesi.png)

### Stok

![Stok listesi](screenshots/stok-listesi.png)

| Stok hareketleri | Stok giriş ve çıkış |
| --- | --- |
| ![Stok hareketleri](screenshots/stok-hareketleri.png) | ![Stok giriş ve çıkış](screenshots/stok-giris-cikis.png) |

| Parçanın kullanım geçmişi | Muadil parçalar |
| --- | --- |
| ![Parçanın kullanım geçmişi](screenshots/stok-kullanim-gecmisi.png) | ![Muadil parçalar](screenshots/muadil-parcalar.png) |

### Müşteriler

![Müşteri listesi](screenshots/cari-listesi.png)

| Servisler ve ödemeler | Müşterinin servis geçmişi |
| --- | --- |
| ![Servisler ve ödemeler](screenshots/servisler-ve-odemeler.png) | ![Müşterinin servis geçmişi](screenshots/musteri-servis-gecmisi.png) |

### Motosikletler

| Motosiklet listesi | Motosikletin servis geçmişi |
| --- | --- |
| ![Motosiklet listesi](screenshots/motosiklet-listesi.png) | ![Motosikletin servis geçmişi](screenshots/motosiklet-gecmisi.png) |

## Teknolojiler

- C#, .NET 8
- .NET MAUI Blazor Hybrid
- Entity Framework Core, SQL Server
- Tailwind CSS
- xUnit

## Geliştiren

[Eren Akıncı](https://github.com/Lawhoer)
