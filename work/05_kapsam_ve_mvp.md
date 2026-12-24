# 5. Kapsam ve Minimum Uygulanabilir Ürün (MVP v1.0)

**Öğrenci Numarası:** `2030250025`

---

## 5.1 Proje Kapsamı

TNFS Mobil v1.0, `basinc.zx.tr/tnfs` web uygulamasının temel izleme, komut kopyalama ve ZX Vault dosya yönetimi yeteneklerini Android 14 (API 34+) platformuna eksiksiz şekilde taşır.

### Kapsam İçi (In-Scope — MVP v1.0)
- **Ana Gösterge Paneli (Home):** Connect kartı (`ONLINE` durumu + komut kopyalama), İstatistik kartı (`182` dosya, `91%` dairesel depolama halkası, NVMe çubuğu) ve Son 10 Mount listesi.
- **ZX Vault Ekranı:** 5+ `.tap`/`.sna` dosyasının `RecyclerView` ile listelenmesi, arama çubuğu ve kalan gün ilerleme halkaları.
- **Portal Yükleme Arayüzü:** `+` FAB ile açılan, 4 katmanlı dönen Dusty Plum/Sage/Navy portal animasyonlu dosya yükleme penceresi (`SAF` dosya seçici entegrasyonu).
- **Admin Giriş Ekranı:** Koyu/açık paletle uyumlu mobil kimlik doğrulama arayüzü.
- **Dikey & Yatay Ekran Desteği:** `9:20` dikey ve `20:9` yatay düzen uyumluluğu.

### Kapsam Dışı (Out-of-Scope — Gelecek Sürümler v1.1+)
- Doğrudan telefon üzerinden dahili ZX Spectrum emülatörü ile oyun çalıştırma.
- Sunucu tarafında gerçek zamanlı WebSocket üzerinden SSH/konsol terminali açma.
- Çoklu sunucu profili ekleme ve klasör içi hex görüntüleyici.
