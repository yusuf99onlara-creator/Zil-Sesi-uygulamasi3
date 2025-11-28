SSEML Okul Zili

Windows Forms tabanlı, profilli ve takvim destekli otomatik okul zili & teneffüs müzik yönetim uygulaması.

Okul zillerini profillerle yönetin, teneffüs müziklerini sırayla çaldırın, takvimden özel günler ve haftalık kurallar atayın — hepsi kolayca yönetilebilir arayüzde.

✨ Öne Çıkan Özellikler

Profil Tabanlı Zil Yönetimi

Birden çok profil tanımlama (Normal gün, Öğle okulu, Sınav, Cuma vb.)

Her profilde saat, ders numarası ve açıklama ile zil tanımlama

.mp3 / .wav / .wma dosyalarıyla zil sesi özelleştirme

Zilleri geçici olarak devre dışı bırakma (tatiller, özel durumlar)

Teneffüs Müziği Sistemi

Her gün için ayrı teneffüs profili

Başlangıç/bitiş saati, gün seçimi, ses seviyesi

Çalma listesi mantığı: birden fazla parçayı sırayla oynatma

Zil/marş/alarma göre müziği otomatik duraklatma ve devam ettirme

Takvim & Otomatik Kurallar

Belirli tarihlere özel profil atama (ör. 29 Ekim → Tatil)

Hafta içi otomatik kurallar (ör. Her Pazartesi → ÖğleOkulu profili)

Özel günlerde zilleri tamamen kapatma seçeneği

Durum & İstatistik

Gün içinde çalınan zil sayısı

Bir sonraki zil için geri sayım

“Bugünün zilleri tamamlandı” bildirimi

Sistem tepsisinde çalışma ve balon bildirimleri

Ses Yönetimi

Zil / Alarm / Marş için ayrı ses seçimi ve test butonları

Global ses seviyesi sürgüsü ve teneffüs için ayrı seviye

Modern Arayüz

Açık / Koyu tema desteği

Yuvarlak paneller, renkli ikonlar, liste öğelerinde özel çizim

🧰 Teknolojiler & Gereksinimler

.NET Framework veya .NET (WinForms) — önerilen: .NET 6/7 WinForms veya .NET Framework 4.8

Windows işletim sistemi (Windows Media Player COM / WMPLib kullanımı)

Projeye WMPLib (COM) referansı eklenmelidir

📁 Klasör Yapısı

Uygulama ilk çalıştırıldığında şu klasörleri otomatik oluşturur:

/ProjectRoot
 ├─ bin/
 ├─ SSEML_OkulZili.sln
 ├─ README.md
 ├─ Ayarlar.txt
 ├─ Profiller.txt
 ├─ Takvim.txt
 ├─ TeneffusMuzik.txt
 ├─ TakvimKurallari.txt
 ├─ ZilSesleri/           ← .mp3, .wav, .wma
 ├─ AlarmSesleri/         ← .mp3, .wav, .wma
 ├─ Marslar/              ← İstiklal Marşı vb.
 └─ TeneffusMuzikleri/    ← .mp3, .wav, .wma, .m4a

⚙️ Konfigürasyon Dosyaları (Özet)

Ayarlar.txt
Uygulama kapanırken kaydeder, açılışta yükler. Örnek alanlar:

AktifProfil=NormalGun
KaranlikMod=0
SesSeviyes=80
ZilSesi=zil1.mp3
AlarmSesi=alarm1.mp3
MarsSesi=mars1.mp3


Profiller.txt
Her profil için zil saatleri saklanır. Örnek format:

[PROFIL:NormalGun]
07:50==Okul Açılışı
07:55=1=1. Ders Başlangıç
08:35=1=1. Ders Bitiş


Biçim: SAAT = DERSNO = AÇIKLAMA

Takvim.txt
Özel günler:

2025-10-29||Cumhuriyet Bayramı|1
2025-11-24|NormalGun|Öğretmenler Günü|0


Biçim: Tarih|ProfilAdi|Aciklama|ZilDevreDisi(1/0)

TeneffusMuzik.txt
Teneffüs profilleri:

[PROFIL:SabahTeneffus]
Aktif=1
Gun=1
Baslangic=09:40
Bitis=10:00
Ses=30
Muzik=parca1.mp3
Muzik=parca2.mp3


Gun değeri: 0=Pazar, 1=Pazartesi, ... 6=Cumartesi

TakvimKurallari.txt
Haftalık kurallar:

0|OgleOkulu
2|NormalGun
4|SinavProfili


Biçim: GunIndex|ProfilAdi (0 = Pazartesi)

🚀 Nasıl Çalıştırılır?

Visual Studio ile SSEML_OkulZili.sln dosyasını açın.

Gerekirse hedef framework’ü (ör. .NET 6/7 veya .NET Framework 4.8) ayarlayın.

Projeye Windows Media Player COM referansını ekleyin (WMPLib).

Build (Debug/Release) alıp çalıştırın.

İlk çalıştırmada klasörler oluşur — ses dosyalarını ilgili klasörlere kopyalayın.

Uygulama içinden Yenile butonları ile dosya listelerini güncelleyin.

🧪 Hata Önleme & Kısıtlamalar (Kısa)

Boş açıklama ile özel gün eklenmesine izin verilmez.

Saat formatı HH:mm kontrolü yapılır; başlangıç < bitiş ve en az 5 dakika olmalı.

Aynı gün için ikinci kural eklenirse uyarı verilir.

Null referans ve index taşması kontrolleri kod içinde mevcut.

🔧 Özelleştirme İpuçları (Geliştirici)

Varsayılan profilleri değiştirmek için: Form1.VarsayilanProfilleriOlustur() metodunu düzenleyin.

Tarih biçimini değiştirmek isterseniz: ToString("dd.MM.yyyy") kullanılan yerleri güncelleyin.

Desteklenen müzik uzantılarını TeneffusMuzikForm.MuzikleriYukle() içindeki desteklenenUzantilar dizisinden genişletebilirsiniz.

📞 İletişim

Sorular / geri bildirim / özel istekler için:
workssyusuf@gmail.com

© Telif Hakkı

© 2025 Yusuf Gencel — Tüm hakları saklıdır.
