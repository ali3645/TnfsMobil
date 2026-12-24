# 4. Gereksinim Analizi

**Öğrenci Numarası:** `2030250025`  
**Hedef İşletim Sistemi:** Android 14 (API Level 34+)

---

## 4.1 Veri Gereksinimleri

1. **Bağlantı Verisi (`ConnectionInfo`):**
   - `status` (`ONLINE` / `OFFLINE`), `protocol` (`TNFS · Port 16384`), `host` (`basinc.zx.tr`), `commands` (`%mount 0,"zx.tr"\n%load""`).
2. **İstatistik Verisi (`ServerStatistics`):**
   - `filesServed` (int, örn. `182`), `dailyTrend` (`+4 today`), `totalMounts` (`5,420`), `storagePercent` (`91`), `freeSpace` (`1.4 TB Free`), `totalSpace` (`2.0 TB NVMe`).
3. **Mount Kayıtları (`MountLog`):**
   - Son 10 bağlantının `date` (`18 Dec 2026`) ve `time` (`06:30:39`) bilgileri.
4. **ZX Vault Dosya Metaverisi (`VaultFile`):**
   - `fileName` (`agony-04Asmp48-128Kc.tap`), `extension` (`.tap` / `.sna`), `daysRemaining` (`28`), `progressPercent` (`56`).

## 4.2 Fonksiyonel Gereksinimler

- **FR-01:** Ana ekranda Connect, Statistics ve Last 10 Mounts verileri API'den asenkron olarak çekilip gösterilmelidir.
- **FR-02:** Kullanıcı Connect kartındaki komutları tek dokunuşla cihaz panosuna kopyalayabilmelidir.
- **FR-03:** ZX Vault ekranında dosya adına göre anlık arama (`SearchView`) ve `.TAP` / `.SNA` uzantı filtreleme yapılabilmelidir.
- **FR-04:** `+` FAB butonu tüm ana ekranlardan ulaşılabilir olmalı ve çok katmanlı portal yükleme penceresini açmalıdır.
- **FR-05:** Admin Giriş ekranı form doğrulaması yapmalı ve oturum durumunu saklamalıdır.

## 4.3 Fonksiyonel Olmayan Gereksinimler (Non-Functional)

- **NFR-01 (Performans):** Önbelleğe alınmış verilerle açılış ve ekran geçişleri **< 1 saniye** içinde yanıt vermelidir.
- **NFR-02 (Çevrimdışı Önbellekleme):** İnternet bağlantısı olmadığında son bilinen istatistikler ve mount listesi yerel önbellekten gösterilmelidir.
- **NFR-03 (Okunabilirlik):** Koyu (`#151823`) ve açık (`#F7F6F4`) yüzeylerde WCAG AA kontrast oranı sağlanmalıdır.
- **NFR-04 (Duyarlı Tasarım):** `1080x2400` dikey ve `2400x1080` yatay ekranlarda taşma olmadan çalışmalıdır.

## 4.4 Kullanılan Android Donanım & Yazılım Özellikleri

| Android Bileşeni / API | Kullanım Amacı |
| --- | --- |
| **Storage Access Framework (`ActivityResultContracts.OpenDocument`)** | Kullanıcının cihazından güvenli biçimde `.tap` ve `.sna` dosyalarını seçmesi. |
| **ClipboardManager** | `%mount 0,"zx.tr"` ve `%load""` komutlarının sistem panosuna kopyalanması. |
| **NotificationManager (Android 14 `POST_NOTIFICATIONS`)** | Dosya yükleme tamamlandığında veya başarısız olduğunda sistem bildirimi gösterilmesi. |
| **Room Database / DataStore (SharedPreferences)** | Son mount kayıtlarının çevrimdışı önbelleklenmesi ve oturum tercihlerinin saklanması. |
| **HapticFeedback (`HapticFeedbackConstants`)** | Komut kopyalama ve portal dosya bırakma/yükleme anında dokunsal geri bildirim verilmesi. |
