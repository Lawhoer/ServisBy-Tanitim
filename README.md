# ServisBy

Motosiklet servisleri için geliştirilmiş masaüstü yönetim programı. Motosikletin servise kabulünden teslimine kadar yapılan işleri, müşteri, stok ve ödeme kayıtlarıyla birlikte tek yerde tutar. .NET MAUI Blazor ile geliştirildi.

> Bu repo yalnızca tanıtım içindir. Program aktif olarak kullanıldığı için kaynak kodu paylaşılmıyor.

![Servis listesi](screenshots/servis-listesi.png)

## Nasıl çalışır?

1. **Kabul:** Motosiklet plaka veya şase numarasıyla bulunur, müşterinin şikâyetleri ve ustanın ilk izlenimi kaydedilir.
2. **İşlem:** Kullanılan parçalar, işçilikler, notlar ve fotoğraflar servis kaydına eklenir.
3. **Kapanış:** Servis kapatılınca tutar müşterinin hesabına yazılır, parçalar stoktan düşer.
4. **Teslim:** Ödeme alınır ve teslim belgesi yazdırılır.

## Özellikler

- **Servis takibi:** Durum, danışman, kilometre, şikâyet, not ve fotoğraf kayıtları
- **Motosiklet geçmişi:** Plaka veya sahip değişse de şase numarasına bağlı servis geçmişi
- **Müşteri hesapları:** Bakiye, servis bazında ödenen ve kalan tutar, parçalı ödeme
- **Stok:** Parça ve hizmet kataloğu, barkod, giriş ve çıkış, asgari stok uyarısı, muadil parçalar
- **Belgeler:** Firmanın kendi logosu ve metinleriyle A4 kabul ve teslim belgeleri
- **Kullanıcılar:** Kişiye özel yetkiler ve hassas bilgileri gizleme
- **Sade mod:** Daha basit kullanım isteyen servisler için kısaltılmış ekranlar
- **Yedekleme:** Otomatik yedek alma ve geri yükleme

## Ekran görüntüleri

Görüntülerdeki firma, müşteri, plaka ve tutarların tamamı örnektir.

### Servis

| Servis penceresi | Motosiklet kabul |
| --- | --- |
| ![Servis penceresi](screenshots/servis-penceresi.png) | ![Motosiklet kabul](screenshots/motosiklet-kabul.png) |

| Parça seçme | Kapatılmış servis |
| --- | --- |
| ![Parça seçme](screenshots/parca-secme.png) | ![Kapatılmış servis](screenshots/servis-detayi.png) |

| Servisi kapatma | Ödeme alma |
| --- | --- |
| ![Servisi kapatma](screenshots/servis-kapatma.png) | ![Ödeme alma](screenshots/odeme.png) |

| Teslim belgesi | Gelişmiş filtre |
| --- | --- |
| ![Teslim belgesi](screenshots/teslim-belgesi.png) | ![Gelişmiş filtre](screenshots/gelismis-filtre.png) |

### Stok

| Stok listesi | Stok hareketleri |
| --- | --- |
| ![Stok listesi](screenshots/stok-listesi.png) | ![Stok hareketleri](screenshots/stok-hareketleri.png) |

| Parçanın kullanım geçmişi | Muadil parçalar |
| --- | --- |
| ![Parçanın kullanım geçmişi](screenshots/stok-kullanim-gecmisi.png) | ![Muadil parçalar](screenshots/muadil-parcalar.png) |

| Stok giriş ve çıkış |  |
| --- | --- |
| ![Stok giriş ve çıkış](screenshots/stok-giris-cikis.png) |  |

### Müşteriler

| Müşteri listesi | Servisler ve ödemeler |
| --- | --- |
| ![Müşteri listesi](screenshots/cari-listesi.png) | ![Servisler ve ödemeler](screenshots/servisler-ve-odemeler.png) |

| Müşterinin servis geçmişi |  |
| --- | --- |
| ![Müşterinin servis geçmişi](screenshots/musteri-servis-gecmisi.png) |  |

### Motosikletler

| Motosiklet listesi | Motosikletin servis geçmişi |
| --- | --- |
| ![Motosiklet listesi](screenshots/motosiklet-listesi.png) | ![Motosikletin servis geçmişi](screenshots/motosiklet-gecmisi.png) |

| Yeni motosiklet |  |
| --- | --- |
| ![Yeni motosiklet](screenshots/yeni-motosiklet.png) |  |

## Teknolojiler

- C#, .NET 8
- .NET MAUI Blazor Hybrid (Windows)
- Entity Framework Core, SQL Server
- Tailwind CSS
- xUnit

## Geliştiren

[Eren Akıncı](https://github.com/Lawhoer)
