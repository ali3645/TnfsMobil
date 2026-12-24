# 2. Navigasyon Haritası ve Material 3 Bileşenleri

**Öğrenci Numarası:** `2030250025`  
**Tasarım Sistemi:** Material Design 3 (Android 14 / API 34+)

---

## 2.1 Navigasyon Haritası (Navigation Map)

```mermaid
flowchart LR
    Home["Home (Dashboard)"] <-- "BottomNav" --> Vault["ZX Vault"]
    Home <-- "BottomNav" --> Admin["Admin Login"]
    Vault <-- "BottomNav" --> Admin
    Home -- "FAB (+) / Upload" --> Portal["Upload Portal (Modal Overlay)"]
    Vault -- "FAB (+) / Upload" --> Portal
    Portal -- "Dosya Seç" --> SAF["Android File Picker (SAF)"]
    Home -- "Copy İkonu" --> Clip["ClipboardManager + Snackbar"]
```

| Kaynak Ekran | Tetikleyici Bileşen | Hedef Ekran / Aksiyon |
| --- | --- | --- |
| **Herhangi Bir Ana Ekran** | `BottomNavigationBar` -> `Home` | `HomeFragment` (Connect, Stats, Last 10 Mounts) |
| **Herhangi Bir Ana Ekran** | `BottomNavigationBar` -> `Vault` | `VaultFragment` (ZX Vault Dosya Listesi) |
| **Herhangi Bir Ana Ekran** | `BottomNavigationBar` -> `Admin` | `AdminLoginFragment` (Yönetici Girişi) |
| **Home / Vault** | `FloatingActionButton (+)` (`#8A6D82`) | `UploadPortalOverlay` (`ModalBottomSheet` / Tam Ekran Portal) |
| **Upload Portal** | Portal Çemberi / `.TAP` `.SNA` | Android Storage Access Framework (`OpenDocument`) |
| **Upload Portal** | `×` Kapatma Butonu / Geri Tuşu | Önceki aktif ekrana dönüş |
| **Home (Connect Kartı)** | Kopyala İkonu (`IconButton`) | Komutları panoya kopyalar ve `Snackbar` gösterir |

---

## 2.2 Kullanılan Android Material 3 UI Bileşenleri

| Material 3 Bileşeni | Kullanıldığı Ekran | Renk / Stil Özelliği | Görevi |
| --- | --- | --- | --- |
| **TopAppBar (`MaterialToolbar`)** | Tüm Ekranlar | `#F7F6F4` yüzey, `#151823` başlık | `ZX.TR` logosunu, ekran başlığını ve bağlantı durumunu gösterir. |
| **NavigationBar (`BottomNavigationView`)** | Home, Vault, Admin | `#151823` / `#F7F6F4`, `#8A6D82` aktif gösterge | Ana sekmeler (`Home`, `Vault`, `Admin`) arası tek dokunuşla geçiş sağlar. |
| **MaterialCardView** | Home, Vault, Admin | `6dp` köşe yarıçapı, `#BDBBB8` kenarlık (`1dp`) | Connect (`#151823`), Statistics (`#CCD6C1`) ve Mounts (`#F7F6F4`) kartlarını kapsar. |
| **FloatingActionButton (`+`)** | Home, Vault | `56dp` dairesel, `#8A6D82` arka plan, `#F7F6F4` ikon | 4 katmanlı Black-Hole Upload Portalı'nı her ekrandan tetikler. |
| **RecyclerView** | Home (Mounts), Vault | Dikey liste / Yatayda 2 sütunlu `GridLayoutManager` | Son 10 mount saatini ve ZX Vault `.tap`/`.sna` dosyalarını performanslı listeler. |
| **CircularProgressIndicator** | Home (Stats), Vault | `#8A6D82` ve `#98A674` aktif yay, `#BDBBB8` iz | NVMe depolama oranını (`91%`) ve Vault dosyalarının kalan gün yüzdesini gösterir. |
| **LinearProgressIndicator** | Home (Stats) | `#8A6D82` dolgu, `6dp` yükseklik | `1.4 TB Free / 2.0 TB NVMe` yatay doluluk çubuğunu çizer. |
| **ModalBottomSheet / DialogFragment** | Upload Portal | Yarı saydam bulanık arka plan + 4 katmanlı animasyon | Dönen Black-Hole portalı ve `.TAP`/`.SNA` yükleme arayüzünü sunar. |
| **SearchBar / TextInputLayout** | Vault, Admin Login | `4dp` köşe, `#BDBBB8` çerçeve | Vault içinde anlık dosya araması ve Admin giriş form alanlarını sağlar. |
| **Snackbar** | Tüm Ekranlar | `#151823` arka plan, `#F7F6F4` metin | Komut kopyalama ve dosya yükleme bildirimlerini alt kısımda gösterir. |
