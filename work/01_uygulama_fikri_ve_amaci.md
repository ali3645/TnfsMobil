# 1. Uygulama Fikri ve Amacı

**Öğrenci Numarası:** `2030250025`  
**Proje Adı:** TNFS Mobil (ZX Network Spectranet Server)

---

## 1.1 Uygulama Fikri

**TNFS Mobil**, ZX Spectrum bilgisayarları ağ üzerinden dosya sistemine bağlayan **Spectranet TNFS (Trivial Network File System v1.4)** sunucusunun (`basinc.zx.tr/tnfs`) mobil yönetim ve izleme istemcisidir. Masaüstü tarayıcıda kullanılan 3 sütunlu yumuşak geçişli bento arayüzü, Android 14 (API 34+) tasarım ilkelerine uygun şekilde tek elle kullanılabilen, sade ve hızlı bir mobil uygulamaya dönüştürülmüştür.

## 1.2 Çözdüğü Problem

Retro bilgisayar kullanıcıları gerçek ZX Spectrum donanımı veya emülatör başında çalışırken:
1. Sunucunun çevrimiçi (`ONLINE`) olup olmadığını ve aktif port (`16384`) durumunu görmek için bilgisayardan tarayıcı açmak zorunda kalmaktadır.
2. Spectranet BASIC komutlarını (`%mount 0,"zx.tr"` ve `%load""`) her seferinde elle yazmak yerine telefondan hızlıca kopyalayıp paylaşmaya ihtiyaç duymaktadır.
3. Telefonlarında bulunan `.tap` ve `.sna` dosyalarını masaüstüne aktarmadan doğrudan **ZX Vault** (`/zxvault`) alanına yükleyebilmek istemektedir.
4. Sunucudaki toplam dosya sayısını (`182`), NVMe depolama durumunu (`91%` / `1.4 TB Free`) ve son 10 mount isteğini anlık olarak cepten takip edememektedir.

## 1.3 Temel Amaçlar

- **Anlık Sunucu Görünürlüğü:** Bağlantı durumu, günlük istatistikler ve son mount kayıtlarını tek ekranda sunmak.
- **Sürtünmesiz Dosya Yükleme:** Android Storage Access Framework (SAF) ile `.tap` ve `.sna` dosyalarını doğrudan ZX Vault'a aktarmak.
- **Tutarlı Görsel Kimlik:** `#151823` (Dark Navy), `#CCD6C1` (Sage Green), `#F7F6F4` (Off-White) ve `#8A6D82` (Dusty Plum) paletini koruyarak retro-modern bir deneyim sunmak.
