# Hesap Defteri

Kişisel gelir, gider ve borç takibi. Telefonda ana ekrandan açılır, internetsiz çalışır.

Kayıtlar yalnız kullanılan cihazda durur. Bu depoda kişisel veri yoktur, aldığın yedek dosyalarını buraya yükleme.

## Dosyalar

- `index.html`: uygulamanın tamamı
- `sw.js`: internetsiz açılış
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png`: ana ekran adı ve simgesi

## Yayınlama

1. Bu dosyaları herkese açık (Public) bir depoya, klasörün içine değil en üst düzeye yükle.
2. Settings > Pages > Source: "Deploy from a branch", Branch: `main`, klasör: `/(root)`, Save.
3. Birkaç dakika sonra adres hazır olur: `https://KULLANICI-ADIN.github.io/DEPO-ADI/`

## iPhone ana ekranına ekleme

1. Adresi Safari ile aç.
2. Paylaş (gerekirse önce üç nokta) > Ana Ekrana Ekle.
3. "Web Uygulaması Olarak Aç" açık kalsın, Ekle'ye dokun.
4. Kayıtlara ana ekrandaki simgeden başla. Safari'de girilenler oraya geçmez.

## Faiz hesabı

- Asgari ve üstü ödenirse: ekstreden kalan tutara, kesimden kesime günlük akdi faiz.
- Asgarinin altı ödenirse: ödenmeyen asgariye son ödeme gününden sonra gecikme faizi, kalana akdi faiz.
- KMH: eksi bakiyeye günlük faiz, ayda bir hesaba yansır.
- Faizin üstüne %15 KKDF ve %15 BSMV eklenir.
- Hazır oranlar TCMB azami oranlarıdır (1 Aralık 2026 ve 1 Ocak 2027). Değişince Ayarlar > Faiz oranları bölümünden yenisi eklenir.

Hesaplar tahminidir, bankanın ekstresi esastır.

Simgeler: Lucide (ISC). Yazı tipi: Archivo (SIL OFL 1.1).
