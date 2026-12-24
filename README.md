# TNFS Mobil — SAGE2002 Final Sınav Teslimi

**Öğrenci Numarası:** `2030250025`  
**Ders:** SAGE2002 — Mobil Uygulama Geliştirme  
**Hedef Platform:** `Android 14 (API 34+)`

---

## Proje Özeti

**TNFS Mobil**, ZX Spectrum kullanıcıları için geliştirilen **ZX Network Spectranet Server (TNFS v1.4)** web arayüzünün (`basinc.zx.tr/tnfs`) Android 14 (API 34+) platformuna uyarlanmış mobil uygulama tasarımı ve dokümantasyon paketidir.

Uygulama, retro bilgisayar meraklılarının ve Spectranet donanım sahiplerinin hareket halindeyken:
- TNFS sunucu bağlantı durumunu (`ONLINE`) ve `%mount 0,"zx.tr"` komutlarını tek dokunuşla kopyalamasını,
- Günlük sunulan dosya sayısını (`182`), NVMe depolama doluluğunu (`91%` / `1.4 TB Free`) ve son 10 mount kaydını takip etmesini,
- **ZX Vault** üzerindeki `.tap` ve `.sna` kaset/anlık görüntü dosyalarını arayıp yönetmesini,
- Çok katmanlı **Black-Hole / Portal** yükleme arayüzü ile cihazdan hızlıca `.tap` / `.sna` yüklemesini sağlar.

---

## Onaylı Renk Paleti (Sorbet & Dusty Plum)

| Rol | Renk Kodu | Kullanım Alanı |
| --- | --- | --- |
| **Primary Dark Navy** | `#151823` | Connect/Durum kartları, üst başlıklar, koyu vurgular |
| **Sage Green** | `#CCD6C1` | İstatistik kartı, olumlu trend rozetleri (`+4 today`) |
| **Off-White** | `#F7F6F4` | Ana arka plan, Son 10 Mount listesi, kart yüzeyleri |
| **Dusty Plum** | `#8A6D82` | Birincil butonlar, `+` FAB, ilerleme halkaları, portal aurası |
| **Neutral Border** | `#BDBBB8` | Kart kenarlıkları, ayırıcı çizgiler |

---

## Depo Yapısı (Directory Map)

- [`work/`](./work/) — Proje fikri, hedef kitle, kullanıcı senaryoları, gereksinim analizi ve kapsam/MVP dokümanları:
  - [01_uygulama_fikri_ve_amaci.md](./work/01_uygulama_fikri_ve_amaci.md)
  - [02_hedef_kitle_ve_kullanim_kosullari.md](./work/02_hedef_kitle_ve_kullanim_kosullari.md)
  - [03_kullanici_senaryolari.md](./work/03_kullanici_senaryolari.md)
  - [04_gereksinim_analizi.md](./work/04_gereksinim_analizi.md)
  - [05_kapsam_ve_mvp.md](./work/05_kapsam_ve_mvp.md)
- [`design/`](./design/) — Wireframe, kullanıcı akışları, navigasyon haritası, Material 3 bileşen tablosu ve yüksek çözünürlüklü Android 14 ekran maketleri:
  - [01_wireframe_ve_user_flow.md](./design/01_wireframe_ve_user_flow.md)
  - [02_navigation_ve_bilesenler.md](./design/02_navigation_ve_bilesenler.md)
  - [mockups.html](./design/mockups.html)
  - [`design/screens/`](./design/screens/) — Dikey (`1080x2400`) ve Yatay (`2400x1080`) PNG ekran tasarımları
- [`AI/`](./AI/) — Tasarım ve dokümantasyon sürecinde kullanılan istem kayıtları:
  - [kullanilan_promptlar.md](./AI/kullanilan_promptlar.md)
