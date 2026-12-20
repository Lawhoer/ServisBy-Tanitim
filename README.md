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

| Servis detayı | Motosiklet kabul |
| --- | --- |
| ![Servis detayı](screenshots/servis-detayi.png) | ![Motosiklet kabul](screenshots/motosiklet-kabul.png) |

| Teslim belgesi | Stok listesi |
| --- | --- |
| ![Teslim belgesi](screenshots/teslim-belgesi.png) | ![Stok listesi](screenshots/stok-listesi.png) |

| Müşteri listesi | Motosiklet listesi |
| --- | --- |
| ![Müşteri listesi](screenshots/cari-listesi.png) | ![Motosiklet listesi](screenshots/motosiklet-listesi.png) |

## Teknolojiler

- C#, .NET 8
- .NET MAUI Blazor Hybrid (Windows)
- Entity Framework Core, SQL Server
- Tailwind CSS
- xUnit

## Geliştiren

[Eren Akıncı](https://github.com/Lawhoer)
